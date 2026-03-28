<img width="1312" height="962" alt="image" src="https://github.com/user-attachments/assets/e9d012b3-1a15-447a-87de-9b8c0629e0a9" />
1. 데이터 수집 및 학습
핵심 원리: AI는 단순히 "이건 피카츄다"라고 기억하는 것이 아니라, 업로드된 이미지들 사이의 공통적인 시각적 특징을 추출합니다.

불꽃 타입: 붉은색, 주황색 계열의 색상 비중, 불꽃 모양의 곡선 패턴.

물 타입: 파란색, 하늘색 계열, 매끄러운 곡선이나 물방울 형태.

풀 타입: 초록색, 연두색, 나뭇잎이나 줄기 같은 직선과 뾰족한 패턴.

<img width="1344" height="1040" alt="image" src="https://github.com/user-attachments/assets/31e19fb6-c0fe-4ed5-9840-108dcac40d1d" />

<img width="1328" height="968" alt="image" src="https://github.com/user-attachments/assets/c73782c2-fb9f-4f06-87c2-a9b8a9a13b3b" />
문제 찾기
AI는 포켓몬 자체보다 배경의 색상이나 패턴에 더 큰 영향을 받을 수 있다
만약 '물 타입' 포켓몬 사진들이 모두 푸른 바다 배경에서 찍혔다면, AI는 "파란 배경 = 물 타입"이라고 학습해 버림
초록색인 '이상해씨'라도 배경이 파란 바다라면 AI는 이를 '물 타입'으로 오판할 확률이 높다.

데이터 추가로 해결
<img width="1312" height="962" alt="570849492-e9d012b3-1a15-447a-87de-9b8c0629e0a9" src="https://github.com/user-attachments/assets/235bcaf3-d23b-4135-914a-22b5cb224f90" />
풀타입인 두코를 넣었는데 물타입이 섞여있어서 풀타입을 더 추가

<img width="1259" height="921" alt="image" src="https://github.com/user-attachments/assets/d633e525-9052-4ca1-ad2e-dddad7fc39e9" />
개선 후 많이 나아짐

결과 공유
만든 ai: 포켓몬 타입 분류와 과일 분류
정확도: 포켓몬 타입 분류가 오류가 많이 생김 반면 과일 분류는 정확도가 높았음
ai가 틀린 경우: 색을 보고 판단하기 때문에 배경을 보고 틀리는 경우가 있다.

ai가 지도학습인 이유: AI가 티처블 머신을 통해 포켓몬을 분류하는 과정이 지도 학습인 이유는 아주 명확해요. 핵심은 바로 정답지가 있기 때문이다.
포켓몬AI가 과일AI보다 정확했다면 왜 그럴까?: 좀 더 다양하고 많은 사진을 학습시켰기 때문
실제 마트에서 과일 분류 AI를 만들려면?: 가장 어려운 건 비슷하게 생긴 품종 구분이다. 이를 해결하기 위해 AI에게 미세한 질감 차이를 집중적으로 학습시키는 기술이 들어가야됩니다.
