# 요구 사항

### 게임 규칙

- 한 명의 유저와 한 대의 컴퓨터가 참여한다.
- 시도 횟수는 무제한이다.
- Roll or Stop을 선택해야만 한다.
- Roll 시 1이 나오면 해당 턴에서 획득한 모든 점수는 박탈된다.
- Roll 시 1이 나오면 턴이 종료된다.
- 주사위의 수는 랜덤이다.
- Hold 시 해당 턴에서 획득한 점수는 보전된다.
- 먼저 100점을 획득한 플레이어(또는 컴퓨터)가 승리한다.

### 기능

- Score
  - 획득한 점수를 보여준다.
- Roll click
  - turn을 유지한다.
- Hold click
  - turn을 멈춘다.
- Turn Total
  - 2부터 6까지의 주사위 눈의 누적된 결과를 표시한다.
  - 주사위 눈이 1이면 Turn Total은 0이 된다.
- Probability of winning
  - 이길 확률 계산
- Speed Control
  - `Computer Turn:`  
     컴퓨터의 Roll과 Roll 사이의 간격을 짧게 할 수 있다. (skip기능과 유사)
  - `Roll Animation:`  
     주사위의 애니메이션 지속 시간을 조절할 수 있다.
- Computer Difficulty 여섯 개의 `조건`으로 나눈다.  
  `5) Optimal Play` 유저와 같은 조건으로 진행한다.  
  `4) Keep Pace and End Race`  
  `3) Score Base, Keep Pace and End Race`  
  `2) Four Scoring Turns` Roll을 네 번 할 수 있다.  
  `1) Hold at 25 or Goal` 누적이 25 미만일 때까지 Roll을 유지한다.  
  `0) Hold at 20 or Goal` 누적이 20 미만일 때까지 Roll을 유지한다.

### 페이지 레이아웃

- Score bar: Roll 클릭시 점수와 Hold 클릭시 점수가 다른 색상으로 구현된다.
- Roll & Hold button 구현
- 주사위:  
  시작화면에서는 보이지 않는다.  
  Roll 클릭시 랜덤한 수의 주사위 눈 노출
- 돼지 이미지: 유저 Roll 순서시 마우스 커서를 접근하면 Roll! 을 노출한다.
- Speed Control: `<input type="range">`로 구현
- Computer Difficulty: `<input type="radio">`로 구현
- Instructions: 게임 규칙
- 반응형 페이지  
  width 767px 이하일 때, Speed Control과 Computer Difficulty를 세로로 배치한다.

# Use Case
![image](https://user-images.githubusercontent.com/107878466/183852772-3a9f3c82-9d87-4238-a5d1-77b4ccb58500.png)

# Design Prototype
![image](https://user-images.githubusercontent.com/107878466/183858479-9f52834a-af3c-4f7d-81be-637e1f31f223.png)
- 반응형 페이지  
![image](https://user-images.githubusercontent.com/107878466/183858657-bcc5b98c-7730-4d95-b637-da2fcd8db461.png)


