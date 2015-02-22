A `Presenter` may have dependencies that need to be passed into its constructor. The `main component` is a class which provides these dependencies. This class is completely defined yourself, and is the same for all your screens.

For example, a common dependency is the `Flow` instance:

```java
public class MainComponent {

  private Flow mFlow;

  public MainComponent(Flow flow) {
    mFlow = flow;
  }

  public Flow flow() {
    return mFlow;
  }
}
```

Your main `Activity` is responsible for creating this component, like so:

```java
public class MainActivity extends TriadActivity<MainComponent> {

  @Override
  protected MainComponent createMainComponent {
    return new MainComponent(getFlow());
  }

  /* ... */
}
```

The `createPresenter(...)` method of `Screen` then receives this instance:

```java
public class MyScreen extends Screen<MyPresenter, MyContainer, MainComponent> {

  @Override
  protected MyPresenter createPresenter(MainComponent mainComponent) {
    return new MyPresenter(mainComponent.flow());
  }
}
```

You can add any application wide dependency to your main component, or even use Dagger to inject your dependencies. For more information on using Dagger, see the [[Dagger|Using Dagger 2.0]] page.