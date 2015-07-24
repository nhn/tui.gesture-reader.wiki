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
* gesture reader for flick case

   * flickTime : Set available time.
   * flickRange : Minimum distance to figure flick or back to the start point
   * minDist : Minimum distance to start to figure flick

* gesture reader for long tab case

   * longTabTerm : Term for figure tab is long tab or just tab
   * minDist : Minimum distance to quit figure log tab

* gesture reader for double click case

   * clickTime : Available term between each click.
   * maxDist : Available moment to figure double click

* You can use Gesture flick component like next example.<br>
Next code is creating gesture reader for flick.

````javascript
......
this.movedetect = new ne.component.Gesture.Flick({
    flickRange: 50,
    flickTime: 100,
    minDist: 10
});
......
````

### Check Event type tutorial.

* You can use extractType to figure flick.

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

### Check direction.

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

* The method return N/S/W/E 4 directions.