# 실습 1: Claude 사용법
## step 2: 첫 대화
> 안녕하세요! 저는 한세대학교 융합보안학과 3학년입니다.
Claude의 특징과 장점을 간단히소개해주세요. ChatGPT와 다른 점 3가지도 알려주세요.

### 주요 특징
- 안전성 중심 설계 — Anthropic은 AI 안전 연구에 특화된 회사로, Claude는 헌법적 AI(Constitutional AI) 방식으로 훈련되어 윤리적 판단을 중시합니다.
- 긴 문맥 처리 — 매우 긴 문서나 대화도 일관성 있게 이해하고 처리할 수 있습니다.
- 꼼꼼하고 신중한 답변 — 모르는 건 모른다고 하고, 불확실한 정보는 명시합니다.
- 코드·분석·글쓰기 모두 고르게 강합니다.

### ChatGPT와 다른 점 3가지
| 구분 | Claude | ChatGPT |
|------|--------|---------|
| 만든 곳 | Anthropic (안전 연구 중심) | OpenAI |
| 설계 철학 | Constitutional AI — 가치 정렬·안전성 우선 | RLHF 기반, 범용성·유용성 우선 |
| 응답 스타일 | 신중하고 장문에 강함, 불확실성 명시 | 빠르고 간결, 플러그인·도구 생태계 풍부 |

## Step 3: 프롬프트 5대 원칙 적용
| 원칙 | Claude 적용 여부 | 확인 예시 |
|------|----------------|-----------|
| 명확성 (구체적으로 질문) | ✅ 동일 적용 | 아까 한 질문처럼 역할+요청 명시 |
| 역할 부여 | ✅ 동일 적용 | "당신은 보안 전문가입니다" 등 |
| 출력 형식 지정 | ✅ 동일 적용 | "표로 정리해줘", "3줄 요약" 등 |
| 단계적 요청 | ✅ 동일 적용 | 복잡한 작업을 순서대로 나눠서 |
| 예시 제공 | ✅ 동일 적용 | 원하는 형식의 예시를 먼저 보여주기 |


# 실습2: 긴문서분석
## Step 1: PDF 문서 업로드
(AI 디지털전환 6주차 수업 pdf(1차시,2차시)
## Step 2:  문서 요약 요청 
### 1. 전체 내용 3줄 요약
> Claude는 Anthropic이 개발한 AI로, Constitutional AI 방식을 통해 안전성과 정직함을 핵심 가치로 삼는다. Claude Opus 4.5는 200K 토큰 컨텍스트와 SWE-bench 1위의 코딩 능력을 갖추고 있으며, Computer Use 기능으로 직접 컴퓨터 조작도 가능하다. ChatGPT와 비교 시 코딩·논리 분석·안전성은 Claude가, 창의적 글쓰기·이미지 생성·한국어·최신 정보는 ChatGPT가 강점을 가지며, 상황에 맞는 AI를 선택하는 것이 핵심이다.

### 2. 핵심 키워드 5개
Constitutional AI / 200K 토큰 컨텍스트 / SWE-bench / Computer Use / AI 도구 선택 가이드

### 3. 중요한 내용 5가지
- Anthropic은 2021년 OpenAI 출신 연구진이 AI 안전성에 집중하기 위해 설립했으며, Claude라는 이름은 정보 이론의 아버지 Claude Shannon에서 유래했다.
- Constitutional AI는 AI에게 헌법처럼 따라야 할 원칙(Helpful / Harmless / Honest)을 주고 스스로 학습·평가·수정하게 하는 훈련 방식이다.
- Claude Opus 4.5는 약 500페이지 분량의 200K 토큰 컨텍스트를 지원하며, GPT-5.2의 128K 대비 약 1.5배 더 긴 문서를 처리할 수 있다.
- 코딩 능력에서 Claude는 SWE-bench Verified 1위로 실제 소프트웨어 개발 벤치마크 최고 성능을 기록하고 있으며, 디버깅·리팩토링·코드 리뷰에서 전문 개발자 수준이다.
- AI 선택 기준으로 긴 문서 분석·복잡한 코딩·논리적 분석·안전성이 중요한 상황에서는 Claude, 창의적 글쓰기·이미지 생성·최신 정보·한국어 자연스러움이 필요할 때는 ChatGPT가 적합하다.
### 4. 배울 수있는점
> AI 도구를 하나만 고집하지 말고 각 도구의 강점을 파악해 상황에 맞게 선택하는 능력이 중요하다. 특히 보안·금융 등 민감한 분야에서는 Constitutional AI 기반의 안전성이 높은 Claude가 더 적합할 수 있다는 점도 기억해두면 좋다.

## 문서 기반 Q&A
### 이 문서에서 Constitutional AI에 대해 어떻게 설명하고 있나요?
정의AI에게 헌법처럼 따라야 할 원칙을 주고 스스로 학습하게 하는 방식으로, 사람의 직접적인 피드백 의존도를 줄이면서도 안전한 AI를 구현하는 훈련 방법이다.

작동 원리 (3단계)
1. AI가 응답 생성
2. 헌법 원칙에 따라 자체 평가 (해롭지 않은가? 정직한가?)
3.원칙 위반 시 스스로 수정

핵심 원칙 3H
| 원칙 | 내용 |
|------|------|
| Helpful | 사용자에게 진정으로 도움이 되는 응답 |
| Harmless | 해로운 내용, 위험한 정보 생성 거부 |
| Honest | 불확실하면 모른다고 인정, 환각 최소화 |

###  이문서의주장에반대할수있는논점은무엇일까요?
> 문서는 전반적으로 Claude의 강점을 부각하고 있는데, 반론을 몇 가지 제기할 수 있어요.
① "코딩은 Claude가 최강"에 대한 반론
SWE-bench는 특정 유형의 벤치마크일 뿐이고, 실제 개발 현장에서는 GPT의 방대한 플러그인 생태계와 GitHub Copilot 연동이 더 실용적일 수 있다. 벤치마크 점수 = 실무 우위라고 단정하기 어렵다.
② "안전성 = Constitutional AI"에 대한 반론
Constitutional AI가 안전성을 보장한다고 하지만, AI 스스로 윤리 원칙을 평가하고 수정하는 방식이 실제로 얼마나 신뢰 가능한지는 여전히 연구 중인 영역이다. ChatGPT도 지속적으로 안전장치를 강화하고 있어 격차가 줄어들고 있다.
③ "한국어는 ChatGPT가 더 좋다"에 대한 반론
슬라이드 작성 시점 기준이라 현재(2026년)는 Claude의 한국어 능력도 상당히 향상되었고, 실제 체감 차이는 크지 않을 수 있다.
④ "상황에 맞는 AI를 선택하라"는 주장 자체에 대한 반론
두 가지 AI를 모두 유료로 구독하면 월 $40 이상의 비용이 발생한다. 비용 대비 효율을 따지면 하나를 깊게 익히는 전략이 더 현실적일 수 있다.

# 실습3: 코딩보조심화-코드생성
## 복잡한프로그램생성요청
### Python으로 할 일 관리 프로그램(To-Do List)을 만들어줘.
요구사항:
1. 할 일 추가
2. 할 일 목록 보기
3. 할 일 완료 표시
4. 할 일 삭제
5. 파일에 저장하고 불러오기 (JSON)
* 조건: 함수로 모듈화, 예외 처리 포함, 상세한 주석, 사용자 친화적인 메뉴 인터페이스

```
import json
import os

TODO_FILE = "todos.json"

# ─────────────────────────────────
# 파일 입출력 함수
# ─────────────────────────────────

def load_todos():
    """JSON 파일에서 할 일 목록을 불러온다."""
    if not os.path.exists(TODO_FILE):
        return []
    try:
        with open(TODO_FILE, "r", encoding="utf-8") as f:
            return json.load(f)
    except (json.JSONDecodeError, IOError):
        print("⚠️  파일을 불러오는 중 오류가 발생했습니다. 빈 목록으로 시작합니다.")
        return []

def save_todos(todos):
    """할 일 목록을 JSON 파일에 저장한다."""
    try:
        with open(TODO_FILE, "w", encoding="utf-8") as f:
            json.dump(todos, f, ensure_ascii=False, indent=2)
    except IOError:
        print("⚠️  파일 저장 중 오류가 발생했습니다.")

# ─────────────────────────────────
# 핵심 기능 함수
# ─────────────────────────────────

def add_todo(todos):
    """새로운 할 일을 추가한다."""
    task = input("추가할 할 일을 입력하세요: ").strip()
    if not task:
        print("⚠️  내용을 입력해주세요.")
        return
    todos.append({"task": task, "done": False})
    save_todos(todos)
    print(f"✅ '{task}' 추가 완료!")

def view_todos(todos):
    """할 일 목록을 출력한다."""
    if not todos:
        print("📋 할 일이 없습니다.")
        return
    print("\n📋 할 일 목록")
    print("─" * 30)
    for i, item in enumerate(todos, 1):
        status = "✔" if item["done"] else "○"
        print(f"  {i}. [{status}] {item['task']}")
    print("─" * 30)

def complete_todo(todos):
    """선택한 할 일을 완료 처리한다."""
    view_todos(todos)
    if not todos:
        return
    try:
        num = int(input("완료할 번호를 입력하세요: "))
        if 1 <= num <= len(todos):
            todos[num - 1]["done"] = True
            save_todos(todos)
            print(f"✅ '{todos[num - 1]['task']}' 완료 처리!")
        else:
            print("⚠️  올바른 번호를 입력하세요.")
    except ValueError:
        print("⚠️  숫자를 입력하세요.")

def delete_todo(todos):
    """선택한 할 일을 삭제한다."""
    view_todos(todos)
    if not todos:
        return
    try:
        num = int(input("삭제할 번호를 입력하세요: "))
        if 1 <= num <= len(todos):
            removed = todos.pop(num - 1)
            save_todos(todos)
            print(f"🗑️  '{removed['task']}' 삭제 완료!")
        else:
            print("⚠️  올바른 번호를 입력하세요.")
    except ValueError:
        print("⚠️  숫자를 입력하세요.")

# ─────────────────────────────────
# 메인 메뉴
# ─────────────────────────────────

def main():
    """프로그램 진입점 - 메뉴를 반복 출력한다."""
    todos = load_todos()
    print("📝 To-Do List 프로그램에 오신 걸 환영합니다!")

    while True:
        print("\n======= 메뉴 =======")
        print("  1. 할 일 추가")
        print("  2. 할 일 목록 보기")
        print("  3. 할 일 완료 표시")
        print("  4. 할 일 삭제")
        print("  0. 종료")
        print("====================")

        choice = input("번호를 선택하세요: ").strip()

        if choice == "1":
            add_todo(todos)
        elif choice == "2":
            view_todos(todos)
        elif choice == "3":
            complete_todo(todos)
        elif choice == "4":
            delete_todo(todos)
        elif choice == "0":
            print("👋 프로그램을 종료합니다.")
            break
        else:
            print("⚠️  올바른 번호를 입력하세요.")

if __name__ == "__main__":
    main()
```