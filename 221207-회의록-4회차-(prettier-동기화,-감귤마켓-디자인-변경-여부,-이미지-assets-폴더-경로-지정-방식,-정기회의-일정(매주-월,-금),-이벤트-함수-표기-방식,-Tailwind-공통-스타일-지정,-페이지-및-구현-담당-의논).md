# 2022년 12월 07일 4차 회의 (다음 회의 시간: 12월 09일 금요일 09시)

## 회의 의제
- prettier 맞추기

## 회의 내용

1. prettier를 맞춥니다.

- prettier.tabWidth: 4
- prettier Print Width 80
- prettier Quote를 쌍따옴표로 지정

2. 감귤마켓 디자인 변경 여부

- 수현님이 지인에게 확인해보고 최종 결정

3. 이미지 assets 폴더 경로 및 빌드 방식에 따른 적용 방식

- src: 배포시 빌드에 포함이 안됨 => import를 이용해야함 => 상대경로를 이용 (depth가 깊어지면 찾기가 힘듦)
- public: 배포시 빌드에 같이 포함됨 => 절대경로로 이용할 수 있음

- `process.env.PUBLIC_URL`을 이용하여 경로 설정 진행
- `process.env.PUBLIC_URL + '/assets/ ... '`
- 참고 자료:

![image](https://user-images.githubusercontent.com/90930391/206122822-8d7da7eb-442f-4f04-ac0b-2f95537fd7e8.png)

- 참고 예시 (1): 
```
const logoImg = ${process.env.PUBLIC_URL} + "assets/img/logo.png"
<img src={logoImg}  alt=""/>
```

4. 정기 회의 일정 정하기

4-1. 매주 월요일, 금요일 오후 1시

- 매주 월요일에는 시작할 것 회의
- 매주 금요일에는 진행사항 확인 회의

4-2. 회의 외 일정

- 정기 회고 일정
재영님: 월요일 16시 ~ 18시
수현님: 월요일 17시 ~ 18시
지형님: 월요일 17시 ~ 18시

- 집필 일정
수현님, 지형님: 토요일 10시 ~ 12시

- 개인 활동
수현님: 일요일 오전 (운동)

5. 이벤트 함수 표기법 정하기

현재 컴포넌트 안에서 동작하는 함수는 handle
자식에게 넘겨주는 함수는 on

![image](https://user-images.githubusercontent.com/90930391/206126616-20a697e7-a66e-4749-b452-a3dd1e547503.png)

- 참고 예시
```js
// src/App.js

return (

   ... 중략

   <Home onButtonClick={handleButtonClick} />

   ... 중략

);
```

6. Tailwind 공통스타일 초기 설정하기

- reset.css 만드는 느낌으로 웹 서비스 전체를 관통하는 공통 속성들에 대해 module.css 느낌으로 만들자
- 12/09(금)에 다 같이 작업 진행

7. 페이지 및 구현 담당 의논

- 12/09(금)에 다 같이 작업 진행

## 차기 안건

- 커밋 메시지 자동완성 찾아보기 -> 12/09(금)