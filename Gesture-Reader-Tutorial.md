### Load require files

```html
....
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="component-gesture-flick.js"></script>
....
```

* Require files must be loaded first.

### Create Gesture Reader for each gesture (such as flick, long tab, double click)

* create instance with following options.

   * flickTime : 플릭이 일어났는지 아닌지를 판별하는 최소 시간
   * flickRange : 플릭이 일어났는지 판별하는 최소 너비
   * clickTime : 더블클릭을 판별하기 위한 텀
   * minDist : 플릭 판별 로직을 동작하기위한 최소의 움직인 거리

* 제스쳐 플릭 컴포넌트는 다음과 같이 사용 될 수 있다.<br>
다음은 플리킹 내부에서 사용되는 제스쳐 플릭 컴포넌트 생성 코드이다.

````javascript
......
this.movedetect = new ne.component.Gesture.Flick({
    flickRange: 50,
    flickTime: 100,
    clickTime : 200,
    minDist: 10
});
......
````

### 이벤트 타입을 체크한다.

* extractType을 사용하여 flick타입을 체크한다.

```javascript
var points = [
    {
        x: 50,
        y: 100
    },
    {
        x: 100,
        y: 150
    }
];
this.movedetect.extractType(points);
if(this.movedetect.type === 'flick') {
    console.log('this is flick');
}
```

### 방향을 체크한다.

```javascript
var points = [
    {
        x: 50,
        y: 100
    },
    {
        x: 100,
        y: 150
    }
];
gestureFlick.getDirection(points);
```

* N/S/W/E 의 4방위의 방향값을 돌려준다.
