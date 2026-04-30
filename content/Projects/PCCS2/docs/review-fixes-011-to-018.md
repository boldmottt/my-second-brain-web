# 2차 코드 리뷰 — 수정 Task (BUG-011 ~ BUG-018)

---

## FIX-011: `samples.py` copy-layer — 스키마 필드명과 라우터 불일치 (HIGH)

**file_path:** `backend/app/schemas/samples.py`
**action:** Replace `CopyLayerRequest` class

**reason:** 현재 스키마는 `source_sample_id`, `layer_number` 2개 필드만 있지만, 라우터는 `request.source_layer_number`와 `request.target_layer_number`를 참조하여 AttributeError가 발생함. 스키마를 라우터 로직에 맞게 수정.

**new_content (samples.py lines 11-19):**
```python
class CopyLayerRequest(BaseModel):
    """Request schema for copying a layer from one sample to another.

    Used by POST /api/samples/{sample_id}/copy-layer endpoint.
    - source_sample_id: the sample to copy the layer FROM
    - source_layer_number: which layer number to copy from source
    - target_layer_number: (optional) where to place in target; appends if omitted
    """
    source_sample_id: str
    source_layer_number: int = Field(..., ge=1)
    target_layer_number: Optional[int] = None
```

**file_path:** `backend/app/api/routers/samples.py`
**action:** Update copy_layer function (lines 206-224)

**reason:** 라우터에서 `request.source_layer_number`와 `request.target_layer_number`를 사용하므로, 스키마 수정과 일치시킴.

**new_content (samples.py lines 203-224):**
```python
    # Find layer to copy
    source_layers = source.layers or []
    layer_to_copy = None
    for layer in source_layers:
        if layer.get("layer_number") == request.source_layer_number:
            layer_to_copy = layer
            break

    if not layer_to_copy:
        raise HTTPException(
            status_code=404,
            detail=f"Layer {request.source_layer_number} not found in source sample"
        )

    # Update target sample
    target_layers = target.layers or []

    if request.target_layer_number is not None:
        # Find and replace existing layer at target position
        found = False
        for i, layer in enumerate(target_layers):
            if layer.get("layer_number") == request.target_layer_number:
                target_layers[i] = layer_to_copy.copy()  # shallow copy of dict
                found = True
                break

        if not found:
            raise HTTPException(
                status_code=404,
                detail=f"Target layer {request.target_layer_number} not found in target sample"
            )
    else:
        # No target specified — append as new layer with next available number
        existing_numbers = {l.get("layer_number", 0) for l in target_layers}
        next_num = 1
        while next_num in existing_numbers:
            next_num += 1
        copied_layer = layer_to_copy.copy()
        copied_layer["layer_number"] = next_num
        target_layers.append(copied_layer)

    target_layers.sort(key=lambda x: x.get("layer_number", 0))
```

**verification:** POST /api/samples/{sample_id}/copy-layer with body `{"source_sample_id": "...", "source_layer_number": 1}` should succeed without AttributeError.

---

## FIX-012: `patterns.py` / `rounds.py` — 트랜잭션 처리 표준화 (MEDIUM)

**file_path:** `backend/app/api/routers/patterns.py`
**action:** Standardize all endpoints to use `await db.commit()` explicitly

**reason:** create_pattern은 `db.flush()` 후 자동 커밋에 의존하고, delete_pattern은 수동 `db.commit()`을 호출함. 일관성을 위해 모든 엔드포인트에서 명시적 커밋으로 통일.

**new_content (patterns.py lines 62-75):**
```python
    result = await db.execute(stmt, {
        "pattern_id": pattern_id,
        "project_id": pattern.project_id,
        "pattern_name": pattern.pattern_name,
        "total_print_layers": pattern.total_print_layers,
        "target_base_color_sci": json.dumps(pattern.target_base_color_sci.model_dump()) if pattern.target_base_color_sci else None,
        "target_base_color_sce": json.dumps(pattern.target_base_color_sce.model_dump()) if pattern.target_base_color_sce else None,
        "target_base_material": pattern.target_base_material,
        "status": pattern.status or "DEVELOPING",
        "notes": pattern.notes,
    })
    await db.commit()  # Changed from flush() to explicit commit
    row = result.fetchone()
    return PatternResponse(**{key: getattr(row, key) for key in row._mapping.keys()})
```

**new_content (patterns.py lines 112-123):**
```python
    if update_fields:
        stmt = text(f"""
            UPDATE patterns
            SET {', '.join(update_fields)}, updated_at = NOW()
            WHERE pattern_id = :pattern_id
            RETURNING *
        """)
        result = await db.execute(stmt, params)
        await db.commit()  # Added explicit commit
        row = result.fetchone()
    else:
        await db.commit()  # Added explicit commit for no-op case

    return PatternResponse(**{key: getattr(row, key) for key in row._mapping.keys()})
```

**new_content (patterns.py lines 126-133):**
```python
@router.delete("/{pattern_id}")
async def delete_pattern(pattern_id: str, db: AsyncSession = Depends(get_db_session)):
    stmt = text("DELETE FROM patterns WHERE pattern_id = :pattern_id")
    result = await db.execute(stmt, {"pattern_id": pattern_id})
    if result.rowcount == 0:
        raise HTTPException(status_code=404, detail="Pattern not found")
    await db.commit()  # Already correct — no change needed
    return {"message": "Pattern deleted"}
```

**file_path:** `backend/app/api/routers/rounds.py`
**action:** Same standardization for create_round, update_round

**new_content (rounds.py lines 59-69):**
```python
    result = await db.execute(stmt, {
        "round_id": round_id,
        "pattern_id": pattern_id,
        "round_number": max_num + 1,
        "work_date": round_data.work_date,
        "operator": round_data.operator,
        "work_location": round_data.work_location,
    })
    await db.commit()  # Changed from flush() to explicit commit
    row = result.fetchone()
    return RoundResponse(**dict(row._mapping))
```

**new_content (rounds.py lines 101-112):**
```python
    if update_fields:
        stmt = text(f"""
            UPDATE rounds
            SET {', '.join(update_fields)}, updated_at = NOW()
            WHERE round_id = :round_id
            RETURNING *
        """)
        result = await db.execute(stmt, params)
        await db.commit()  # Added explicit commit
        row = result.fetchone()
    else:
        await db.commit()  # Added explicit commit for no-op case

    return RoundResponse(**dict(row._mapping))
```

**verification:** Create, update, delete operations on patterns and rounds should all commit consistently without relying on auto-commit.

---

## FIX-013: `patterns.py` update_pattern — Row→dict 변환 불일치 (MEDIUM)

**file_path:** `backend/app/api/routers/patterns.py`
**action:** Standardize Row→dict conversion to use `_mapping.keys()` consistently

**reason:** create_pattern은 `{key: getattr(row, key) for key in row._mapping.keys()}`를 쓰지만, update_pattern은 `dict(row)`를 사용함. update_fields가 비어있을 때 SELECT row를 그대로 쓰면 `dict(row)`가 `_mapping` 기반 Row 객체를 잘못 변환할 수 있음.

**new_content (patterns.py line 123):**
```python
    return PatternResponse(**{key: getattr(row, key) for key in row._mapping.keys()})
```

**verification:** PUT /api/patterns/{pattern_id} with all null fields should return the original pattern data correctly.

---

## FIX-015: 스키마 camelCase alias 통일 (MEDIUM)

**file_path:** `backend/app/schemas/inks.py`
**action:** Remove `to_camel` alias from all Ink schemas

**reason:** `/api/inks/`는 camelCase 응답을, 다른 엔드포인트(/projects/, /patterns/, /samples/)는 snake_case 응답을 반환함. API 응답 키 네이밍을 통일해야 프론트엔드 혼란이 해결됨. 전체 프로젝트가 snake_case를 기준으로 작성되었으므로 inks/rounds도 동일하게 통일.

**new_content (inks.py lines 16-22):**
```python
class InkCreate(BaseModel):
    """Schema for creating a new ink master record."""
    model_config = ConfigDict(
        use_enum_values=True,
    )

    ink_name: str = Field(...)
    ink_category: InkCategoryEnum = Field(InkCategoryEnum.COLOR)
```

**new_content (inks.py lines 80-85):**
```python
class InkUpdate(BaseModel):
    """Schema for updating an existing ink record."""
    model_config = ConfigDict(
        use_enum_values=True,
    )

    ink_name: Optional[str] = Field(None)
```

**new_content (inks.py lines 134-140):**
```python
class InkResponse(BaseModel):
    """Response schema for ink data."""
    model_config = ConfigDict(
        from_attributes=True,
    )

    ink_id: str = Field(..., description="Ink UUID")
```

**file_path:** `backend/app/schemas/rounds.py`
**action:** Remove `to_camel` alias from all Round schemas

**new_content (rounds.py lines 7-15):**
```python
class RoundCreate(BaseModel):
    """Schema for creating a new round."""
    model_config = ConfigDict()

    work_date: Optional[date] = None
```

**new_content (rounds.py lines 22-27):**
```python
class RoundUpdate(BaseModel):
    """Schema for updating an existing round."""
    model_config = ConfigDict()

    round_number: Optional[int] = None
```

**new_content (rounds.py lines 35-41):**
```python
class RoundResponse(BaseModel):
    """Response schema for round data."""
    model_config = ConfigDict(
        from_attributes=True,
    )

    round_id: str
```

**verification:** GET /api/inks/ should return snake_case keys (ink_name, ink_category) matching other endpoints.

---

## FIX-017: `kubelka_munk.py` — K/S 음수 입력 시 math domain error (MEDIUM)

**file_path:** `backend/app/services/kubelka_munk.py`
**action:** Add input validation and clamping in `calculate_reflectance_infinite`

**reason:** K_over_S에 음수가 들어오면 `a = 1.0 + K_over_S`가 1 미만이고, `a**2 - 1 < 0`이 되어 `math.sqrt`에서 ValueError: math domain error가 발생함.

**new_content (kubelka_munk.py lines 30-46):**
```python
    @staticmethod
    def calculate_reflectance_infinite(K_over_S: float) -> float:
        """Calculate reflectance for infinite backing using K-M theory.

        Formula: R_inf = (a - sqrt(a^2 - 1)) / (a + sqrt(a^2 - 1))
        where a = 1 + K/S

        Args:
            K_over_S: K/S ratio (must be >= 0)

        Returns:
            Reflectance value (0-1)

        Raises:
            ValueError: If K_over_S is negative
        """
        if K_over_S < 0:
            raise ValueError(
                f"K/S ratio must be non-negative, got {K_over_S}. "
                "Negative K/S values are physically invalid."
            )
        a = 1.0 + K_over_S
        sqrt_term = math.sqrt(a**2 - 1)
        R_inf = (a - sqrt_term) / (a + sqrt_term)
        return R_inf
```

**verification:** Calling `calculate_reflectance_infinite(-0.5)` should raise ValueError with clear message instead of math domain error.

---

## FIX-018: `color_math.py` — 가중치 합 0일 때 ZeroDivisionError (LOW)

**file_path:** `backend/app/services/color_math.py`
**action:** Add zero-weight check in `calculate_weighted_average`

**reason:** 빈 weights dict나 모든 weight가 0인 경우 `total_weight = 0`이 되어 `ZeroDivisionError`가 발생함.

**new_content (color_math.py lines 41-56):**
```python
def calculate_weighted_average(
    colors: Dict[str, Dict[str, float]],
    weights: Dict[str, float]
) -> Optional[Dict[str, float]]:
    """Calculate weighted average of colors"""
    total_weight = sum(weights.values())

    if total_weight == 0:
        return None  # No valid weights to average

    result = {}
    for channel in ["L", "a", "b"]:
        weighted_sum = sum(
            colors[ink_id][channel] * weights[ink_id]
            for ink_id in weights
        )
        result[channel] = weighted_sum / total_weight

    return result
```

**verification:** Calling `calculate_weighted_average({"ink1": {"L": 50, "a": 10, "b": 20}}, {})` should return None instead of ZeroDivisionError.

---

## FIX-016: `projects.py` delete_project — await consistency (LOW)

**file_path:** `backend/app/api/routers/projects.py`
**action:** Add `await` to `db.delete()` for consistency

**reason:** SQLAlchemy의 `AsyncSession.delete()`는 동기 메서드이므로 에러는 안 나지만, 같은 파일의 다른 async 연산(`await db.commit()`)과 일관성을 위해 `await`를 추가.

**new_content (projects.py line 96):**
```python
    await db.delete(db_project)
```

**verification:** DELETE /api/projects/{project_id} should work identically (no functional change, only consistency).
