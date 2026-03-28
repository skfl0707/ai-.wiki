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
풀타입인 두코를 넣었는데 물타입이 압도적으로 높음