### Setup

Canvas로 그림을 그리듯이 처리할 수는 있지만 생각보다 직접 처리하는 것이 편하진 않다. 그래서, 직접 필요한 함수들을 정의한다. 이때, 자바스크립트가 HTML이 모두 로딩된 후 실행되어야 하기 때문에 `window.onload`를 사용한다.
```js
const setup = () => {
  console.log("Loading complete!");
};

window.onload = setup;
```
<img width="271" alt="image" src="https://user-images.githubusercontent.com/45203447/229473249-88841e81-871b-4152-81ff-4c48b344d94d.png">


로딩이 완료되고 난 후 DOM에 로드된 HTML element를 읽어올 수 있다.

### requestAnimationFrame
Javascript에서는 화면의 주사율에 맞춰 자동으로 특정 함수를 실행하는 기능이 존재한다(화면을 보고있지 않다면 실행이 멈춘다). 각 프레임마다 화면을 지우고 다시 그리는 작업을 진행하면 된다.

### Draw & Remove
캔버스에 그림을 그리는 코드는 다음과 같다.
```js
const setup = () => {
  canvas = document.querySelector("#canvas");
  ctx = canvas.getContext("2d");

  ctx.fillStyle = "rgb(200, 0, 0)";
  ctx.fillRect(10, 10, 70, 80);

  ctx.fillStyle = "rgba(0, 0, 200, 0.5)";
  ctx.fillRect(50, 50, 100, 100);

  console.log("Loading complete!");

  requestAnimationFrame(loop);
};
```
<img width="349" alt="image" src="https://user-images.githubusercontent.com/45203447/229475709-9f1cf2ee-2af6-48ae-a7e2-7ce306b93057.png">
<img width="160" alt="image" src="https://user-images.githubusercontent.com/45203447/229475741-022475c7-f4de-4e24-83f9-a02a1733e594.png">

이런 방식은 불편하기 때문에 편하게 사각형을 그릴 수 있는 방법을 구현한다.
```js
const draw = (x, y, w, h = w, color = BLACK) => {
  ctx.fillStyle = color;
  ctx.fillRect(x, y, x + w, y + h);
};
```
<img width="384" alt="image" src="https://user-images.githubusercontent.com/45203447/229476782-77b8046a-005f-4ed8-a415-300f48f76c6e.png">

마찬가지로 동일하게 작동한다. 또, 화면을 지우기 위한 `clear`함수도 만든다.
```js
const clear = () => {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
};
```
<img width="393" alt="image" src="https://user-images.githubusercontent.com/45203447/229477310-a8e0fc2f-2d36-46b0-9fec-f0dc6685d67d.png">
