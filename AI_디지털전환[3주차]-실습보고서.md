###Activity 2: 포켓몬 AI 
<img width="1397" height="771" alt="image" src="https://github.com/user-attachments/assets/d1e84cc2-ede1-4159-9bf0-306665de6247" />
###AI가 포켓몬 타입을 구분하는 방법
학습방식
- Teachable MeChine은 각 타입별 포켓몬 이미지 15장을 학습해 색상과 형태 패턴을 분류 기준으로 사용했다.

타입별 색상 패턴
타입 | 주요 색상 | 대표 포켓몬
-- | -- | --
🔥 불 | 빨간색, 주황색 | 파이리, 리자몽
💧 물 | 파란색 | 꼬부기, 거북왕
🌿 풀 | 초록색 | 이상해씨, 나뭇잎

테스트 결과 및 한계
- 피카츄(전기타입)를 테스트했을 때 불타입 85% 로 잘못 분류됨
- 원인: 피카츄의 노란색이 불타입의 주황/노란 계열과 유사하기 때문임
- AI는 타입의 실제 의미를 이해한 것이 아니라, 픽셀의 색상 분포만으로 판단함

결론
- 이 모델은 포켓몬의 타입 개념을 학습한 것이 아니라, 학습 데이터의 색상 패턴에 의존해 분류한다. 따라서 색상이 다른 타입과 유사한 포켓몬은 오분류될 수 있다.

###Activity 3: 과일 분류 AI 만들기
<img width="1337" height="813" alt="image" src="https://github.com/user-attachments/assets/9010f543-c2fc-4308-9e90-b4737ee65079" />
<img width="1451" height="797" alt="image" src="https://github.com/user-attachments/assets/9d91a248-5dfc-470f-8a40-7d8b0bf76b46" />


