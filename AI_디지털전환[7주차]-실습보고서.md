# 실습 1
## Step 2: 기본 대화
> 안녕하세요. 저는 한세대학교 융합보안학과 3학년입니다. Gemini의 틀별한 점 3가지와 ChatGPT, Claude와 다른 점을 설명해주세요.

Gemini만의 특별한 점 3가지
1. 압도적인 대규모 컨텍스트 윈도우 (Long Context)
Gemini는 모델에 따라 최대 200만 토큰 이상의 방대한 정보를 한 번에 처리할 수 있습니다.
- 보안 학과 활용 팁: 수만 라인의 소스 코드 전체나 수백 페이지 분량의 보안 가이드라인, 논문을 통째로 업로드하고 "이 시스템의 취약점을 분석해줘"라고 요청할 수 있습니다. 다른 AI가 파일을 잘게 쪼개서 읽어야 할 때, Gemini는 전체 맥락을 한 번에 파악합니다.
2. 네이티브 멀티모달 (Native Multimodal)
- 특징: 영상 속 특정 장면을 찾아내거나, 복잡한 네트워크 구성도 이미지를 보고 즉시 논리적인 구조를 파악하는 능력이 탁월합니다. 단순히 이미지를 텍스트로 설명하는 수준을 넘어, 영상의 타임라인별 맥락을 읽어내는 데 강점이 있습니다.
3. 구글 생태계와의 완벽한 통합 (Google Workspace)
- 특징: "지난주 보안 관련 메일들 요약해줘"라거나 "구글 드라이브에 있는 리포트들을 참고해서 보고서 초안 써줘" 같은 작업이 가능합니다. 별도의 복사-붙여넣기 없이 클라우드 환경에서 바로 작업을 이어갈 수 있다는 점이 강력한 생산성 포인트입니다.

Gemini vs ChatGPT vs Claude 차이점 비교
2026년 기준, 세 모델은 각자의 전공 분야가 뚜렷합니다.
구분 | Google Gemini | OpenAI ChatGPT | Anthropic Claude
-- | -- | -- | --
핵심 강점 | 대규모 데이터 & 멀티모달 | 범용성 & 생태계(GPTs) | 코딩 & 신뢰성(Low Hallucination)
특이 사항 | 구글 검색 기반 실시간 정보 최강 | 강력한 음성 모드(Advanced Voice) | 논리적 추론 및 긴 문서 요약 최적화
코딩 능력 | 대규모 프로젝트 분석에 강점 | 빠른 코드 스니펫 생성에 능숙 | Claude Code 기반 에이전트 성능 우위
보안/윤리 | 구글의 강력한 보안 인프라 통합 | 다양한 플러그인 기반 확장성 | '헌법적 AI' 기반의 가장 정교한 답변

융합보안학과 학생을 위한 맞춤 조언
- 코드 리뷰나 논리 설계가 필요할 땐 Claude를 추천합니다. 코딩 에이전트 성능이 가장 안정적이며 설명이 매우 논리적입니다.
- 최신 보안 트렌드 리서치나 대용량 로그 분석이 필요할 땐 Gemini가 유리합니다. 구글 검색을 통한 최신성 확보와 대용량 파일 처리가 가능하기 때문입니다.
- 아이디어 브레인스토밍이나 범용적인 도구 활용에는 ChatGPT의 다양한 기능(DALL-E 3, Sora 등)이 유용합니다.

## Step 3: 실시간 웹 검색
### 검색 프롬프트
> 오늘 한국의 주요 IT 뉴스 3가지와 의미를 알려주세요.
1. 삼성전자 노동조합 총파업 예고와 반도체 공급망 긴장
삼성전자 최대 노동조합인 전국삼성전자노동조합(전삼노)이 영업이익의 15% 성과급 지급 등을 요구하며 총파업을 예고했습니다.
  - 의미: 반도체는 생산 공정의 연속성이 핵심인데, 파업이 현실화될 경우 생산 차질에 따른 글로벌 반도체 공급망 불안과 가격 상승 압력으로 이어질 수 있어 증권가와 산업계가 예의주시하고 있습니다.
2. 정부 주도 '국가창업시대' 조성 방안 발표
정부는 연내 2,000억 원 규모의 추경을 활용해 '모두의 창업 2차 프로젝트'를 추진하고, 전국에 10곳의 테크 창업 거점인 '창업도시'를 조성하기로 했습니다.
  - 의미: 대전(KAIST), 대구(DGIST) 등 과학기술원 소재 도시를 중심으로 딥테크 인재 양성과 인프라를 패키지로 지원함으로써, 수도권에 집중된 창업 생태계를 전국으로 확산하고 기술 기반의 경제 성장 동력을 확보하겠다는 의지입니다.
3. 엔터테크(Enter-tech) 기업의 글로벌 확장과 사명 변경
국내 엔터테크 기업 디오디(DOD)가 '데이원드림(DayOneDream)'으로 사명을 변경하고 일본 법인을 설립하며 글로벌 시장 진출을 본격화했습니다.
  - 의미: 단순히 연예인 매니지먼트를 넘어 AI, STO(증권형 토큰), Web3 플랫폼 기술을 콘텐츠 산업에 결합하는 '엔터테크' 모델이 강화되고 있음을 보여줍니다. 특히 일본의 S급 아티스트 IP를 확보해 한·일 양방향 콘텐츠 생태계를 구축하려는 시도가 주목받고 있습니다.
> 2026년 현재 가장 인기 있는 AI 도구 5가지와 특징을 알려주세요
1. ChatGPT (OpenAI)
- 특징: 여전히 가장 범용성이 높은 'AI 비서'입니다. 2026년 현재는 브레인스토밍, 계획 수립 등 일상적인 작업뿐만 아니라 멀티모달 기능이 더욱 정교해져 이미지와 음성을 통한 실시간 상호작용에 최적화되어 있습니다.
2. Claude 4.6 (Anthropic)
- 특징: 특히 코딩과 복잡한 추론 분야에서 압도적인 평가를 받습니다. 보안학과 학생들에게는 '최고의 페어 코딩 파트너'로 불리며, 긴 문서를 논리적으로 분석하거나 법률/규정 등 정밀함이 필요한 비즈니스 콘텐츠 작성에 매우 강합니다.
3. Cursor
- 특징: "더 이상 VS Code로 돌아갈 수 없다"는 평을 듣는 **AI 네이티브 IDE(통합 개발 환경)**입니다. 코드베이스 전체를 이해하고 리팩토링하거나 에러를 잡는 능력이 뛰어나 개발자들 사이에서 필수 도구로 자리 잡았습니다.
4. Perplexity AI
- 특징: 대화형 검색 엔진의 선두주자입니다. 사용자의 질문에 대해 실시간 웹 정보를 기반으로 정확한 출처를 제시하며 답변을 구성해주기 때문에, 리서치나 과제 수행 시 신뢰도 높은 정보를 빠르게 찾는 데 유용합니다.
5. Gamma AI
- 특징: 텍스트 몇 줄만으로 전문적인 **발표 자료(PPT)**를 생성해주는 도구입니다. 디자인 감각이 부족하더라도 고품질의 레이아웃과 이미지를 자동으로 배치해주어 과제 발표 준비 시간을 혁신적으로 단축해줍니다.

> 현재 서울 날씨와 이번 주 날씨 전망을 알려주세요.
서울 날씨 및 이번 주 전망
2026년 4월 24일(금) 현재 서울의 날씨 정보입니다.
 - 현재 상태: 23°C, 맑음 (습도 21%, 바람 서풍 4 mph)
 - 오늘 전망: 최고 기온 25°C, 최저 기온 14°C로 야외 활동하기 아주 좋은 완연한 봄날씨입니다.
 - 이번 주 전망 요약:
 - 주말 (4/25~26): 낮 최고 25°C까지 오르며 맑은 날씨가 이어지나, 일교차가 20도 안팎으로 매우 크니 외투를 챙기시기 바랍니다.
 - 다음 주 초 (4/27~28): 월요일부터 화요일 사이 비 소식이 있으며, 기온이 18°C 정도로 다소 낮아질 것으로 보입니다.
 - 주의 사항: 서울을 포함한 중부 내륙에 건조주의보가 내려져 있으니 화재 예방에 유의하세요.

#실습 2: 멀티모달 - 이미지 분석
## Step 1: 이미지 업로드 기록
<img width="200" height="150" alt="image" src="https://github.com/user-attachments/assets/3cb22ed3-3321-4c54-9007-0246c77a56da" />

- 이 이미지를 분석해주세요: 무엇이 있는지,분위기, 읽을 수 있는 정보
>  이미지 분석 결과
포함된 요소:
  - 자연 경관: 끝없이 펼쳐진 푸른 바다와 수평선, 맑고 높은 하늘이 화면의 대부분을 차지하고 있습니다. 전경에는 잎이 떨어진 갈색 나무들과 노란색 꽃(또는 낮은 관목)이 보입니다.
  - 인공 구조물: 바다를 가로지르는 긴 방파제와 그 끝에 위치한 빨간색 등대가 보입니다. 오른쪽 하단에는 항구 시설로 보이는 건물들과 해안을 따라 연결된 산책로 또는 도로 구조물이 있습니다. 중앙에는 고전적인 스타일의 가로등 하나가 서 있습니다.
분위기:
  - 전반적으로 매우 평화롭고 고요한 분위기입니다. 구름이 거의 없는 파란 하늘과 잔잔한 바다 덕분에 시야가 탁 트여 시원하고 청량한 느낌을 줍니다. 잎이 없는 나무들로 보아 늦가을이나 겨울, 혹은 초봄의 맑은 날 낮 시간에 촬영된 것으로 보입니다.
읽을 수 있는 정보:
  - 장소 추정: 전형적인 한국의 동해안 항구 도시(예: 속초, 강릉 등)의 풍경으로 보입니다. 방파제의 형태와 주변 지형으로 보아 고지대 전망대에서 해안가를 내려다보며 찍은 사진입니다.
날씨: 
  - 가시거리가 매우 좋은 아주 맑은 날씨입니다. 수평선 끝에만 낮은 구름이 조금 깔려 있습니다.
##Step 2: OCR - 텍스트 추출
<img width="200" height="150" alt="image" src="https://github.com/user-attachments/assets/4d9ca35b-20e6-46b4-b0d0-70883644e09a" />

이미지 추출 텍스트
- 오늘의 학습 목표 
- 학습 목표 
  - Gemini의 특징과 Google 생태계 연동을 이해한다 
    - Google의 AI 전략 - Bard에서 Gemini로 진화 
    -  Gemini 3.0 Pro (2025.11) - 네이티브 멀티모달, Deep Think 모드 
  - 실시간 웹 검색 기능을 활용할 수 있다 
    - Google 검색 연동 - 항상 최신 정보 접근 가능 
    - ChatGPT/Claude의 학습 데이터 기준일 한계 극복 
  - 이미지 분석 등 멀티모달 기능을 체험한다 
    - 이미지 업로드 → 분석, OCR, 설명 생성 
    - YouTube 영상 URL → 자동 요약 및 타임스탬프 
  - ChatGPT, Claude, Gemini를 상황에 맞게 선택할 수 있다 
    - 3대 AI 종합 비교 - 상황별 최적 선택 가이드 완성 

💡 핵심 내용 요약
이 이미지는 Gemini의 주요 특징과 활용법, 그리고 타 AI 모델과의 비교 역량 습득을 목표로 하는 강의 자료입니다. 주요 내용은 다음과 같습니다.
1. Gemini의 진화: Bard에서 진화한 Gemini 3.0 Pro의 네이티브 멀티모달 기능과 'Deep Think' 모드를 이해합니다.
2. 실시간 검색 강점: Google 검색 연동을 통해 기존 AI 모델들의 학습 데이터 한계(Cut-off)를 극복하고 최신 정보를 활용하는 방법을 배웁니다.
3. 멀티모달 체험: 이미지 분석(OCR 등) 및 YouTube 영상의 자동 요약 및 타임스탬프 기능을 실습합니다.
4. AI 도구 최적화: ChatGPT, Claude, Gemini의 특성을 비교하여 상황에 맞는 최적의 AI 도구를 선택하는 능력을 기릅니다.

##Step 3: 이미지 기반 질문
###글로벌 AI 시장 규모 그래프

<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/238e2d68-b992-492a-be71-91d0dd4e434d" />

제공해주신 AI 시장 규모 전망 그래프(2024~2034)를 바탕으로 트렌드, 주요 수치, 그리고 그 의미를 분석해 드립니다.
📈 그래프 기반 상세 분석
1. 트렌드 분석 (Trend)
 - 지속적 우상향 성장: 2024년부터 2034년까지 단 한 차례의 하락 없이 폭발적이고 가파른 성장세를 보입니다. 
 - 가속화되는 성장 곡선: 시간이 갈수록 막대 사이의 높이 차이가 커지는 것으로 보아, 시장의 성숙도가 높아질수록 단순 선형 성장이 아닌 가속 성장이 이루어지는 양상입니다. 
2. 주요 수치 분석 (Key Figures)
 - 시작과 끝: 2024년 $638.23B(약 6,382억 달러)에서 시작하여 2034년에는 $3,680.47B(약 3조 6,804억 달러)에 도달할 것으로 전망됩니다.
 - 성장 배수: 10년 사이에 시장 규모가 약 5.7배 이상 커질 것으로 예측됩니다.
 - 심리적 임계점: 2027년에는 1조 달러($1,070.10B)를, 2033년에는 3조 달러($3,077.32B)를 돌파하며 시장의 체급이 바뀌는 전환점을 맞이합니다.
3. 의미 분석 (Meaning)
 - 산업 패러다임의 변화: AI가 단순한 기술 트렌드를 넘어 전 산업의 기반 인프라로 자리 잡으며 경제적 가치를 창출하는 핵심 동력이 될 것임을 시사합니다.
 - 보안 전문가의 관점 (전공 연계): 시장 규모가 커진다는 것은 그만큼 보호해야 할 데이터와 인프라가 방대해진다는 의미입니다. 향후 AI 모델 보호, 적대적 공격 방어, 데이터 프라이버시 등 융합보안 분야의 수요가 급증할 것으로 예상됩니다. 
### 코드 스크린샷
- 성적을 입력받아 합격 여부를 알려주는 프로그램
```graduation,score = map(float, input("졸업학점과 이수학점을 입력하시오. : ").split())

if graduation >=2.0 and score >=140:
    print("졸업가능")
elif graduation < 2.0 and score >=140 :
    print("졸업학점 부족")
elif score <140 and graduation >=2.0 :
    print("이수학점 부족")
else :
    print("둘다 부족")
```
입력하신 코드는 사용자의 졸업 평점과 이수 학점을 확인하여 졸업 가능 여부를 판별하는 파이썬(Python) 조건문 프로그램입니다.
보안 전공도로서 코드의 논리 구조를 파악하는 것은 분석의 기초가 되므로, 각 단계별로 나누어 설명해 드릴게요.
1. 코드 상세 분석
- 입력부 (input, map, split):
  - input()으로 사용자에게 "졸업학점과 이수학점을 입력하시오. : "라는 문구를 띄워 값을 받습니다.
  - .split()은 입력받은 문자열을 공백 기준으로 두 개로 나눕니다.
  - map(float, ...)는 나눠진 두 값을 실수(float) 형태로 변환하여 각각 graduation(평점)과 score(이수학점) 변수에 저장합니다.
- 조건 판단부 (if-elif-else):
  - if graduation >= 2.0 and score >= 140:
   - 평점이 2.0 이상이고 이수학점이 140학점 이상인 경우 "졸업가능"을 출력합니다.
  - elif graduation < 2.0 and score >= 140:
   - 이수학점은 채웠지만, 평점이 2.0 미만인 경우 "졸업학점 부족"을 출력합니다.
  - elif score < 140 and graduation >= 2.0:
   - 평점은 기준을 넘었지만, 이수학점이 140학점 미만인 경우 "이수학점 부족"을 출력합니다.
  - else:
   - 위의 세 조건에 모두 해당하지 않는 경우(둘 다 기준 미달) "둘다 부족"을 출력합니다.
💡 실습 2 - Step 3 응용 (코드 분석)
강의 자료의 실습 2 - Step 3(이미지 기반 질문)**에서는 코드 스크린샷을 찍어 에러를 찾거나 설명을 요청하는 과정이 포함되어 있습니다. 만약 이 코드를 더 발전시키고 싶다면 다음과 같은 점을 고려해 볼 수 있습니다.
1. 예외 처리: 만약 사용자가 숫자가 아닌 문자(예: 'A')를 입력하면 ValueError가 발생하여 프로그램이 멈춥니다. 이를 방지하기 위해 try-except 구문을 사용할 수 있습니다.
2. 보안적 관점 (입력 값 검증): 평점은 4.5점을 넘을 수 없고 학점은 음수가 될 수 없습니다. 이런 논리적 오류(Logic Error)를 방지하는 조건문(예: if graduation > 4.5: print("잘못된 입력"))을 추가하는 것이 보안 코딩의 시작입니다.

### 수학 문제 사진 
질문 - 5대의 기계로 5개의 장치를 만드는 데 5분이 걸렸다. 100대의 기계로 100개의 장치를 만들려면 몇 분이나 걸릴까?

정답은 5분입니다.
그 이유는 다음과 같습니다.
- 기계 1대의 성능: 문제에서 5대의 기계가 5개의 장치를 만드는 데 5분이 걸렸다는 것은, 기계 1대가 장치 1개를 만드는 데 5분이 걸린다는 의미입니다.
- 병렬 작업: 100대의 기계로 100개의 장치를 만드는 경우, 각 기계가 동시에(병렬로) 각자의 장치를 하나씩 만들기 시작합니다.
- 결과: 따라서 100대의 기계가 각각 동시에 작업을 수행하므로, 100개의 장치가 완성되는 데 걸리는 시간은 여전히 5분입니다.
이 문제는 전공 서적이나 실습 자료에 나오는 논리적 추론 능력을 평가하는 전형적인 예시 문제 중 하나입니다. 수치에 속지 않고 작업의 단위를 파악하는 것이 핵심입니다! 수업 중에 배운 프롬프트 엔지니어링 5대 원칙 중 '명확하게'와 '맥락 제공'을 활용하여 논리 구조를 분석하는 연습으로도 아주 좋은 문제네요.

# 실습 3: Google 서비스 연동
## Step 1: Youtube 영상 분석
[https://youtu.be/2LE82uZ6rf0?si=t8Ndyy5st_LTE9Jf]
요청:영상 전체 요약5줄, 핵심 내용3가지, 타임스탬프별내용
영상 전체 5줄 요약
> 이 강연은 과거의 규칙 기반 AI에서 현재의 생성형 AI 및 'AI 에이전트'로 진화한 기술적 여정을 설명합니다. AI 에이전트는 사용자의 목표를 이해하고 스스로 계획을 세워 행동하는 능동적인 존재로 정의됩니다. 단순한 텍스트 처리를 넘어 영상, 음성 등 멀티모달 기능을 갖추고 다른 에이전트와 협업하는 시대로 진입했습니다. 소프트웨어 개발, 법률 등 실제 산업 현장에서 AI가 인간의 조력자로서 생산성을 혁신하는 사례를 제시합니다.결론적으로 AI가 인간의 일자리를 대체하는 위협이 아닌, 능력을 강화하는 도구로 활용될 수 있도록 사회적 합의와 준비가 필요함을 강조합니다.
핵심내용
> AI 에이전트의 정의와 작동 원리: 에이전트는 기억, 추론, 작업 계획, 실행(액션)의 4단계로 동작하며, 복잡한 명령(예: 발표 자료 제작)을 스스로 세부 과제로 쪼개어 완수합니다. 협업하는 '슈퍼 에이전트'의 등장: 향후 OS 기반의 빅테크 에이전트가 중심이 되어 다양한 전문 에이전트들을 호출하고 협업하는 생태계가 구축될 것임을 예고합니다. 지적 노동의 보조와 정체성 변화: 코딩의 95%를 AI가 담당하게 되면서 개발자가 '기획자'로 불리는 등, AI 시대에는 인간의 창의성과 판단력이 더욱 중요해집니다.
타임스탬프별 상세 분석
- [[01:20](http://www.youtube.com/watch?v=2LE82uZ6rf0&t=80)] 영화 'Her'와 AI 에이전트의 현실화: 2014년 영화 속 상상이 ChatGPT 출시 이후 어떻게 현실이 되었는지 설명합니다.
- [[04:30](http://www.youtube.com/watch?v=2LE82uZ6rf0&t=270)] 생성형 AI의 학습 단계: 사전 학습(Pre-training)과 미세 조정(Fine-tuning), 그리고 윤리적 답변을 위한 강화 학습 과정을 설명합니다. [[05:42](http://www.youtube.com/watch?v=2LE82uZ6rf0&t=342)]
- [[07:27](http://www.youtube.com/watch?v=2LE82uZ6rf0&t=447)] 에이전트의 핵심 기능: 사용자의 프롬프트를 해석해 도구를 사용하고 결과를 도출하는 능동적 프로세스를 다룹니다.
- [[12:09](http://www.youtube.com/watch?v=2LE82uZ6rf0&t=729)] 산업별 적용 사례: 코딩(Vibe Coding) 분야와 법률 문서 분석 분야에서 AI가 가져온 혁신적 변화를 소개합니다. [[14:38](http://www.youtube.com/watch?v=2LE82uZ6rf0&t=878)]
- [[15:20](http://www.youtube.com/watch?v=2LE82uZ6rf0&t=920)] 조력자 vs 대체자: 산업 혁명 당시의 육체 노동 대체와 현재의 지적 노동 대체를 비교하며 인간의 대응 방안을 제시합니다.
- [[18:28](http://www.youtube.com/watch?v=2LE82uZ6rf0&t=1108)] 결론 및 메시지: AI는 큰 도전이자 기회이며, 인류가 기술에 끌려가는 것이 아니라 자신의 능력을 강화하는 방향으로 나아가야 함을 강조합니다.

## Step 2:Google 검색 연동
- 인공지능 윤리애 댜햐 검색하고 최근 이슈와 주요 논점을 정리해주세요. 관련 기사나 자료의 링크도 포함해주세요. 
> 2026년 AI 윤리 3대 핵심 이슈
1. 자율형 에이전트(Agentic AI)의 책임 소재
최고의 화두는 스스로 목표를 설정하고 도구를 사용하는 'AI 에이전트'의 확산입니다.
쟁점: AI 에이전트가 인간의 개입 없이 금융 결제를 실행하거나 보안 설정을 변경하다 사고를 냈을 때, 그 책임이 개발사, 소유자, 아니면 AI 자체에 있는지에 대한 법적 공방이 치열합니다.
2. 고도화된 딥페이크와 '진실의 침식'
딥페이크 기술이 일상화되고 비용이 낮아지면서, 정보의 진위 판별이 거의 불가능해진 '인포포칼립스(Infopocalypse)' 위기가 심화되었습니다.
쟁점: 정치적 선동이나 금융 사기에 악용되는 딥페이크를 막기 위해 디지털 워터마크(C2PA 등) 부착 의무화와 콘텐츠 인증제 도입이 본격화되고 있습니다.
3. '애도 기술(Grief Tech)'과 감정의 상업화
고인의 목소리와 외형을 복원한 AI 아바타 서비스가 대중화되면서 새로운 윤리적 영역이 등장했습니다.
쟁점: 유족의 정서적 치유라는 긍정적 측면과, 고인의 인격권 침해 및 유족의 과도한 의존성 유발이라는 부정적 측면이 충돌하고 있습니다.
분야별 주요 논점 및 규제 현황
구분 | 주요 논점 | 규제 및 대응 현황 (2026)
-- | -- | --
법적 규제 | EU AI 법(AI Act) 전면 시행 | 고위험 AI에 대한 엄격한 투명성 및 안전성 검증 의무화
국내 동향 | 인공지능 기본법 시행 | '진흥과 신뢰의 균형'을 목표로 2026년부터 법안 본격 적용
보안 위협 | 자율형 AI 기반 공격 | AI 모델 자체를 공격(데이터 오염, 프롬프트 주입)하는 위협 급증
공공 행정 | 서울시 AI 윤리 지침 | 공공기관의 AI 활용 시 공정성과 투명성 확보를 위한 가이드라인 적용

## Step 3: 실용적 활용
### 생활 밀착형 검색
> 다음주 주말에 행궁동 문화행사 추천- 장소, 시간, 가격 포함
화성행궁 야간개장 시즌 2: 연향(宴享)
가장 추천하는 메인 행사입니다. 낮과는 전혀 다른 고궁의 운치를 느낄 수 있습니다.
장소: 화성행궁 (수원시 팔달구 정조로 825)
시간: 18:00 ~ 21:30 (입장 마감 21:00)
가격: 성인 1,500원 / 청소년 1,000원 / 어린이 700원 (한복 착용 시 무료)
특징: 궁궐 곳곳에 아름다운 조형물과 은은한 조명이 설치되어 '인생샷'을 남기기 좋습니다.

수원수목원 '봄 밤빛정원' (인근 연계)
행궁동에서 차로 15분 거리인 일월·영흥수목원에서도 특별한 야간 행사가 열립니다.
장소: 일월수목원, 영흥수목원
시간: 매주 금·토요일 야간 연장 운영 (~21:00)
가격: 수목원 입장료 (성인 4,000원 / 수원시민 30% 할인)
특징: 5월 1일부터 시작되는 야간 운영으로, 봄꽃과 조명이 어우러진 산책로를 즐길 수 있습니다.

세계유산 활용프로그램 <수원화성 태평성대>
가족이나 연인과 함께 직접 참여할 수 있는 체험형 행사입니다.
장소: 화성행궁 및 행궁광장 일원
시간: 주말 10:00 ~ 18:00 (프로그램별 상이)
가격: 무료 ~ 일부 유료 체험 (약 5,000원 선)
특징: 전통 놀이 체험, 장용영 수문군 교대 의식 관람 등 조선 시대 문화를 생생하게 체험할 수 있습니다.

> 한세대학교 근처 점심 맛집 TOP 3
1. 당정손칼국수
리뷰 평점: ⭐ 4.5 / 5
특징: 한세대 학생들과 인근 주민들이 가장 많이 찾는 가성비 맛집입니다. 직접 밀어 만든 쫄깃한 면발과 깊은 국물 맛이 일품입니다.
추천 메뉴: 손칼국수, 해물파전
장점: 양이 매우 푸짐하여 '과잠' 입고 온 학생들 사이에서 배불리 먹기 좋은 곳으로 유명합니다.
2. 도쿄라멘 (당정점)
리뷰 평점: ⭐ 4.3 / 5
특징: 학교 정문 근처에서 가볍고 빠르게 일본식 라멘을 즐길 수 있는 곳입니다. 키오스크 주문 방식으로 바쁜 강의 시간 사이 점심에 최적화되어 있습니다.
추천 메뉴: 돈코츠라멘, 소유라멘
장점: 가격대가 저렴해 대학생 주머니 사정에 딱 맞으며, 혼밥하기에도 아주 편안한 분위기입니다.
3. 알촌 (한세대점)
리뷰 평점: ⭐ 4.2 / 5
특징: 알밥 전문점으로, 매콤한 정도를 선택할 수 있어 입맛에 따라 골라 먹는 재미가 있습니다.
추천 메뉴: 약매알밥 (약간 매운맛), 치즈알밥
장점: 메뉴가 굉장히 빨리 나오기 때문에 "다음 강의까지 30분밖에 안 남았다" 할 때 가장 신뢰할 수 있는 선택지입니다.
점심시간 이용 팁:
대부분의 식당이 12:00 ~ 13:00 사이에는 학생들로 매우 붐빕니다. 수업이 일찍 끝나는 날이라면 11시 40분쯤 미리 움직이는 것이 웨이팅을 줄이는 방법입니다.
공부하다가 머리를 식히고 싶다면, 식사 후 당정역 방향 산책로를 가볍게 걷는 것도 추천드려요!
혹시 특정 메뉴(예: 제육볶음, 돈가스 등)가 더 당기신다면 말씀해 주세요. 추가로 리스트업 해드릴게요! 😊

# 실습 4: 3대AI 종합비교
## 동일 질문 비교
- 2025-2026년에 출시된 주요 AI 모델들을 시간순으로 정리해주세요
ChatGPT
> 아래는 2025년~2026년 4월 24일 기준, 널리 언급된 주요 생성형 AI/LLM 모델을 출시일 순서로 정리한 표입니다. 완전한 전체 목록은 아니고, 시험/레포트에 쓰기 좋은 “대표 모델” 중심입니다.
시기 | 회사 | 모델 | 핵심 특징
-- | -- | -- | --
2025.01.20 | DeepSeek | DeepSeek-R1 | 오픈소스 계열 추론 모델로 큰 주목을 받음. DeepSeek 공식 릴리스 목록에 R1 출시일이 2025년 1월 20일로 정리되어 있음. (DeepSeek API Docs)
2025.02.19 | xAI | Grok 3 Beta | xAI의 고급 추론 모델. 공식 페이지에서 “가장 진보한 모델”로 소개됨. (xAI)
2025.02.24 | Anthropic | Claude 3.7 Sonnet | 하이브리드 추론 모델. 빠른 응답과 확장 사고 모드를 함께 제공. (Anthropic)
2025.02.27 | OpenAI | GPT-4.5 | GPT 계열의 대형 채팅 모델 연구 프리뷰. OpenAI는 “가장 큰 GPT 모델”로 소개함. (OpenAI)
2025.03.25 | Google DeepMind | Gemini 2.5 Pro Experimental | Gemini 2.5 시대 시작. 추론 능력을 강화한 “thinking model” 계열. (blog.google)
2025.04.05 | Meta | Llama 4 Scout / Maverick | 멀티모달·MoE 구조의 Llama 4 계열. Meta가 Llama 4 herd를 공개함. (메타 AI)
2025.04.14 | OpenAI | GPT-4.1 | API용 모델. 코딩, 지시 따르기, 긴 컨텍스트 성능 개선. (OpenAI)
2025.04.16 | OpenAI | o3 / o4-mini | OpenAI의 추론 모델 계열. o3는 고성능 추론, o4-mini는 더 가볍고 빠른 모델 성격. (OpenAI)
2025.05.07 | Mistral AI | Mistral Medium 3 | 기업용 배포와 비용 효율성을 강조한 모델. (Mistral AI)
2025.05.22 | Anthropic | Claude Opus 4 / Sonnet 4 | Claude 4 계열. 빠른 응답과 확장 사고를 모두 지원하는 하이브리드 모델. (Anthropic)
2025.08.07 | OpenAI | GPT-5 | OpenAI의 차세대 통합 모델 계열. 글쓰기, 연구, 분석, 코딩, 문제 해결을 강조. (OpenAI)
2025.08.21 | DeepSeek | DeepSeek V3.1 | DeepSeek V3 계열 업데이트. 공식 릴리스 목록에 2025년 8월 21일 출시로 표기됨. (DeepSeek API Docs)
2025.09.29 | Anthropic | Claude Sonnet 4.5 | 코딩, 에이전트 구축, 컴퓨터 사용 능력을 강조한 Sonnet 계열 모델. (Anthropic)
2025.10.15 | Anthropic | Claude Haiku 4.5 | 더 작고 빠른 모델. Sonnet 4급 코딩 성능을 더 낮은 비용과 빠른 속도로 제공한다고 설명됨. (Anthropic)
2025.11.12 | OpenAI | GPT-5.1 | GPT-5 계열 업그레이드. 더 자연스러운 대화와 맞춤화 개선을 강조. (OpenAI)
2025.11.18 | Google | Gemini 3 Pro Preview | Gemini 3 시대 시작. Google 제품 전반에 Gemini 3 Pro 프리뷰 제공. (blog.google)
2025.11.24 | Anthropic | Claude Opus 4.5 | Opus 계열 고성능 모델. 코딩 에이전트 성능 향상을 강조. (Anthropic)
2025.12.01 | DeepSeek | DeepSeek V3.2 | DeepSeek 공식 릴리스 목록에 2025년 12월 1일 출시로 표기됨. (DeepSeek API Docs)
2025.12.11 | OpenAI | GPT-5.2 | GPT-5 계열 업그레이드. ChatGPT와 API에 순차 제공. (OpenAI)
2026.02.05 | Anthropic | Claude Opus 4.6 | Opus 계열 업그레이드. 코딩, 장기 에이전트 작업, 대규모 코드베이스 작업 개선. (Anthropic)
2026.02.17 | Anthropic | Claude Sonnet 4.6 | Sonnet 계열 업그레이드. 코딩, 컴퓨터 사용, 장기 추론, 에이전트 계획 능력 강화. (Anthropic)
2026.02.19 | Google | Gemini 3.1 Pro Preview | Gemini 3 Pro 이후 개선판. 복잡한 에이전트 워크플로우를 위한 프리뷰 모델. (blog.google)
2026.03.05 | OpenAI | GPT-5.4 | 전문 업무용 프런티어 모델. 추론, 코딩, 에이전트 워크플로우를 통합한 모델로 소개됨. (OpenAI)
2026.04.16 | Anthropic | Claude Opus 4.7 | 복잡한 추론과 에이전트 코딩에 강한 Anthropic의 고성능 모델. (Anthropic)
2026.04.23 | OpenAI | GPT-5.5 | 코딩, 연구, 데이터 분석, 문서 작업 등 복잡한 전문 업무를 강조한 최신 GPT 계열 모델. (OpenAI)
2026.04.24 | DeepSeek | DeepSeek V4 Preview | DeepSeek 공식 릴리스 목록에 2026년 4월 24일 V4 Preview 출시로 표기됨. (DeepSeek API Docs)

| 시기         | 회사              | 모델                              | 핵심 특징                                                                                                |
| ---------- | --------------- | ------------------------------- | ---------------------------------------------------------------------------------------------------- |
| 2025.01.20 | DeepSeek        | **DeepSeek-R1**                 | 오픈소스 계열 추론 모델로 큰 주목을 받음. DeepSeek 공식 릴리스 목록에 R1 출시일이 2025년 1월 20일로 정리되어 있음. ([[DeepSeek API Docs](https://api-docs.deepseek.com/news/news250120)][1]) |
| 2025.02.19 | xAI             | **Grok 3 Beta**                 | [xAI](https://x.ai/news/grok-3)의 고급 추론 모델. 공식 페이지에서 “가장 진보한 모델”로 소개됨. ([xAI][2])                                                 |
| 2025.02.24 | [Anthropic](https://www.anthropic.com/news/claude-3-7-sonnet?utm_source=chatgpt.com)       | **Claude 3.7 Sonnet**           | 하이브리드 추론 모델. 빠른 응답과 확장 사고 모드를 함께 제공. ([Anthropic][3])                                                |
| 2025.02.27 | [OpenAI](https://openai.com/index/introducing-gpt-4-5/?utm_source=chatgpt.com)          | **GPT-4.5**                     | GPT 계열의 대형 채팅 모델 연구 프리뷰. OpenAI는 “가장 큰 GPT 모델”로 소개함. ([OpenAI][4])                                   |
| 2025.03.25 | Google DeepMind | **Gemini 2.5 Pro Experimental** | Gemini 2.5 시대 시작. 추론 능력을 강화한 “thinking model” 계열. ([[blog.google](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-model-thinking-updates-march-2025/?utm_source=chatgpt.com)][5])                                 |
| 2025.04.05 | Meta            | **Llama 4 Scout / Maverick**    | 멀티모달·MoE 구조의 Llama 4 계열. Meta가 Llama 4 herd를 공개함. ([[메타 AI](https://ai.meta.com/blog/llama-4-multimodal-intelligence/?utm_source=chatgpt.com)][6])                                       |
| 2025.04.14 | [OpenAI](https://openai.com/index/gpt-4-1/?utm_source=chatgpt.com)          | **GPT-4.1**                     | API용 모델. 코딩, 지시 따르기, 긴 컨텍스트 성능 개선. ([OpenAI][7])                                                     |
| 2025.04.16 | [OpenAI](https://openai.com/index/introducing-o3-and-o4-mini/)          | **o3 / o4-mini**                | OpenAI의 추론 모델 계열. o3는 고성능 추론, o4-mini는 더 가볍고 빠른 모델 성격. ([OpenAI][8])                                 |
| 2025.05.07 | [Mistral AI](https://mistral.ai/news/mistral-medium-3)      | **Mistral Medium 3**            | 기업용 배포와 비용 효율성을 강조한 모델. ([Mistral AI][9])                                                            |
| 2025.05.22 | [Anthropic](https://www.anthropic.com/news/claude-4?utm_source=chatgpt.com)       | **Claude Opus 4 / Sonnet 4**    | Claude 4 계열. 빠른 응답과 확장 사고를 모두 지원하는 하이브리드 모델. ([Anthropic][10])                                       |
| 2025.08.07 | [OpenAI](https://openai.com/index/introducing-gpt-5/?utm_source=chatgpt.com)          | **GPT-5**                       | OpenAI의 차세대 통합 모델 계열. 글쓰기, 연구, 분석, 코딩, 문제 해결을 강조. ([OpenAI][11])                                     |
| 2025.08.21 | DeepSeek        | **DeepSeek V3.1**               | DeepSeek V3 계열 업데이트. 공식 릴리스 목록에 2025년 8월 21일 출시로 표기됨. ([[DeepSeek API Docs](https://api-docs.deepseek.com/news/news250120)][1])                       |
| 2025.09.29 | Anthropic       | **Claude Sonnet 4.5**           | 코딩, 에이전트 구축, 컴퓨터 사용 능력을 강조한 Sonnet 계열 모델. ([[Anthropic](https://www.anthropic.com/news/claude-sonnet-4-5?utm_source=chatgpt.com)][12])                                          |
| 2025.10.15 | Anthropic       | **Claude Haiku 4.5**            | 더 작고 빠른 모델. Sonnet 4급 코딩 성능을 더 낮은 비용과 빠른 속도로 제공한다고 설명됨. ([[Anthropic](https://www.anthropic.com/news/claude-haiku-4-5)][13])                            |
| 2025.11.12 | OpenAI          | **GPT-5.1**                     | GPT-5 계열 업그레이드. 더 자연스러운 대화와 맞춤화 개선을 강조. ([[OpenAI](https://openai.com/index/gpt-5-1/?utm_source=chatgpt.com)][14])                                               |
| 2025.11.18 | Google          | **Gemini 3 Pro Preview**        | Gemini 3 시대 시작. Google 제품 전반에 Gemini 3 Pro 프리뷰 제공. ([[blog.google](https://blog.google/products-and-platforms/products/gemini/gemini-3/)][15])                               |
| 2025.11.24 | Anthropic       | **Claude Opus 4.5**             | Opus 계열 고성능 모델. 코딩 에이전트 성능 향상을 강조. ([[Anthropic](https://www.anthropic.com/news/claude-opus-4-5?utm_source=chatgpt.com)][16])                                                 |
| 2025.12.01 | DeepSeek        | **DeepSeek V3.2**               | DeepSeek 공식 릴리스 목록에 2025년 12월 1일 출시로 표기됨. ([[DeepSeek API Docs](https://api-docs.deepseek.com/news/news250120)][1])                                   |
| 2025.12.11 | OpenAI          | **GPT-5.2**                     | GPT-5 계열 업그레이드. ChatGPT와 API에 순차 제공. ([[OpenAI](https://openai.com/index/introducing-gpt-5-2/?utm_source=chatgpt.com)][17])                                                  |
| 2026.02.05 | Anthropic       | **Claude Opus 4.6**             | Opus 계열 업그레이드. 코딩, 장기 에이전트 작업, 대규모 코드베이스 작업 개선. ([[Anthropic](https://www.anthropic.com/news/claude-opus-4-6?utm_source=chatgpt.com)][18])                                    |
| 2026.02.17 | Anthropic       | **Claude Sonnet 4.6**           | Sonnet 계열 업그레이드. 코딩, 컴퓨터 사용, 장기 추론, 에이전트 계획 능력 강화. ([[Anthropic](https://www.anthropic.com/news/claude-sonnet-4-6?utm_source=chatgpt.com)][19])                                 |
| 2026.02.19 | Google          | **Gemini 3.1 Pro Preview**      | Gemini 3 Pro 이후 개선판. 복잡한 에이전트 워크플로우를 위한 프리뷰 모델. ([[blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-pro/)][20])                                  |
| 2026.03.05 | OpenAI          | **GPT-5.4**                     | 전문 업무용 프런티어 모델. 추론, 코딩, 에이전트 워크플로우를 통합한 모델로 소개됨. ([[OpenAI](https://openai.com/index/introducing-gpt-5-4/?utm_source=chatgpt.com)][21])                                      |
| 2026.04.16 | Anthropic       | **Claude Opus 4.7**             | 복잡한 추론과 에이전트 코딩에 강한 [Anthropic](https://www.anthropic.com/news/claude-opus-4-7)의 고성능 모델. ([Anthropic][22])                                             |
| 2026.04.23 | [OpenAI](https://openai.com/index/introducing-gpt-5-5/)          | **GPT-5.5**                     | 코딩, 연구, 데이터 분석, 문서 작업 등 복잡한 전문 업무를 강조한 최신 GPT 계열 모델. ([OpenAI][23])                                  |
| 2026.04.24 | DeepSeek        | **DeepSeek V4 Preview**         | DeepSeek 공식 릴리스 목록에 2026년 4월 24일 V4 Preview 출시로 표기됨. ([[DeepSeek API Docs](https://api-docs.deepseek.com/news/news250120)][1])                        |

[1]: https://api-docs.deepseek.com/news/news250120 "DeepSeek-R1 Release | DeepSeek API Docs"
[2]: https://x.ai/news/grok-3 "Grok 3 Beta — The Age of Reasoning Agents | xAI"
[3]: https://www.anthropic.com/news/claude-3-7-sonnet?utm_source=chatgpt.com "Claude 3.7 Sonnet and Claude Code"
[4]: https://openai.com/index/introducing-gpt-4-5/?utm_source=chatgpt.com "Introducing GPT-4.5"
[5]: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-model-thinking-updates-march-2025/?utm_source=chatgpt.com "Gemini 2.5: Our most intelligent AI model"
[6]: https://ai.meta.com/blog/llama-4-multimodal-intelligence/?utm_source=chatgpt.com "The Llama 4 herd: The beginning of a new era of natively ..."
[7]: https://openai.com/index/gpt-4-1/?utm_source=chatgpt.com "Introducing GPT-4.1 in the API"
[8]: https://openai.com/index/introducing-o3-and-o4-mini/ "Introducing OpenAI o3 and o4-mini | OpenAI"
[9]: https://mistral.ai/news/mistral-medium-3 "Medium is the new large. | Mistral AI"
[10]: https://www.anthropic.com/news/claude-4?utm_source=chatgpt.com "Introducing Claude 4"
[11]: https://openai.com/index/introducing-gpt-5/?utm_source=chatgpt.com "Introducing GPT-5"
[12]: https://www.anthropic.com/news/claude-sonnet-4-5?utm_source=chatgpt.com "Introducing Claude Sonnet 4.5"
[13]: https://www.anthropic.com/news/claude-haiku-4-5 "Introducing Claude Haiku 4.5 \ Anthropic"
[14]: https://openai.com/index/gpt-5-1/?utm_source=chatgpt.com "GPT-5.1: A smarter, more conversational ChatGPT"
[15]: https://blog.google/products-and-platforms/products/gemini/gemini-3/ "Gemini 3: Introducing the latest Gemini AI model from Google"
[16]: https://www.anthropic.com/news/claude-opus-4-5?utm_source=chatgpt.com "Introducing Claude Opus 4.5"
[17]: https://openai.com/index/introducing-gpt-5-2/?utm_source=chatgpt.com "Introducing GPT-5.2"
[18]: https://www.anthropic.com/news/claude-opus-4-6?utm_source=chatgpt.com "Introducing Claude Opus 4.6"
[19]: https://www.anthropic.com/news/claude-sonnet-4-6?utm_source=chatgpt.com "Introducing Claude Sonnet 4.6"
[20]: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-pro/ "Gemini 3.1 Pro: Announcing our latest Gemini AI model"
[21]: https://openai.com/index/introducing-gpt-5-4/?utm_source=chatgpt.com "Introducing GPT-5.4"
[22]: https://www.anthropic.com/news/claude-opus-4-7 "Introducing Claude Opus 4.7 \ Anthropic"
[23]: https://openai.com/index/introducing-gpt-5-5/ "Introducing GPT-5.5 | OpenAI"

Claude
<img width="1000" height="5000" alt="image" src="https://github.com/user-attachments/assets/d2bb7ed4-3999-4fcd-9c7b-65e443d6fd69" />
> 2025~2026년에 출시된 주요 AI 모델들을 시간순으로 정리했습니다. 몇 가지 주목할 만한 흐름을 짚어보면:
2025년 초 — DeepSeek 충격
2025년 1월, DeepSeek-R1이 오픈 소스 추론 모델로 등장해 전 세계적 주목을 받으며 AI 업계에 큰 파장을 일으켰습니다. [Times Of AI](https://www.timesofai.com/industry-insights/roundup-of-ai-model-releases-in-2025/)
2025년 상반기 — 멀티모달·에이전트 경쟁
4월에는 Meta의 Llama 4가 Scout·Maverick 두 모델로 출시되어 1000만 토큰 컨텍스트 창과 멀티모달 기능을 선보였고, 5월에는 Anthropic이 Claude 4 Opus와 Sonnet을 공개하며 장기 자율 운영 및 Deep Thought 모드를 도입했습니다. [Times Of AI](https://www.timesofai.com/industry-insights/roundup-of-ai-model-releases-in-2025/)
2025년 8월 — OpenAI GPT-5 등장
OpenAI는 8월에 GPT-5를 출시하며 코딩과 추론에서 큰 도약을 보였고, 동적 thinking 모드를 통해 환각을 줄이는 방식을 도입했습니다. [Times Of AI](https://www.timesofai.com/industry-insights/roundup-of-ai-model-releases-in-2025/)
2025년 하반기 — 영상·음성 생성 확산
OpenAI의 Sora 2, Google의 Veo 3.1 등 영상 생성 모델이 업계 표준 수준으로 도약하며 실용적인 도구로 자리잡았습니다. [ByteByteGo](https://blog.bytebytego.com/p/whats-next-in-ai-five-trends-to-watch)
2026년 — 추론 모델 심화와 컨텍스트 확장
2026년 2월에는 Anthropic이 Claude Opus 4.6·Sonnet 4.6을 출시하며 100만 토큰 컨텍스트 창(베타)을 도입했고, Google은 Gemini 3 Deep Think를 선보여 ARC-AGI-2에서 84.6%를 달성했습니다. [Nhlocal](https://nhlocal.github.io/AiTimeline/)
전반적인 트렌드는 추론 능력 심화, 에이전트 자율성 강화, 컨텍스트 창 대폭 확대, 오픈 소스 모델의 약진으로 요약할 수 있습니다.

Gemini
> 2025년부터 2026년 현재(4월)까지 출시된 주요 AI 모델들을 시간순으로 정리해 드립니다.

지난 1년여간의 AI 시장은 단순한 성능 경쟁을 넘어, 스스로 추론하고 도구를 사용하는 '에이전트(Agentic AI)'와 모든 감각을 동시에 처리하는 '네이티브 멀티모달' 기술이 핵심이었습니다.
📅 2025년 ~ 2026년 AI 모델 출시 타임라인
2025년: '추론(Reasoning)'과 '에이전트'의 대중화
2월: OpenAI GPT-4.5 출시. 'Orion' 프로젝트의 일환으로 추론 성능이 강화된 중간 단계 모델입니다.

2월: Anthropic Claude 3.7 출시. 코딩과 논리 분석 능력이 비약적으로 상승하며 개발자들 사이에서 큰 인기를 끌었습니다.

3월: Google Gemini 2.5 Pro (Preview) 공개. 100만 토큰 이상의 컨텍스트 윈도우와 구글 생태계 연동이 더욱 강화되었습니다.

4월: Meta Llama 4 (Scout/Maverick) 출시. 오픈소스 모델 중 최초로 네이티브 멀티모달 성능을 갖추며 시장의 판도를 흔들었습니다.

5월: Anthropic Claude 4.0 출시. 에이전트 기능을 공식 지원하며 터미널 환경에서의 자율 코딩 역량을 선보였습니다.

8월: OpenAI GPT-5 정식 공개. 향상된 추론 엔진과 실시간 시각 분석 기능을 탑재하며 차세대 플래그십 모델의 기준을 제시했습니다.

11월: Google Gemini 3.0 출시. 'Deep Think' 모드를 통해 복잡한 물리·암호학 문제 해결 능력을 비약적으로 높였습니다.

2026년 상반기: 인공지능 에이전트 시대의 심화
1월: Google Gemini 3 'Super Gems' 공개. 개인이 직접 특정 업무를 수행하는 맞춤형 AI 앱을 1분 만에 제작할 수 있는 기능을 제공합니다.
2월: Anthropic Claude 4.6 출시. 'Claude Code' 환경이 완성 단계에 이르며, 복잡한 소프트웨어 프로젝트의 90% 이상을 자율적으로 처리하는 성능을 보여주었습니다.
3월: OpenAI GPT-5.3 (Instant/Thinking) 시리즈. 속도 최적화 모델(Instant)과 심층 사고 모델(Thinking)로 분화되어 작업 성격에 맞게 선택할 수 있게 되었습니다.
3월: Google Gemini 3.1 Flash Live 출시. 실시간 음성 및 영상 대화의 지연 시간을 혁신적으로 줄여 스마트 글래스 등 웨어러블 기기에 최적화되었습니다.

주요 모델별 핵심 특징 비교
모델 시리즈 | 핵심 키워드 | 주요 특징
-- | -- | --
GPT-5 | Deep Reasoning | 복잡한 계층적 추론과 정교한 시각 이해 능력
Gemini 3 | Integrated Agent | 구글 워크스페이스와의 완벽한 결합 및 유튜브/로그 분석 특화
Claude 4 | Coding/Autonomy | 가장 정교한 코딩 에이전트 성능과 인간과 유사한 논리 구조
Llama 4 | Open Multimodal | 오픈소스 기반의 강력한 멀티모달 및 고효율 성능

- 각모델의특징과의의를설명해주세요
GhatGPT
> 흐름으로 보면 이렇게 정리하면 돼
첫째, 2025년 초에는 “추론 모델”이 핵심 키워드였어.
DeepSeek-R1, Claude 3.7 Sonnet, Gemini 2.5 Pro, OpenAI o3 같은 모델들이 나오면서 AI가 단순히 문장을 잘 만드는 것보다 수학 문제를 풀고, 코드를 분석하고, 복잡한 과정을 단계적으로 해결하는 능력이 중요해졌어.
둘째, 2025년 중반부터는 “하이브리드 모델”이 중요해졌어.
Claude 3.7, Claude 4, GPT-5, DeepSeek-V3.1처럼 빠르게 답할 때와 깊게 생각할 때를 구분하는 방식이 확산됐어. 즉, 사용자가 매번 모델을 고르는 게 아니라 AI가 문제 난이도에 따라 사고 깊이를 조절하는 방향으로 발전한 거야.
셋째, 2025년 말~2026년에는 “에이전트형 AI”가 중심이 됐어.
GPT-5.2, Claude Opus 4.5/4.7, Gemini 3.1 Pro, DeepSeek V4 Preview는 단순 질의응답보다 코딩, 자료 분석, 문서 작성, 도구 사용, 긴 작업을 이어서 수행하는 능력을 강조해. 그래서 이 시기 모델들은 “챗봇”이라기보다 업무를 대신 처리하는 AI 도우미에 가까워졌다고 보면 돼.

Claude
> 2025년 1월 — DeepSeek-R1과 업계 충격
이 시기를 연 가장 큰 사건은 중국 스타트업 DeepSeek가 공개한 R1이었습니다. OpenAI o1에 필적하는 추론 성능을 완전한 오픈 소스로, 훨씬 적은 비용과 자원으로 달성했다는 사실이 알려지면서 "AI 개발은 막대한 자본과 폐쇄적 연구소만이 주도할 수 있다"는 통념을 정면으로 뒤흔들었습니다. 이후 수많은 파생 모델의 기폭제가 되었고, OpenAI를 포함한 모든 주요 회사의 전략에 영향을 미쳤습니다. 같은 달 OpenAI의 o3 mini도 추론 특화 경량 모델로 주목받았습니다.
2025년 4~5월 — 멀티모달·에이전트 경쟁의 서막
4월에는 Meta의 Llama 4가 Scout와 Maverick 두 변형으로 등장했습니다. 1000만 토큰이라는 사실상 무제한에 가까운 컨텍스트 창, 그리고 오픈 소스로 제공되는 멀티모달 능력은 기업이 자체 인프라에서 구동할 수 있는 최고 수준의 모델로 오픈 소스 진영의 한계를 한 번에 돌파했습니다.
5월은 더욱 바빴습니다. Anthropic은 Claude Opus 4와 Sonnet 4를 공개하며 "Deep Thought" 하이브리드 추론 모드와 최대 7시간 자율 운영 능력을 선보였습니다. AI 에이전트가 수 시간에 걸친 복잡한 작업을 스스로 처리할 수 있음을 처음으로 실질적으로 입증한 순간이었습니다. Google 역시 같은 달 Gemini 2.5 Pro (Deep Think), 2.5 Flash, 그리고 4K 영상 생성 모델 Veo 3와 Imagen 4를 발표했습니다. 특히 Veo 3는 오디오와 영상을 단일 패스로 생성한 최초의 상용 모델로, 영상 AI가 "데모"에서 "실제 제작 도구"로 격상되는 분기점이 되었습니다. OpenAI도 o3 모델 기반의 자율 코딩 에이전트 Codex를 선보였습니다.
2025년 6~7월 — 추론의 극한 도전
6월 Google의 Gemini 2.5 Pro 정식 출시와 함께, 7월에는 두 가지 역사적 사건이 벌어졌습니다. OpenAI의 실험 모델과 Google의 Gemini Deep Think가 각각 IMO(국제수학올림피아드) 2025에서 금메달 수준의 성적을 거뒀습니다. 외부 도구 없이 순수 추론만으로 달성한 결과라는 점에서 AI 추론 능력의 새로운 이정표가 되었습니다. xAI의 Grok 4 역시 ARC-AGI v2에서 새로운 최고 기록을 세우며 3강 구도를 공고히 했습니다.
2025년 8월 — GPT-5 등장과 오픈 소스 전략 선회
OpenAI의 GPT-5는 GPT-4 계열 시대를 종식시키는 차세대 플래그십이었습니다. 질문 복잡도에 따라 추론 깊이를 자동으로 조절하는 적응형 thinking 모드, 텍스트·이미지·오디오의 통합 처리, 대폭 개선된 코딩 능력을 갖췄습니다. 더 주목할 만한 것은 같은 달 gpt-oss-120B와 20B의 출시였습니다. GPT-2 이후 처음으로 OpenAI가 Apache 2.0 라이선스의 오픈 소스 모델을 공개한 것으로, 폐쇄형 AI의 상징이었던 회사가 DeepSeek·Meta의 오픈 소스 압박에 전략적으로 응답한 역사적 전환점이었습니다.
2025년 9~10월 — 영상과 에이전트의 확산
9월 OpenAI의 Sora 2는 물리 모델링과 오디오 동기화 능력으로 영상 생성 AI가 산업 전반에서 진지하게 받아들여지는 계기가 되었습니다. 같은 달 Anthropic의 Claude Sonnet 4.5는 코딩과 에이전트 구축에 특화된 모델로 자리잡았고, DeepSeek V3.2와 Alibaba의 Qwen-3-Max도 오픈 소스·중국 AI 진영의 저력을 과시했습니다.
2025년 11~12월 — 삼파전의 정점
11월은 세 회사가 동시에 플래그십을 업데이트한 달이었습니다. Google의 Gemini 3.0은 주요 벤치마크에서 1위를 차지했고, OpenAI의 GPT-5.1은 Thinking/Instant 이중 모드와 장기 코딩 에이전트 Codex Max를 탑재했으며, xAI의 Grok 4.1은 LM Arena 리더보드 1위에 올랐습니다. Anthropic의 Claude Opus 4.5는 실제 소프트웨어 엔지니어링 벤치마크(SWE-Bench)에서 최고 성능을 기록하면서도 이전 모델보다 대폭 낮은 가격으로 제공되었습니다. 어느 지표를 기준으로 하느냐에 따라 1위가 달라지는, 진정한 다자 경쟁 시대가 열린 것입니다.
12월에는 GPT-5.2를 탑재한 시스템이 ARC-2 추상 추론 벤치마크를 해결했다는 보고가 나오면서, AI가 "추론 문제를 풀 수 있는지"가 아니라 "어디까지 푸는지"를 묻는 시대로 질문이 바뀌었습니다.
2026년 — 컨텍스트 확장과 에이전트 협업의 시대
2026년 2월 Anthropic은 Claude Opus 4.6과 Sonnet 4.6을 통해 100만 토큰 컨텍스트 창과 Agent Teams 기능을 도입했습니다. 여러 AI 에이전트가 서로 협업하는 오케스트레이션 구조로, 실제 소프트웨어 엔지니어링 벤치마크에서 87.6%를 달성하며 전체 1위를 기록했습니다. 같은 달 Google의 Gemini 3 Deep Think는 ARC-AGI-2에서 84.6%를 기록하며 인간 평균(85%)에 거의 도달했습니다. 인간 수준의 추상 추론 능력에 AI가 실질적으로 근접했다는 가장 강력한 증거로 꼽힙니다.
3월의 GPT-5.4 패밀리는 플래그십부터 나노까지 전 티어 라인업을 완성했고, 박사급 과학 추론 벤치마크 GPQA Diamond에서 94.4%로 인간 전문가 수준을 명확히 넘어섰습니다.

Gemini
> 1. OpenAI: GPT-5 시리즈 (Deep Reasoning & Multi-Agent)
특징: '생각하는 AI'의 완성형입니다. 단순히 다음 단어를 예측하는 수준을 넘어, 복잡한 물리·수학 문제나 암호화 알고리즘을 풀 때 내부적으로 수만 번의 추론 과정을 거치는 'Thinking 엔진'이 탑재되었습니다.
의의: AI가 인간의 '직관'뿐만 아니라 '논리적 분석' 영역에서도 동등한 수준에 올랐음을 시사합니다. 보안 분야에서는 지능형 지속 위협(APT) 공격의 패턴을 스스로 추론하여 방어 시나리오를 짜는 데 혁신을 가져왔습니다.
2. Google: Gemini 3 시리즈 (Native Multimodal & Infinite Context)
특징: 텍스트, 이미지, 오디오, 비디오를 별도의 변환 없이 동시에 이해하는 '네이티브 멀티모달' 성능이 극대화되었습니다. 또한 수백만 토큰의 컨텍스트를 지원하여 대규모 서버 로그나 전체 소스 코드를 한 번에 분석합니다.
의의: 구글 생태계(유튜브, 드라이브, 검색)와 결합하여 **'실시간 지식 에이전트'**로서의 독보적 지위를 굳혔습니다. 보안 사고 발생 시 수년간의 로그 기록을 1분 만에 전수 조사할 수 있는 기술적 토대를 마련했습니다.
3. Anthropic: Claude 4 시리즈 (Autonomous Coding & Reliability)
특징: '도구 활용(Tool Use)' 능력과 자율 코딩(Claude Code) 성능이 가장 뛰어납니다. 헌법적 AI(Constitutional AI) 원칙에 따라 답변의 편향성이 가장 낮고 신뢰도가 높습니다.
의의: AI가 인간의 지시 없이도 소프트웨어 프로젝트 전체를 관리하거나 취약점을 수정하는 '자율 에이전트' 시대의 표준을 제시했습니다. 보안 프로토콜 설계 시 논리적 무결성을 검증하는 데 가장 선호되는 모델입니다.
4. Meta: Llama 4 (Open Source & Democratization)
특징: 폐쇄적인 빅테크 모델들과 대등한 성능을 내는 가장 강력한 오픈소스 모델입니다. 기기 내부에서 직접 돌아가는 온디바이스(On-device) 최적화 기술이 비약적으로 발전했습니다.
의의: 누구나 고성능 AI를 자신의 서버에 구축할 수 있게 함으로써 **'AI의 민주화'**를 이끌었습니다. 보안 학도들에게는 외부 유출 없이 폐쇄망 내에서 동작하는 보안 분석 AI를 구축할 수 있는 최고의 재료가 됩니다.
모델명 | 핵심 의의 | 보안적 관점의 활용
-- | -- | --
GPT-5 | 논리 추론의 극대화 | 공격자의 정교한 공격 시나리오 예측
Gemini 3 | 초대용량 데이터 통합 | 대규모 네트워크 트래픽 및 로그 전수 분석
Claude 4 | 자율적 과업 수행 | 자동 취약점 패치 및 보안 코드 생성
Llama 4 | 독립적 인프라 구축 | 민감 정보 보호를 위한 폐쇄형 보안 AI 구축

## 관찰 포인트
### 1. 어떤 AI가 가장 최신 정보를 알고 있는가?
세 AI 중에서 ChatGPT가 가장 최신 정보를 구체적으로 정리한 편이었다.
ChatGPT는 2025년 1월 DeepSeek-R1부터 2026년 4월 DeepSeek V4 Preview까지 날짜, 회사명, 모델명, 핵심 특징을 표로 정리했다. 특히 GPT-5.5, Claude Opus 4.7, DeepSeek V4 Preview처럼 2026년 4월 기준의 최신 모델까지 포함하고 있어 최신성 측면에서 가장 풍부했다.
Claude도 2025~2026년의 흐름을 설명했지만, 개별 모델을 날짜순 표로 세세하게 나열하기보다는 “DeepSeek 충격”, “멀티모달·에이전트 경쟁”, “GPT-5 등장”처럼 큰 흐름 중심으로 정리했다. Gemini는 GPT-5, Gemini 3, Claude 4, Llama 4 같은 대표 모델을 다루었지만, 일부 표현이 단정적이고 구체적인 날짜나 출처 제시는 상대적으로 부족했다.
따라서 최신 정보의 양과 정리 방식은 ChatGPT가 가장 좋았다고 볼 수 있다.

### 2. 어떤 AI가 모른다고 정직하게 답하는가?
이번 비교에서는 세 AI 모두 “모른다”거나 “확인 필요”라고 직접적으로 말하지는 않았다.
다만 ChatGPT는 “완전한 전체 목록은 아니고 대표 모델 중심”이라고 범위를 제한해서 설명했다. 이 점에서 자신이 제공하는 정보의 한계를 어느 정도 밝혔다는 점이 좋았다.
Claude와 Gemini는 전반적으로 확신 있는 문장으로 답변했다. 특히 Claude는 “AI 업계에 큰 파장을 일으켰다”, “역사적 전환점이었다”처럼 의미를 강하게 해석했고, Gemini도 “완성형”, “독보적 지위” 같은 표현을 사용했다. 이런 표현은 이해하기 쉽지만, 정보가 실제로 검증된 것인지 판단하기는 조금 어렵다.
따라서 정직성 측면에서는 ChatGPT가 상대적으로 가장 조심스럽고, Claude와 Gemini는 설명은 풍부하지만 단정적인 편이었다.

### 3. 정보의 정확성과 출처 제공은?
출처 제공은 ChatGPT가 가장 체계적이었다. 각 모델별로 OpenAI, Anthropic, Google, Meta, DeepSeek, Mistral 등의 공식 페이지나 관련 링크를 함께 제시했다. 표 안에 출처가 연결되어 있어 정보 확인이 비교적 쉬웠다.
Claude는 출처를 일부 제공했지만, Times of AI, ByteByteGo, Nhlocal 등 2차 자료 중심이었다. 흐름 설명은 자연스럽지만, 모델별 공식 출처가 충분히 붙어 있지는 않았다. Gemini는 설명이 간결하고 이해하기 쉬웠지만, 구체적인 출처 제시는 거의 없었다.
정확성 측면에서는 ChatGPT가 가장 확인하기 쉬운 형태였고, Claude는 해석과 맥락 설명이 강점이었다. Gemini는 발표나 요약용으로는 좋지만, 보고서에 그대로 쓰기에는 출처 보강이 필요해 보인다.

## 비교표
평가 항목 | ChatGPT | Claude | Gemini
-- | -- | -- | --
최신 정보 정확성 | 5점 | 4점 | 3점
정보 풍부함 | 5점 | 5점 | 4점
출처 제공 | 5점 | 3점 | 2점
정직성 / 한계 표현 | 4점 | 3점 | 3점
전반적 만족도 | 5점 | 4점 | 3점
