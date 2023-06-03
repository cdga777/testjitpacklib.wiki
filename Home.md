Welcome to the ScutiAndroidNative wiki!

# Adding this library to your project

To get a ScutiAndroidNative library into your build, please follow the instructions from next link:
[https://jitpack.io/#cdga777/testjitpacklib](https://jitpack.io/#cdga777/testjitpacklib)

# Using library

1. In the layout file we need to add 2 `FrameLayout`

* first one will be used to add the scuti button

```xml
<FrameLayout
android:id="@+id/fragment_scutibtn"
android:layout_width="250dp"
android:layout_height="80dp"
android:layout_marginBottom="20dp"
app:layout_constraintBottom_toBottomOf="parent"
app:layout_constraintHorizontal_bias="0.03"
app:layout_constraintLeft_toLeftOf="parent"
app:layout_constraintRight_toRightOf="parent"></FrameLayout>
```

* Second one will be used to render the store

```xml
<FrameLayout
android:id="@+id/fragment_webview"
android:layout_width="match_parent"
android:layout_height="0dp"
android:visibility="gone"
android:translationZ="4dp"
app:layout_constraintEnd_toEndOf="parent"
app:layout_constraintStart_toStartOf="parent"
app:layout_constraintTop_toTopOf="parent"
app:layout_constraintBottom_toBottomOf="parent"></FrameLayout>
```

2. The activity must implement `ScutiInterface`, this interface must override the next methods
``` kotlin
//kotlin code
fun onWebViewLoadCompleted()
fun onButtonLoadCompleted()
fun onScutiButtonClicked()
fun onBackToTheGame()
fun onNewProducts(show: Boolean)
fun onNewRewards(show: Boolean)
fun onScutiExchange(earned: String)
fun onStoreIsReady()
```

Scuti Library was made with fragment so we need to do next to use it

Declare variables
``` Java
// Acces to store FrameLayout, to show/hide it
private FrameLayout webViewLayout;

//To load fragments
private FragmentManager manager;
private ScutiButton scutiButton;
private ScutiWebView scutiWebView;
private FragmentTransaction transaction;
```
Loading fragments
``` Java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_layout);

    webViewLayout = findViewById(R.id.fragment_webview);

    manager = getSupportFragmentManager();

    scutiButton = new ScutiButton();
    transaction = manager.beginTransaction();
    transaction.replace(R.id.fragment_scutibtn, scutiButton);
    transaction.commit();

    scutiWebView = new ScutiWebView();
    transaction = manager.beginTransaction();
    transaction.replace(R.id.fragment_webview, scutiWebView);
    transaction.commit();

    scutiWebView.init(TargetEnvironment.PRODUCTION, /*AppId*/"6db28ef4-69b0-421a-9344-31318f898790");
}
```
Implementing the interface
```java
//Once webView is laoded we need to load the store
@Override
public void onWebViewLoadCompleted() {
    scutiWebView.load();
}

@Override
public void onButtonLoadCompleted() {
    scutiButton.showNewItemImage(false);
    scutiButton.showNotificationIcon(false);
}

@Override
public void onScutiButtonClicked() {
    webViewLayout.setVisibility(View.VISIBLE);
}

@Override
public void onBackToTheGame() {
    this.runOnUiThread(new Runnable() {
        public void run() {
            webViewLayout.setVisibility(View.GONE);
        }
    });
}

@Override
public void onNewProducts(boolean show) {
    this.runOnUiThread(new Runnable() {
        public void run() {
            scutiButton.showNewItemImage(show);
        }
    });
}

@Override
public void onNewRewards(boolean show) {
    this.runOnUiThread(new Runnable() {
        public void run() {
            scutiButton.showNotificationIcon(show);
        }
    });
}

@Override
public void onStoreIsReady() {
    
}

@Override
public void onScutiExchange(@NonNull String s) {

}
```

