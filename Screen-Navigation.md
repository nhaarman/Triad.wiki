For navigation between screens, Square's [Flow](https://github.com/square/flow) is used. The only difference is that Triad expects that `Flow.goTo(Object)` method is passed a `Screen` instance.

### Navigating from a Presenter
The `Presenter` class can be used to navigate to a next screen. To do this, the applications `Flow` instance needs to be passed into the constructor. For more information on how to do this, see the [[Main Component]] page.

```java
class MyPresenter extends ScreenPresenter<MyPresenter, MyContainer> {

  private final Flow mFlow;

  MyPresenter(Flow flow) {
    mFlow = flow;
  }

  public void onButtonPressed() {
    mFlow.goTo(new MySecondScreen());
  }
}
```

Back navigation by pressing the back button on the device is handled automatically. If you wish to override this behavior, use the `onBackPressed()` method.