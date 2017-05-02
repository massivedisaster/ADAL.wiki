|[[Bus]]|
|:---|

### How to Use

Add the dependency in the form to your build.gradle:
```
groovy
dependencies {
  compile 'com.massivedisaster:adal-bus:{libVersion}'
}
```

In code, the subscriber:
```java
public static final String BANG_A = "BANG_A";

@Override
public void onViewCreated(View view, @Nullable Bundle savedInstanceState) {
    super.onViewCreated(view, savedInstanceState);
    mBangBus = new BangBus(getActivity());
    mBangBus.subscribe(this);
}

@BangBus.SubscribeBang(name = BANG_A)
public void showTripsSearch(String message) {
    mTxtResult.setText(message);
}

@Override
public void onDestroy() {
    mBangBus.unsubscribe();
    super.onDestroy();
}
```

In code, the publisher:

```java
@Override
public void onViewCreated(View view, @Nullable Bundle savedInstanceState) {
    super.onViewCreated(view, savedInstanceState);
    mBangBus = new BangBus(getActivity());
     mSendBang.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                mBangBus.bang(getContext(), FragmentA.BANG_A, "received bang from " + FragmentB.class.getSimpleName());
                getActivity().finish();
            }
        });

}

@Override
public void onDestroy() {
    mBangBus.unsubscribe();
    super.onDestroy();
}
```