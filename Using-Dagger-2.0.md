Triad works perfectly with [Dagger 2.0](google.github.io/dagger). In fact, the use of the [[Main Component]] is designed with Dagger in mind: this will be your top-level component.

```java
@MainScope
@Component(modules = MainModule.class)
public interface MainComponent {

  Flow flow();
}
```

```java
@Module
class MainModule {

  private final Flow mFlow;

  MainModule(Flow flow) {
    mFlow = flow;
  }

  @MainScope
  @Provides
  Flow flow() {
    return mFlow;
  }
}

```

Creating a `ScreenPresenter` becomes easy as well. The example below creates an `EditNotePresenter` which takes a `Note` as a constructor parameter:

```java
class EditNotePresenter extends ScreenPresenter<EditNotePresenter, EditNoteContainer> {

  @Inject
  MyScreenPresenter(final Note note,
                    final Flow flow) {
    /* ... */
  }
}
```

```java
public class EditNoteScreen extends Screen<EditNotePresenter, EditNoteContainer, MainComponent> {

  private final Note mNote;

  public EditNoteScreen(final Note note) {
    mNote = note;
  }

  @Override
  protected EditNotePresenter createPresenter(final MainComponent mainComponent) {
    return Dagger_EditNoteScreen_EditNoteComponent.builder()
        .editNoteModule(new EditNoteModule())
        .mainComponent(mainComponent)
        .build()
        .editNotePresenter();
  }

  @EditNoteScope
  @Component(modules = EditNoteModule.class, dependencies = MainComponent.class)
  interface EditNoteComponent {

    EditNotePresenter editNotePresenter();
  }

  @Module
  class EditNoteModule {

    @Provides
    Note note() {
      return mNote;
    }
  }
}
```

For a complete example, see the [Triad sample app](https://github.com/nhaarman/Triad/tree/master/triad-sample).