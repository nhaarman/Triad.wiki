Every screen or dialog in an application that uses Triad has a class extending the `Screen` class. This class defines which layout to use, and creates the `Presenter` for the screen:

```java
public class MyScreen extends Screen<MyPresenter, MyContainer, MainComponent> {

  @Override
  protected int getLayoutResId() {
    return R.layout.view_my;
  }

  @Override
  protected MyPresenter createPresenter(MainComponent mainComponent) {
    return new MyPresenter();
  }

  @Override
  protected boolean isDialog() {
    return false;
  }
}
```

### The Layout
The layout file should have the used `View` class as its root. For more information, see the [[View]] page.

### Creating the Presenter
The `Presenter` instance created in `createPresenter(...)` is a singleton instance in the screen scope, making it survive orientation changes. For more information, see the [[Presenter]] page.

### Presenter dependencies
Naturally, a `Presenter` class may have dependencies that need to be passed into its constructor. The user-defined component class provides a way to deliver these dependencies. For more information, see the [[Main Component]] page.

### Dialogs
A screen can be presented as a dialog by making `isDialog()` return `true`.
