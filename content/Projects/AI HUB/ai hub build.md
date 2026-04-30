> 실행용 파일은 이 설명 문서에서 분리했습니다.
>
> - 실행 스펙: `ai_hub_build.json`
> - 생성/동기화 스크립트: `ai_hub_build_runner.py`
> - 이 문서는 원본 설계/설명 문서로 유지합니다.
>
> 기본 실행:
> `./ai_hub_build_runner.py --build --sync --root-page-id <AI_HUB를 만들 상위 Notion page_id>`
>
> 이후 Quick Paste Block만 갱신:
> `./ai_hub_build_runner.py --sync`

{
  "_meta": {
    "version": "3.0",
    "notion_api_version": "2026-03-11",
    "description": "AI HUB 전체 구조를 Notion API로 자동 생성하기 위한 명령문",
    "created": "2026-04-25",
    "created_by": "Claude Opus 4.6",
    "usage": "이 JSON의 steps를 순서대로 실행하세요. 각 step의 response에서 반환된 id를 다음 step의 {{placeholder}}에 대입합니다.",
    "prerequisites": [
      "Notion Integration Token이 준비되어 있어야 합니다",
      "루트 페이지(AI HUB를 만들 상위 페이지)의 page_id가 필요합니다",
      "해당 페이지에 Integration이 연결(Connect)되어 있어야 합니다"
    ],
    "variables": {
      "NOTION_TOKEN": "사용자의 Notion Integration 토큰",
      "ROOT_PAGE_ID": "AI HUB를 생성할 상위 페이지 ID"
    }
  },

  "steps": [
# 스크립트에서 step 실행 시 분기 처리
def execute_step(step):
    action = step.get("action")
    body = step["api"]["body"]
    
    if action == "create_database":
        # 데이터베이스 생성: initial_data_source에서 properties를 읽음
        endpoint = step["api"]["endpoint"]  # /v1/databases
        # body 구조: parent, icon, title, is_inline, initial_data_source
        # initial_data_source.properties에 DB 스키마가 있음
        
    elif action == "create_page":
        # 페이지 생성: children에서 블록 내용을 읽음
        endpoint = step["api"]["endpoint"]  # /v1/pages
        # body 구조: parent, icon, properties(title), children
        # initial_data_source는 존재하지 않음
        
    elif action == "create_view":
        # 뷰 생성: database_id, data_source_id 필요
        endpoint = step["api"]["endpoint"]  # /v1/views
        
    elif action == "update_data_source":
        # 데이터소스 업데이트 (Relation 추가)
        endpoint = step["api"]["endpoint"]  # /v1/data_sources/{id}
    
    # API 호출
    response = requests.request(
        method=step["api"]["method"],
        url=endpoint,
        headers=step["api"]["headers"],
        json=body
    )
    return response.json()



    {
      "_comment": "============================================================",
      "_section": "STEP 1: AI HUB 루트 페이지 생성",
      "_description": "모든 하위 구조의 부모가 되는 루트 페이지를 생성합니다.",
      "_comment_end": "============================================================"
    },
    {
      "step_id": "1",
      "action": "create_page",
      "description": "AI HUB 루트 페이지 생성",
      "save_response_id_as": "AI_HUB_ROOT_ID",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/pages",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "parent": {
            "type": "page_id",
            "page_id": "{{ROOT_PAGE_ID}}"
          },
          "icon": {
            "type": "emoji",
            "emoji": "📌"
          },
          "properties": {
            "title": [
              {
                "type": "text",
                "text": {
                  "content": "AI HUB"
                }
              }
            ]
          },
          "children": []
        }
      }
    },

    {
      "_comment": "============================================================",
      "_section": "STEP 2: 루트 레벨 페이지 4개 생성",
      "_description": "Dashboard, Global Master Context, Global Templates & Rules, System Improvement Log",
      "_comment_end": "============================================================"
    },
    {
      "step_id": "2a",
      "action": "create_page",
      "description": "📊 Dashboard 페이지 생성",
      "save_response_id_as": "DASHBOARD_PAGE_ID",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/pages",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "parent": {
            "type": "page_id",
            "page_id": "{{AI_HUB_ROOT_ID}}"
          },
          "icon": {
            "type": "emoji",
            "emoji": "📊"
          },
          "properties": {
            "title": [
              {
                "type": "text",
                "text": { "content": "Dashboard" }
              }
            ]
          },
          "children": [
            {
              "object": "block",
              "type": "callout",
              "callout": {
                "icon": { "type": "emoji", "emoji": "💡" },
                "color": "yellow_background",
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "이 페이지는 도메인이 3개 이상 활성화된 후 Linked Database View로 구성하세요. 각 도메인의 Handoff Board와 Active Tasks를 통합 뷰로 연결합니다." }
                  }
                ]
              }
            },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "🔥 지금 이어야 할 작업 (전체 Handoff 대기)" }
                  }
                ],
                "is_toggleable": true
              }
            },
            {
              "object": "block",
              "type": "paragraph",
              "paragraph": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "→ 각 도메인의 Handoff Board DB를 Linked View로 추가하세요" },
                    "annotations": { "italic": true, "color": "gray" }
                  }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "📈 도메인별 현황" }
                  }
                ],
                "is_toggleable": true
              }
            },
            {
              "object": "block",
              "type": "paragraph",
              "paragraph": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "→ 각 도메인의 Active Tasks DB를 Linked View로 추가하세요" },
                    "annotations": { "italic": true, "color": "gray" }
                  }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "🕐 최근 세션 (전체, 최신 5건)" }
                  }
                ],
                "is_toggleable": true
              }
            },
            {
              "object": "block",
              "type": "paragraph",
              "paragraph": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "→ 각 도메인의 Session Logs DB를 Linked View로 추가하세요" },
                    "annotations": { "italic": true, "color": "gray" }
                  }
                ]
              }
            }
          ]
        }
      }
    },
    {
      "step_id": "2b",
      "action": "create_page",
      "description": "🧠 Global Master Context 페이지 생성",
      "save_response_id_as": "GLOBAL_CONTEXT_PAGE_ID",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/pages",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "parent": {
            "type": "page_id",
            "page_id": "{{AI_HUB_ROOT_ID}}"
          },
          "icon": {
            "type": "emoji",
            "emoji": "🧠"
          },
          "properties": {
            "title": [
              {
                "type": "text",
                "text": { "content": "Global Master Context" }
              }
            ]
          },
          "children": [
            {
              "object": "block",
              "type": "callout",
              "callout": {
                "icon": { "type": "emoji", "emoji": "⚠️" },
                "color": "red_background",
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "이 문서는 반드시 1페이지 이내로 유지하세요. AI에게 통째로 복붙 가능해야 합니다. 사실(Fact)만 기록하고, 감상/희망사항은 제외하세요." }
                  }
                ]
              }
            },
            {
              "object": "block",
              "type": "heading_1",
              "heading_1": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "Global Master Context" }
                  }
                ]
              }
            },
            {
              "object": "block",
              "type": "paragraph",
              "paragraph": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "최종 업데이트: " },
                    "annotations": { "bold": true }
                  },
                  {
                    "type": "text",
                    "text": { "content": "2026-04-25" },
                    "annotations": { "code": true }
                  }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [
                  { "type": "text", "text": { "content": "기본 정보" } }
                ]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "이름: [입력하세요]" }
                  }
                ]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "직업/역할: [입력하세요]" }
                  }
                ]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "기술 스택: [입력하세요]" }
                  }
                ]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "현재 소속/상황: [입력하세요]" }
                  }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [
                  { "type": "text", "text": { "content": "AI 작업 성향" } }
                ]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  { "type": "text", "text": { "content": "한국어 기반 작업" } }
                ]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  { "type": "text", "text": { "content": "구조적이고 실용적인 답변 선호" } }
                ]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  { "type": "text", "text": { "content": "불필요한 칭찬, 서론 생략" } }
                ]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  { "type": "text", "text": { "content": "결론/행동 항목 먼저, 배경 설명은 뒤에" } }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [
                  { "type": "text", "text": { "content": "활성 도메인 현황" } }
                ]
              }
            },
            {
              "object": "block",
              "type": "table",
              "table": {
                "table_width": 3,
                "has_column_header": true,
                "has_row_header": false,
                "children": [
                  {
                    "object": "block",
                    "type": "table_row",
                    "table_row": {
                      "cells": [
                        [{ "type": "text", "text": { "content": "도메인" }, "annotations": { "bold": true } }],
                        [{ "type": "text", "text": { "content": "현재 상태" }, "annotations": { "bold": true } }],
                        [{ "type": "text", "text": { "content": "우선순위" }, "annotations": { "bold": true } }]
                      ]
                    }
                  },
                  {
                    "object": "block",
                    "type": "table_row",
                    "table_row": {
                      "cells": [
                        [{ "type": "text", "text": { "content": "💻 바이브코딩" } }],
                        [{ "type": "text", "text": { "content": "[상태 입력]" } }],
                        [{ "type": "text", "text": { "content": "★★★" } }]
                      ]
                    }
                  },
                  {
                    "object": "block",
                    "type": "table_row",
                    "table_row": {
                      "cells": [
                        [{ "type": "text", "text": { "content": "🏢 회사일" } }],
                        [{ "type": "text", "text": { "content": "[상태 입력]" } }],
                        [{ "type": "text", "text": { "content": "★★★" } }]
                      ]
                    }
                  },
                  {
                    "object": "block",
                    "type": "table_row",
                    "table_row": {
                      "cells": [
                        [{ "type": "text", "text": { "content": "🏠 가정" } }],
                        [{ "type": "text", "text": { "content": "[상태 입력]" } }],
                        [{ "type": "text", "text": { "content": "★☆☆" } }]
                      ]
                    }
                  },
                  {
                    "object": "block",
                    "type": "table_row",
                    "table_row": {
                      "cells": [
                        [{ "type": "text", "text": { "content": "🏷️ 브랜드 창업" } }],
                        [{ "type": "text", "text": { "content": "[상태 입력]" } }],
                        [{ "type": "text", "text": { "content": "★★☆" } }]
                      ]
                    }
                  }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [
                  { "type": "text", "text": { "content": "AI 모델 배분 가이드" } }
                ]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "전략/분석/구조 설계: " },
                    "annotations": { "bold": true }
                  },
                  {
                    "type": "text",
                    "text": { "content": "Claude Opus" }
                  }
                ]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "코드 구현/리팩토링: " },
                    "annotations": { "bold": true }
                  },
                  {
                    "type": "text",
                    "text": { "content": "Claude Code, Cursor" }
                  }
                ]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "빠른 리서치/최신 정보: " },
                    "annotations": { "bold": true }
                  },
                  {
                    "type": "text",
                    "text": { "content": "웹 검색 가능 AI" }
                  }
                ]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "이미지/디자인: " },
                    "annotations": { "bold": true }
                  },
                  {
                    "type": "text",
                    "text": { "content": "[선호 도구 입력]" }
                  }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [
                  { "type": "text", "text": { "content": "절대 원칙" } }
                ]
              }
            },
            {
              "object": "block",
              "type": "numbered_list_item",
              "numbered_list_item": {
                "rich_text": [
                  { "type": "text", "text": { "content": "세션 종료 시 반드시 정리 요청" } }
                ]
              }
            },
            {
              "object": "block",
              "type": "numbered_list_item",
              "numbered_list_item": {
                "rich_text": [
                  { "type": "text", "text": { "content": "의사결정은 근거 없이 확정하지 않음" } }
                ]
              }
            },
            {
              "object": "block",
              "type": "numbered_list_item",
              "numbered_list_item": {
                "rich_text": [
                  { "type": "text", "text": { "content": "이전 Decision Log에 기록된 결정은 명시적 번복 없이 무시하지 않음" } }
                ]
              }
            }
          ]
        }
      }
    },
    {
      "step_id": "2c",
      "action": "create_page",
      "description": "📐 Global Templates & Rules 페이지 생성",
      "save_response_id_as": "GLOBAL_TEMPLATES_PAGE_ID",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/pages",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "parent": {
            "type": "page_id",
            "page_id": "{{AI_HUB_ROOT_ID}}"
          },
          "icon": {
            "type": "emoji",
            "emoji": "📐"
          },
          "properties": {
            "title": [
              { "type": "text", "text": { "content": "Global Templates & Rules" } }
            ]
          },
          "children": [
            {
              "object": "block",
              "type": "heading_1",
              "heading_1": {
                "rich_text": [
                  { "type": "text", "text": { "content": "1. 세션 시작 프롬프트" } }
                ],
                "is_toggleable": true,
                "color": "blue"
              }
            },
            {
              "object": "block",
              "type": "code",
              "code": {
                "language": "plain text",
                "rich_text": [
                  {
                    "type": "text",
                    "text": {
                      "content": "당신은 나의 AI 어시스턴트입니다.\n아래 정보를 순서대로 읽고, 현재 상황을 파악한 뒤 작업을 시작하세요.\n\n### Global Context\n[Global Master Context 붙여넣기]\n\n### Domain Context\n[해당 도메인의 Domain Context 붙여넣기]\n\n### 현재 Handoff 현황\n[해당 도메인의 Handoff Board 대기 항목 붙여넣기]\n\n위 정보를 바탕으로:\n1. 현재 상황을 1~2줄로 요약해주세요\n2. 이어서 진행할 작업을 제안해주세요"
                    }
                  }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_1",
              "heading_1": {
                "rich_text": [
                  { "type": "text", "text": { "content": "2. 세션 종료 프롬프트" } }
                ],
                "is_toggleable": true,
                "color": "blue"
              }
            },
            {
              "object": "block",
              "type": "code",
              "code": {
                "language": "plain text",
                "rich_text": [
                  {
                    "type": "text",
                    "text": {
                      "content": "이번 세션을 정리해주세요. 아래 양식에 맞춰 출력해주세요.\n\n### Session Log 기록\n- Date: [오늘 날짜]\n- AI Model: [사용 모델명]\n- Platform: [Web/API/Claude Code/Cursor 등]\n- Domain: [도메인명]\n- Task Title: [작업 제목]\n- Summary: [3줄 이내 요약]\n- Key Output: [산출물 또는 링크]\n- Open Items: [미완료 사항]\n- Next Action: [다음 세션에서 할 일]\n- Handoff Note: [다음 AI가 알아야 할 핵심 맥락]\n\n### Decision Log 추가 (해당 시)\n- Decision: [결정 사항]\n- Options Considered: [검토한 선택지들]\n- Chosen: [선택된 안]\n- Reason: [근거]\n\n### Domain Context 업데이트 제안 (해당 시)\n- [변경/추가/삭제할 내용]"
                    }
                  }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_1",
              "heading_1": {
                "rich_text": [
                  { "type": "text", "text": { "content": "3. 기록 기준" } }
                ],
                "is_toggleable": true,
                "color": "green"
              }
            },
            {
              "object": "block",
              "type": "callout",
              "callout": {
                "icon": { "type": "emoji", "emoji": "✅" },
                "color": "green_background",
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "기록하는 세션: 의사결정 발생 / 이어야 할 작업 존재 / 산출물 생성 / 기존 방향 변경" }
                  }
                ]
              }
            },
            {
              "object": "block",
              "type": "callout",
              "callout": {
                "icon": { "type": "emoji", "emoji": "❌" },
                "color": "red_background",
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "기록 안 하는 세션: 단순 질문·답변 / 일회성 리서치 / 결론 없는 초기 브레인스토밍" }
                  }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_1",
              "heading_1": {
                "rich_text": [
                  { "type": "text", "text": { "content": "4. Handoff Board 운영 규칙" } }
                ],
                "is_toggleable": true,
                "color": "orange"
              }
            },
            {
              "object": "block",
              "type": "callout",
              "callout": {
                "icon": { "type": "emoji", "emoji": "🔒" },
                "color": "orange_background",
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "도메인당 대기(🟡) 항목 최대 3개. 초과 시 Active Tasks로 이동. 각 카드에 반드시 포함: 작업 내용, 선행 조건, 참고 자료 위치, 권장 AI 모델" }
                  }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_1",
              "heading_1": {
                "rich_text": [
                  { "type": "text", "text": { "content": "5. AI 모델 태그 규칙" } }
                ],
                "is_toggleable": true,
                "color": "purple"
              }
            },
            {
              "object": "block",
              "type": "code",
              "code": {
                "language": "plain text",
                "rich_text": [
                  {
                    "type": "text",
                    "text": {
                      "content": "표기 형식: 🤖 [모델명] | [플랫폼] | [날짜]\n예시: 🤖 Claude Opus 4.6 | Web Chat | 2026-04-25\n\n모델명 통일:\n- Claude Opus 4.6 / Claude Sonnet 4 / Claude Code\n- GPT-4o / GPT-o1 / GPT-o3\n- Gemini Pro / Gemini Ultra\n- 기타: 정식 명칭 사용"
                    }
                  }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_1",
              "heading_1": {
                "rich_text": [
                  { "type": "text", "text": { "content": "6. 운영 원칙" } }
                ],
                "is_toggleable": true,
                "color": "red"
              }
            },
            {
              "object": "block",
              "type": "numbered_list_item",
              "numbered_list_item": {
                "rich_text": [
                  { "type": "text", "text": { "content": "기록은 AI가 한다. 사람은 복붙만 한다." }, "annotations": { "bold": true } }
                ]
              }
            },
            {
              "object": "block",
              "type": "numbered_list_item",
              "numbered_list_item": {
                "rich_text": [
                  { "type": "text", "text": { "content": "Domain Context는 항상 신선하게. 2주 이상 방치 금지." }, "annotations": { "bold": true } }
                ]
              }
            },
            {
              "object": "block",
              "type": "numbered_list_item",
              "numbered_list_item": {
                "rich_text": [
                  { "type": "text", "text": { "content": "완벽한 빈 구조보다 불완전한 실전 데이터가 낫다." }, "annotations": { "bold": true } }
                ]
              }
            },
            {
              "object": "block",
              "type": "numbered_list_item",
              "numbered_list_item": {
                "rich_text": [
                  { "type": "text", "text": { "content": "한 달에 1회 시스템 자체를 점검한다. (System Improvement Log)" }, "annotations": { "bold": true } }
                ]
              }
            },
            {
              "object": "block",
              "type": "numbered_list_item",
              "numbered_list_item": {
                "rich_text": [
                  { "type": "text", "text": { "content": "새 도메인은 실제 작업이 2회 이상 발생한 후에 만든다." }, "annotations": { "bold": true } }
                ]
              }
            }
          ]
        }
      }
    },
    {
      "step_id": "2d",
      "action": "create_page",
      "description": "🛠️ System Improvement Log 페이지 생성",
      "save_response_id_as": "SYSTEM_LOG_PAGE_ID",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/pages",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "parent": {
            "type": "page_id",
            "page_id": "{{AI_HUB_ROOT_ID}}"
          },
          "icon": {
            "type": "emoji",
            "emoji": "🛠️"
          },
          "properties": {
            "title": [
              { "type": "text", "text": { "content": "System Improvement Log" } }
            ]
          },
          "children": [
            {
              "object": "block",
              "type": "callout",
              "callout": {
                "icon": { "type": "emoji", "emoji": "🔄" },
                "color": "purple_background",
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "점검 주기: 매월 마지막 주 | 이 AI HUB 시스템 자체를 개선하기 위한 기록입니다." }
                  }
                ]
              }
            },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [
                  { "type": "text", "text": { "content": "점검 프롬프트 (복사용)" } }
                ]
              }
            },
            {
              "object": "block",
              "type": "code",
              "code": {
                "language": "plain text",
                "rich_text": [
                  {
                    "type": "text",
                    "text": {
                      "content": "지난 한 달간 모든 도메인의 Session Log를 검토하고,\n이 시스템의 개선점을 제안해줘.\n- 기록이 자주 누락되는 패턴\n- 불필요하거나 안 쓰이는 항목\n- 추가가 필요한 항목\n- 구조적 개선 제안"
                    }
                  }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [
                  { "type": "text", "text": { "content": "개선 이력" } }
                ]
              }
            },
            {
              "object": "block",
              "type": "paragraph",
              "paragraph": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": { "content": "→ 매월 점검 결과를 아래에 날짜순으로 추가하세요" },
                    "annotations": { "italic": true, "color": "gray" }
                  }
                ]
              }
            }
          ]
        }
      }
    },

    {
      "_comment": "============================================================",
      "_section": "STEP 3: 도메인 페이지 + 하위 DB/페이지 생성 — 파일럿 도메인 (💻 바이브코딩)",
      "_description": "운영 원칙에 따라 1개 도메인으로 시작합니다. 나머지 도메인은 이 구조를 복제하여 추가합니다.",
      "_comment_end": "============================================================"
    },
    {
      "step_id": "3a",
      "action": "create_page",
      "description": "💻 바이브코딩 도메인 루트 페이지 생성",
      "save_response_id_as": "DOMAIN_VIBE_PAGE_ID",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/pages",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "parent": {
            "type": "page_id",
            "page_id": "{{AI_HUB_ROOT_ID}}"
          },
          "icon": {
            "type": "emoji",
            "emoji": "💻"
          },
          "properties": {
            "title": [
              { "type": "text", "text": { "content": "바이브코딩" } }
            ]
          },
          "children": []
        }
      }
    },

    {
      "step_id": "3b",
      "action": "create_page",
      "description": "🧠 Domain Context 페이지 (바이브코딩 하위)",
      "save_response_id_as": "VIBE_DOMAIN_CONTEXT_ID",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/pages",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "parent": {
            "type": "page_id",
            "page_id": "{{DOMAIN_VIBE_PAGE_ID}}"
          },
          "icon": { "type": "emoji", "emoji": "🧠" },
          "properties": {
            "title": [
              { "type": "text", "text": { "content": "Domain Context" } }
            ]
          },
          "children": [
            {
              "object": "block",
              "type": "callout",
              "callout": {
                "icon": { "type": "emoji", "emoji": "⚠️" },
                "color": "red_background",
                "rich_text": [
                  { "type": "text", "text": { "content": "이 문서는 1~2페이지 이내로 유지. 2주 이상 업데이트 안 되면 다음 세션에서 현행화 먼저 수행." } }
                ]
              }
            },
            {
              "object": "block",
              "type": "heading_1",
              "heading_1": {
                "rich_text": [
                  { "type": "text", "text": { "content": "💻 바이브코딩 — Domain Context" } }
                ]
              }
            },
            {
              "object": "block",
              "type": "paragraph",
              "paragraph": {
                "rich_text": [
                  { "type": "text", "text": { "content": "최종 업데이트: " }, "annotations": { "bold": true } },
                  { "type": "text", "text": { "content": "2026-04-25" }, "annotations": { "code": true } }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [{ "type": "text", "text": { "content": "이 도메인은?" } }]
              }
            },
            {
              "object": "block",
              "type": "paragraph",
              "paragraph": {
                "rich_text": [{ "type": "text", "text": { "content": "[이 프로젝트의 한 줄 설명을 입력하세요]" } }]
              }
            },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [{ "type": "text", "text": { "content": "현재 상태" } }]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [{ "type": "text", "text": { "content": "단계: [예: MVP 개발 중]" } }]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [{ "type": "text", "text": { "content": "목표: [예: 2026년 6월 앱스토어 출시]" } }]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [{ "type": "text", "text": { "content": "기술 스택: [예: Flutter, Supabase, Riverpod]" } }]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [{ "type": "text", "text": { "content": "핵심 맥락 (AI가 반드시 알아야 할 것)" } }]
              }
            },
            {
              "object": "block",
              "type": "paragraph",
              "paragraph": {
                "rich_text": [{ "type": "text", "text": { "content": "[타겟 유저, 핵심 기능, 디자인 시스템, DB 구조 등 입력]" } }]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [{ "type": "text", "text": { "content": "확정된 주요 의사결정 (Decision Log에서 발췌)" } }]
              }
            },
            {
              "object": "block",
              "type": "paragraph",
              "paragraph": {
                "rich_text": [{ "type": "text", "text": { "content": "[아직 없음 — Decision Log에 기록 후 여기에 핵심만 발췌]" }, "annotations": { "italic": true, "color": "gray" } }]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [{ "type": "text", "text": { "content": "현재 가장 중요한 것" } }]
              }
            },
            {
              "object": "block",
              "type": "numbered_list_item",
              "numbered_list_item": {
                "rich_text": [{ "type": "text", "text": { "content": "[우선순위 1]" } }]
              }
            },
            {
              "object": "block",
              "type": "numbered_list_item",
              "numbered_list_item": {
                "rich_text": [{ "type": "text", "text": { "content": "[우선순위 2]" } }]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [{ "type": "text", "text": { "content": "이 도메인 권장 AI 배분" } }]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  { "type": "text", "text": { "content": "구조 설계/기획: " }, "annotations": { "bold": true } },
                  { "type": "text", "text": { "content": "Claude Opus" } }
                ]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  { "type": "text", "text": { "content": "코드 구현: " }, "annotations": { "bold": true } },
                  { "type": "text", "text": { "content": "Claude Code" } }
                ]
              }
            },
            { "object": "block", "type": "divider", "divider": {} },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [{ "type": "text", "text": { "content": "이 도메인 고유 규칙" } }]
              }
            },
            {
              "object": "block",
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [{ "type": "text", "text": { "content": "[도메인 특화 규칙을 입력하세요]" } }]
              }
            }
          ]
        }
      }
    },

    {
      "step_id": "3c",
      "action": "create_page",
      "description": "📋 Quick Paste Block 페이지 (바이브코딩 하위)",
      "save_response_id_as": "VIBE_QUICK_PASTE_ID",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/pages",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "parent": {
            "type": "page_id",
            "page_id": "{{DOMAIN_VIBE_PAGE_ID}}"
          },
          "icon": { "type": "emoji", "emoji": "📋" },
          "properties": {
            "title": [
              { "type": "text", "text": { "content": "Quick Paste Block" } }
            ]
          },
          "children": [
            {
              "object": "block",
              "type": "callout",
              "callout": {
                "icon": { "type": "emoji", "emoji": "⚡" },
                "color": "yellow_background",
                "rich_text": [
                  { "type": "text", "text": { "content": "세션 시작 시 아래 코드 블록을 통째로 복사하여 AI에게 붙여넣기하세요. Global Context + Domain Context + Handoff 현황을 여기에 합쳐서 유지합니다." } }
                ]
              }
            },
            {
              "object": "block",
              "type": "code",
              "code": {
                "language": "plain text",
                "rich_text": [
                  {
                    "type": "text",
                    "text": {
                      "content": "당신은 나의 AI 어시스턴트입니다.\n아래 정보를 읽고 현재 상황을 파악한 뒤 작업을 시작하세요.\n\n## Global Context\n[Global Master Context 내용을 여기에 동기화]\n\n## Domain Context\n[이 도메인의 Domain Context 내용을 여기에 동기화]\n\n## 현재 Handoff 대기 항목\n[Handoff Board 대기 항목을 여기에 동기화]\n\n위 정보를 바탕으로:\n1. 현재 상황을 1~2줄로 요약\n2. 이어서 진행할 작업을 제안"
                    }
                  }
                ]
              }
            }
          ]
        }
      }
    },

    {
      "step_id": "3d",
      "action": "create_database",
      "description": "📝 Session Logs 데이터베이스 (바이브코딩 하위)",
      "save_response_id_as": "VIBE_SESSION_LOGS_DB_ID",
      "note": "create_database 응답의 data_sources[0].id를 VIBE_SESSION_DS_ID로 저장하세요",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/databases",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "parent": {
            "type": "page_id",
            "page_id": "{{DOMAIN_VIBE_PAGE_ID}}"
          },
          "icon": { "type": "emoji", "emoji": "📝" },
          "title": [
            { "type": "text", "text": { "content": "Session Logs" } }
          ],
          "is_inline": true,
          "initial_data_source": {
            "properties": {
              "Task Title": {
                "title": {}
              },
              "Date": {
                "date": {}
              },
              "AI Model": {
                "select": {
                  "options": [
                    { "name": "Claude Opus 4.6", "color": "purple" },
                    { "name": "Claude Sonnet 4", "color": "blue" },
                    { "name": "Claude Code", "color": "pink" },
                    { "name": "GPT-4o", "color": "green" },
                    { "name": "GPT-o1", "color": "green" },
                    { "name": "GPT-o3", "color": "green" },
                    { "name": "Gemini Pro", "color": "yellow" },
                    { "name": "Gemini Ultra", "color": "orange" },
                    { "name": "기타", "color": "gray" }
                  ]
                }
              },
              "Platform": {
                "select": {
                  "options": [
                    { "name": "Web Chat", "color": "blue" },
                    { "name": "API", "color": "purple" },
                    { "name": "Claude Code", "color": "pink" },
                    { "name": "Cursor", "color": "green" },
                    { "name": "기타", "color": "gray" }
                  ]
                }
              },
              "Summary": {
                "rich_text": {}
              },
              "Key Output": {
                "url": {}
              },
              "Open Items": {
                "rich_text": {}
              },
              "Next Action": {
                "rich_text": {}
              },
              "Handoff Note": {
                "rich_text": {}
              },
              "Record Worth": {
                "checkbox": {}
              }
            }
          }
        }
      }
    },
    {
      "step_id": "3d-view",
      "action": "create_view",
      "description": "Session Logs 테이블 뷰를 날짜 내림차순으로 정렬",
      "note": "3d에서 받은 DB의 data_sources[0].id를 VIBE_SESSION_DS_ID로 사용",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/views",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "database_id": "{{VIBE_SESSION_LOGS_DB_ID}}",
          "data_source_id": "{{VIBE_SESSION_DS_ID}}",
          "name": "최신순",
          "type": "table",
          "sorts": [
            {
              "property": "Date",
              "direction": "descending"
            }
          ],
          "configuration": {
            "type": "table",
            "wrap_cells": true
          }
        }
      }
    },

    {
      "step_id": "3e",
      "action": "create_database",
      "description": "🔄 Handoff Board 데이터베이스 (바이브코딩 하위)",
      "save_response_id_as": "VIBE_HANDOFF_DB_ID",
      "note": "create_database 응답의 data_sources[0].id를 VIBE_HANDOFF_DS_ID로 저장하세요",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/databases",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "parent": {
            "type": "page_id",
            "page_id": "{{DOMAIN_VIBE_PAGE_ID}}"
          },
          "icon": { "type": "emoji", "emoji": "🔄" },
          "title": [
            { "type": "text", "text": { "content": "Handoff Board" } }
          ],
          "is_inline": true,
          "initial_data_source": {
            "properties": {
              "Task": {
                "title": {}
              },
              "Status": {
                "status": {
                  "options": [
                    { "name": "🟡 대기", "color": "yellow" },
                    { "name": "🟠 진행 중", "color": "orange" },
                    { "name": "🟢 인수 완료", "color": "green" }
                  ],
                  "groups": [
                    { "name": "To-do", "color": "yellow", "option_ids": [] },
                    { "name": "In progress", "color": "orange", "option_ids": [] },
                    { "name": "Complete", "color": "green", "option_ids": [] }
                  ]
                }
              },
              "담당 AI": {
                "select": {
                  "options": [
                    { "name": "Claude Opus 4.6", "color": "purple" },
                    { "name": "Claude Code", "color": "pink" },
                    { "name": "GPT-4o", "color": "green" },
                    { "name": "미정", "color": "gray" }
                  ]
                }
              },
              "선행 조건": {
                "rich_text": {}
              },
              "참고 자료": {
                "rich_text": {}
              },
              "예상 작업 범위": {
                "rich_text": {}
              },
              "시작일": {
                "date": {}
              }
            }
          }
        }
      }
    },
    {
      "step_id": "3e-view",
      "action": "create_view",
      "description": "Handoff Board 칸반(Board) 뷰 생성 — Status 기준 그룹핑",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/views",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "database_id": "{{VIBE_HANDOFF_DB_ID}}",
          "data_source_id": "{{VIBE_HANDOFF_DS_ID}}",
          "name": "칸반 보드",
          "type": "board",
          "configuration": {
            "type": "board",
            "group_by": {
              "type": "status",
              "property_id": "Status",
              "group_by": "option",
              "sort": { "type": "manual" },
              "hide_empty_groups": false
            },
            "card_layout": "compact"
          }
        }
      }
    },

    {
      "step_id": "3f",
      "action": "create_database",
      "description": "📌 Active Tasks 데이터베이스 (바이브코딩 하위)",
      "save_response_id_as": "VIBE_TASKS_DB_ID",
      "note": "create_database 응답의 data_sources[0].id를 VIBE_TASKS_DS_ID로 저장하세요",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/databases",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "parent": {
            "type": "page_id",
            "page_id": "{{DOMAIN_VIBE_PAGE_ID}}"
          },
          "icon": { "type": "emoji", "emoji": "📌" },
          "title": [
            { "type": "text", "text": { "content": "Active Tasks" } }
          ],
          "is_inline": true,
          "initial_data_source": {
            "properties": {
              "Task": {
                "title": {}
              },
              "Status": {
                "select": {
                  "options": [
                    { "name": "대기", "color": "default" },
                    { "name": "진행 중", "color": "blue" },
                    { "name": "완료", "color": "green" },
                    { "name": "보류", "color": "yellow" }
                  ]
                }
              },
              "Priority": {
                "select": {
                  "options": [
                    { "name": "★★★", "color": "red" },
                    { "name": "★★☆", "color": "orange" },
                    { "name": "★☆☆", "color": "gray" }
                  ]
                }
              },
              "Assignee": {
                "select": {
                  "options": [
                    { "name": "나", "color": "blue" },
                    { "name": "Claude", "color": "purple" },
                    { "name": "GPT", "color": "green" },
                    { "name": "Claude Code", "color": "pink" },
                    { "name": "미정", "color": "gray" }
                  ]
                }
              },
              "Due": {
                "date": {}
              },
              "Notes": {
                "rich_text": {}
              }
            }
          }
        }
      }
    },
    
    {
  "step_id": "3g",
  "action": "create_database",
  "description": "📖 Decision Log 데이터베이스 (바이브코딩 하위)",
  "save_response_id_as": "VIBE_DECISION_DB_ID",
  "api": {
    "method": "POST",
    "endpoint": "https://api.notion.com/v1/databases",
    "headers": {
      "Authorization": "Bearer {{NOTION_TOKEN}}",
      "Notion-Version": "2026-03-11",
      "Content-Type": "application/json"
    },
    "body": {
      "parent": {
        "type": "page_id",
        "page_id": "{{DOMAIN_VIBE_PAGE_ID}}"
      },
      "icon": { "type": "emoji", "emoji": "📖" },
      "title": [
        { "type": "text", "text": { "content": "Decision Log" } }
      ],
      "is_inline": true,
      "initial_data_source": {
        "properties": {
          "Decision": {
            "title": {}
          },
          "Date": {
            "date": {}
          },
          "Options Considered": {
            "rich_text": {}
          },
          "Chosen": {
            "rich_text": {}
          },
          "Reason": {
            "rich_text": {}
          },
          "AI Model": {
            "select": {
              "options": [
                { "name": "Claude Opus 4.6", "color": "purple" },
                { "name": "Claude Code", "color": "pink" },
                { "name": "GPT-4o", "color": "green" },
                { "name": "Gemini", "color": "yellow" },
                { "name": "기타", "color": "gray" }
              ]
            }
          },
          "Status": {
            "select": {
              "options": [
                { "name": "유효", "color": "green" },
                { "name": "번복됨", "color": "red" },
                { "name": "재검토 필요", "color": "yellow" }
              ]
            }
          }
        }
      }
    }
  }
}


    {
      "step_id": "3h",
      "action": "create_database",
      "description": "💡 Idea Inbox 데이터베이스 (바이브코딩 하위)",
      "save_response_id_as": "VIBE_IDEA_DB_ID",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/databases",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "parent": {
            "type": "page_id",
            "page_id": "{{DOMAIN_VIBE_PAGE_ID}}"
          },
          "icon": { "type": "emoji", "emoji": "💡" },
          "title": [
            { "type": "text", "text": { "content": "Idea Inbox" } }
          ],
          "is_inline": true,
          "initial_data_source": {
            "properties": {
              "Idea": {
                "title": {}
              },
              "Date": {
                "date": {}
              },
              "Source": {
                "select": {
                  "options": [
                    { "name": "세션 중", "color": "blue" },
                    { "name": "일상에서", "color": "green" },
                    { "name": "리서치 중", "color": "purple" },
                    { "name": "기타", "color": "gray" }
                  ]
                }
              },
              "Status": {
                "select": {
                  "options": [
                    { "name": "미분류", "color": "default" },
                    { "name": "→ Active Tasks 승격", "color": "green" },
                    { "name": "폐기", "color": "red" }
                  ]
                }
              }
            }
          }
        }
      }
    },

    {
      "step_id": "3i",
      "action": "create_page",
      "description": "📂 Reference 페이지 (바이브코딩 하위)",
      "save_response_id_as": "VIBE_REFERENCE_ID",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/pages",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "parent": {
            "type": "page_id",
            "page_id": "{{DOMAIN_VIBE_PAGE_ID}}"
          },
          "icon": { "type": "emoji", "emoji": "📂" },
          "properties": {
            "title": [
              { "type": "text", "text": { "content": "Reference" } }
            ]
          },
          "children": [
            {
              "object": "block",
              "type": "callout",
              "callout": {
                "icon": { "type": "emoji", "emoji": "📎" },
                "color": "gray_background",
                "rich_text": [
                  { "type": "text", "text": { "content": "이 도메인 관련 정적 자료 보관소입니다. 문서, 링크, 파일, 경쟁사 분석, 디자인 시안 등을 저장하세요. 변경 시 버전 표기 권장 (예: ERD v1, v2)." } }
                ]
              }
            },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [{ "type": "text", "text": { "content": "문서" } }],
                "is_toggleable": true
              }
            },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [{ "type": "text", "text": { "content": "링크 모음" } }],
                "is_toggleable": true
              }
            },
            {
              "object": "block",
              "type": "heading_2",
              "heading_2": {
                "rich_text": [{ "type": "text", "text": { "content": "디자인/이미지" } }],
                "is_toggleable": true
              }
            }
          ]
        }
      }
    },

    {
      "_comment": "============================================================",
      "_section": "STEP 4: 추가 도메인 생성용 템플릿 (반복 실행용)",
      "_description": "새 도메인을 추가할 때 아래 템플릿의 변수만 교체하여 STEP 3a~3i를 반복 실행합니다.",
      "_comment_end": "============================================================"
    },
    {
      "step_id": "4",
      "action": "template_instruction",
      "description": "새 도메인 추가 시 아래 변수를 교체하여 step 3a~3i를 반복 실행하세요",
      "domain_templates": [
        {
          "domain_name": "회사일",
          "emoji": "🏢",
          "variable_prefix": "COMPANY",
          "execute_steps": "3a~3i의 구조를 동일하게 반복. {{DOMAIN_VIBE_PAGE_ID}} → {{DOMAIN_COMPANY_PAGE_ID}}로 교체"
        },
        {
          "domain_name": "가정",
          "emoji": "🏠",
          "variable_prefix": "FAMILY",
          "execute_steps": "3a~3i의 구조를 동일하게 반복. {{DOMAIN_VIBE_PAGE_ID}} → {{DOMAIN_FAMILY_PAGE_ID}}로 교체"
        },
        {
          "domain_name": "브랜드 창업",
          "emoji": "🏷️",
          "variable_prefix": "BRAND",
          "execute_steps": "3a~3i의 구조를 동일하게 반복. {{DOMAIN_VIBE_PAGE_ID}} → {{DOMAIN_BRAND_PAGE_ID}}로 교체"
        }
      ],
      "recommendation": "운영 원칙에 따라 처음에는 바이브코딩(STEP 3) 1개만 생성하고, 실전 검증 후 필요할 때 추가 도메인을 생성하세요."
    },

    {
      "_comment": "============================================================",
      "_section": "STEP 5: 도메인 간 Relation 연결 (선택사항, 도메인 2개 이상일 때)",
      "_description": "Session Logs ↔ Active Tasks, Active Tasks ↔ Decision Log 간 관계를 설정합니다.",
      "_comment_end": "============================================================"
    },
    {
      "step_id": "5",
      "action": "update_data_source",
      "description": "Active Tasks에 Session Log / Decision Log Relation 속성 추가",
      "note": "도메인 내 DB가 모두 생성된 후 실행. data_source_id는 각 DB 응답의 data_sources[0].id를 사용",
      "api": {
        "method": "PATCH",
        "endpoint": "https://api.notion.com/v1/data_sources/{{VIBE_TASKS_DS_ID}}",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "properties": {
            "Related Session": {
              "relation": {
                "data_source_id": "{{VIBE_SESSION_DS_ID}}"
              }
            },
            "Related Decision": {
              "relation": {
                "data_source_id": "{{VIBE_DECISION_DS_ID}}"
              }
            }
          }
        }
      }
    },

    {
      "_comment": "============================================================",
      "_section": "STEP 6: Dashboard에 Linked Database View 연결 (도메인 3개 이상일 때)",
      "_description": "각 도메인의 DB를 Dashboard 페이지에 Linked View로 추가합니다.",
      "_comment_end": "============================================================"
    },
    {
      "step_id": "6",
      "action": "create_view_linked",
      "description": "Dashboard 페이지에 바이브코딩 Handoff Board의 Linked View 생성",
      "note": "도메인이 3개 이상 활성화된 후 실행. 각 도메인의 Handoff/Session/Active Tasks DB에 대해 반복",
      "api": {
        "method": "POST",
        "endpoint": "https://api.notion.com/v1/views",
        "headers": {
          "Authorization": "Bearer {{NOTION_TOKEN}}",
          "Notion-Version": "2026-03-11",
          "Content-Type": "application/json"
        },
        "body": {
          "data_source_id": "{{VIBE_HANDOFF_DS_ID}}",
          "name": "💻 바이브코딩 Handoff",
          "type": "board",
          "create_database": {
            "parent": {
              "type": "page_id",
              "page_id": "{{DASHBOARD_PAGE_ID}}"
            }
          },
          "configuration": {
            "type": "board",
            "group_by": {
              "type": "status",
              "property_id": "Status",
              "group_by": "option",
              "sort": { "type": "manual" },
              "hide_empty_groups": false
            },
            "card_layout": "compact"
          }
        }
      }
    }
  ],

  "execution_summary": {
    "total_api_calls": {
      "step_1": 1,
      "step_2": 4,
      "step_3_per_domain": 9,
      "step_4": "도메인 수 × 9",
      "step_5_per_domain": 1,
      "step_6_per_domain": "Dashboard용 Linked View 수"
    },
    "first_run_minimum_calls": "1 + 4 + 9 + 1 = 15 API calls (파일럿 도메인 1개 기준)",
    "variable_dependency_chain": [
      "ROOT_PAGE_ID → AI_HUB_ROOT_ID",
      "AI_HUB_ROOT_ID → DASHBOARD_PAGE_ID, GLOBAL_CONTEXT_PAGE_ID, GLOBAL_TEMPLATES_PAGE_ID, SYSTEM_LOG_PAGE_ID, DOMAIN_VIBE_PAGE_ID",
      "DOMAIN_VIBE_PAGE_ID → VIBE_SESSION_LOGS_DB_ID, VIBE_HANDOFF_DB_ID, VIBE_TASKS_DB_ID, VIBE_DECISION_DB_ID, VIBE_IDEA_DB_ID, 기타",
      "각 DB의 data_sources[0].id → Relation 연결 및 View 생성에 사용"
    ],
    "parallel_execution_groups": {
      "group_1": ["step 1"],
      "group_2": ["step 2a", "step 2b", "step 2c", "step 2d"],
      "group_3": ["step 3a"],
      "group_4": ["step 3b", "step 3c", "step 3d", "step 3e", "step 3f", "step 3g", "step 3h", "step 3i"],
      "group_5": ["step 3d-view", "step 3e-view"],
      "group_6": ["step 5"],
      "group_7": ["step 6"]
    }
  },

  "post_setup_checklist": [
    "✅ Global Master Context에 개인 정보 입력",
    "✅ 바이브코딩 Domain Context에 프로젝트 정보 입력",
    "✅ Quick Paste Block에 Global + Domain Context 내용 합쳐서 동기화",
    "✅ 첫 AI 세션 시작 → Quick Paste 복사 → AI에게 붙여넣기 → 작업 수행",
    "✅ 세션 종료 시 '세션 종료 정리해줘' → AI 출력을 Session Log에 복붙",
    "✅ 2주 운영 후 불편한 점 메모 → System Improvement Log에 기록",
    "✅ 1달 후 두 번째 도메인 추가 검토"
  ]
}

//사용자는 skill을 생성해서 자동화 하길 원함.
