A `Presenter` may have dependencies that need to be passed into its constructor. The _application component_ is a class which provides these dependencies. This class is completely defined yourself, and is the same for all your screens.

For example, a common dependency is some repository instance:

```java
public class ApplicationComponent {

  @NonNull
  private final MyRepository mMyRepository;

  public MainComponent(@NonNull final MyRepository myRepository) {
    mMyRepository = myRepository;
  }

  public MyRepository myRepository() {
    return mMyRepository;
  }
}
```

Your `Application` class is responsible for creating this component, like so:

```java
public class MyApplication extends TriadAppliation<ApplicationComponent> {

  @Nullable
  private ApplicationComponent mApplicationComponent;

  @NonNull
  @Override
  public ApplicationComponent getApplicationComponent() {
    if (mApplicationComponent == null) {
      mApplicationComponent = new ApplicationComponent(new MyRepository());
    }

    return mApplicationComponent;
  }
}
```

You can call `Screen.applicationComponent()` in the `createPresenter(...)` method to create a `Presenter` instance:

```java
public class MyScreen extends Screen<ApplicationComponent> {

  @NonNull
  @Override
  protected <P extends Presenter<?, ?>> Presenter<?, ?> createPresenter(@NonNull final Class<P> presenterClass) {
    return new MyPresenter(activityComponent().myRepository());
  }
}
```

You can add any application wide dependency to your application component, or even use Dagger to inject your dependencies.