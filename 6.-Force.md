지금까지는 여러 물체를 관리하고 움직이는 것에 집중했다면, 이제는 이번 프로젝트의 목표인 힘을 기반으로 물체의 움직임을 시뮬레이션 해보겠습니다.

### Force Registration
지금까지 만든 코드로는 힘->움직임을 만들어낼 수 없고 1프레임당 움직이는 양만 구할 수 있습니다. 그래서 힘을 속도(가속도)로 바꿔주는 코드를 작성해보겠습니다. 또, 이전에 없었던 물체의 질량도 같이 추가하겠습니다.

```js
class Force {
  power;
  theta; // θ (rad)
  target;

  constructor(target, power, theta = 0) {
    this.power = power;
    this.target = target;
    this.theta = theta;
  }
}

const forces = [];

const addForce = () => {
  const f = new Force(0, 1, -Math.PI / 4);
  forces.push(f);
};

let velX = 0;
let velY = 0;

const calcAccel = () => {
  while (forces.length > 0) {
    const f = forces.pop();
    const x = f.power * Math.cos(f.theta);
    const y = f.power * Math.sin(f.theta);
    console.log("move", f.target, "(", x, ",", y, ")");

    velX += x / R.get(f.target).weight;
    velY += y / R.get(f.target).weight;
  }
};
```
<img width="438" alt="image" src="https://user-images.githubusercontent.com/45203447/230772939-5e3d9596-36e6-4ef9-a49b-ea71ab73d883.png">


### Interaction
기존의 자동 재생되던 애니메이션을 제거하고 새롭게 버튼을 만들어 연결합니다.
```html
<button id="push">PUSH</button>
```
<img width="247" alt="image" src="https://user-images.githubusercontent.com/45203447/230771956-1473f7df-3aba-43d5-9ead-24180314c5dc.png">

```js
const addForce = () => {
  const f = new Force(0, 1, -Math.PI / 4);
  forces.push(f);
};

const setup = () => {
  canvas = document.querySelector("#canvas");
  ctx = canvas.getContext("2d");
  pushBtn = document.querySelector("#push");

  pushBtn.addEventListener("click", addForce);
/* 생략 */
```
<img width="360" alt="image" src="https://user-images.githubusercontent.com/45203447/230771977-0a390ed8-2059-48f6-af74-bab98491b880.png">


버튼을 클릭하면 물체에 힘을 줍니다. 따라서 물체가 가속된 후 등속도 운동을 이어나갑니다.

### Gravity
이제 여기에 중력까지 생각해야 합니다.

```math
t = \frac{1}{60}, g = 9.8
```
```math
v_x = v_{x0} + \frac{F \cos{\theta}}{m}t
```
```math
v_y = v_{y0} + (\frac{F \sin{\theta}}{m} + g)t
```

https://user-images.githubusercontent.com/45203447/230773572-70f411f5-6db0-4f6a-9049-ed0b6223bd8f.mov

버튼을 누르기 전부터 중력이 작용해 y축의 속도가 너무 커지므로 버튼을 처음 누르기 전까지 작용하는 중력을 제거하겠습니다. 또, 중력가속도를 9.8 m/s² 으로 두면 너무 빨리 떨어지므로 0.98 m/s² 으로 변경하였습니다.

https://user-images.githubusercontent.com/45203447/230773879-54f85f51-471e-4b89-9d2c-d92f47aec6d9.mov


https://github.com/5tarlight/Physics-II/commit/23565c8418521cc5655b8ba1d0e1ad8b3e44af92
