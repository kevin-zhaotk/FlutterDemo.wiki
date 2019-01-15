In this article we will talk about the animation in listview;

Consider a circumstance, we have a listview and want insert into a new item or remove a existed item from it;
It's so easy to achieve that goal if no necessary with a animation, just remove a item from the data list and rebuild the widget by invoking setState method; But how to add an animation to that process?

The answer is exactly the Title of this article: AnimatedList;

doc of AnimatedList: [AnimatedList](https://docs.flutter.io/flutter/widgets/AnimatedList-class.html)

A most important variable in AnimatedList is 'key' (instance of GlobalKey<AnimatedListState>); Obviously, key is a  generic of AnimatedListState, as what it looks like, key is a container of the AnimatedList State. 

    final GlobalKey<AnimatedListState> _listKey = GlobalKey(); 
variable _listKey can manipulate the list items by insertItem or removeItem:

    _listKey.currentState.insertItem(index, duration: Duration(milliseconds: 500));
    _listKey.currentState.removeItem(index, _removeItemBuilder, duration: Duration(milliseconds: 500));
    // each of insert or remove item will trigger a series of animation events, which drives the item animation;
Detailed coding please visit:
   
    https://github.com/kevin-zhaotk/FlutterDemo/blob/master/lib/animation/CustomAnimatedList.dart