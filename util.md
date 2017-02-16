|[[Home]]|
|:---|


## [[ApplicationStateManager]]

example of usage:

```java
public class App extends Application implements ApplicationStateManager.BackAndForegroundListener {

    public ApplicationStateManager applicationStateManager;
    @Override
    public void onCreate() {
        super.onCreate();
        applicationStateManager = new ApplicationStateManager(this);
        registerActivityLifecycleCallbacks(applicationStateManager);
    }

    @Override
    public void wentBackground() {
    }

    @Override
    public void wentForeground() {
    }
}
```

get application state in `Activity` or `Fragment`:
#### Note the application state is only available after since `onResume`
```java
boolean isForeground = ((App) getApplication()).applicationStateManager.isForeground():
```