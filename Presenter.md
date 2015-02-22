The `Presenter` is the class that handles logic en passes data to the `View` via the `Container` interface. When used as a screen, the `ScreenPresenter` class must be used.

### Lifecycle

A `Presenter` instance is a singleton instance in its screen scope, meaning it will survive events such as orientation changes. it can thus be used for both the portrait and landscape views. The lifecycle of the `Presenter` consists of only two methods:

 - `onControlGained(Container)` - When the `View` is attached to the window
 - `onControlLost()` - When the `View` has gone away.

### The Container

The `Presenter` communicates with the `View` using the `Container` interface. It is therefore possible to create two separate `View` classes for portrait and landscape, managed by one and the same `Presenter` instance.
The `Container` instance passed into `onControlGained(Container)` is guaranteed to be non-`null`. The `getContainer()` method however isn't. This method will return `null` before `onControlGained(Container)` is called, and after `onControlLost()` is called.

### Counter example

A simple `Presenter` class which keeps track of a counter is given below:

```java
class CounterPresenter extends ScreenPresenter<CounterPresenter, CounterContainer> {

  private int mCounter;

  MyPresenter() {
    mCounter = 0;
  }

  @Override
  public void onControlGained(MyContainer container) {
    container.setCounterText(String.valueOf(mCounter));
  }

  public void onIncrementButtonClicked() {
    if (getContainer() == null) {
      /* Fail-safe return. */
      return;
    }

    mCounter++;
    getContainer().setCounterText(String.valueOf(mCounter));
  }
}
```