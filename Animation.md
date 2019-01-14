Flutter Animation consists of two kinds of animations: Tween and Physical;

### Tween:

Tween is a event engine which maintain a value, it modify the value and emits a event periodically; (Note: Tween is not a UI animation, it just trigger a event so you can modify your UI accordingly; This confused me a lot at the beginning);

Just as its name implies, Tween emits event whose value is between two specified values; This can be proved by glancing over the constructor of Tween class;

Tween is a generic class, its constructor contains to parameters: begin & end; meanwhile Tween maintains a instance variable 'value', which represents the current value of the animation. 'value' will change from begin to end(or end to begin determined by the animation type forward or reverse);

### Status of Animation:

Animation has 4 kinds of status: completed, dismissed, forward, reverse;

**completed**: The animation is stopped at the end.

**dismissed**: The animation is stopped at the beginning;

**forward**: The animation is running from beginning to end;

**reverse**: The animation is running from end to beginning;

### How to make your UI respond to the animation?

The answer is instance variable 'value'. After an animation starting( forward or reverse), the animation will emit events one after one continuously; 

1. add listener to the animation by animation.addListener() method for state change;

2. make the animation.value as a factor affecting the layout of your widget;

source code: [Animation Demo](https://github.com/kevin-zhaotk/FlutterDemo/blob/master/lib/animation/AnimatedList.dart)


