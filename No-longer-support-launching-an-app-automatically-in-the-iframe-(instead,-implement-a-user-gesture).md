According to the [Android Intents with Chrome](https://developer.chrome.com/multidevice/android/intents), it is no longer possible to launch an app automatically by the iframe. Instead, it needs to **implement a user gesture**.

> The functionality has changed slightly in Chrome for Android, versions 25 and later. It is no longer possible to launch an Android app by setting an iframe's src attribute. For example, navigating an iframe to a URI with a custom scheme such as paulsawesomeapp:// will not work even if the user has the appropriate app installed. Instead, you should implement a user gesture to launch the app via a custom scheme, or use the “intent:” syntax described in this article.

> And Chrome doesn’t launch an external app for a given Intent URI in the following cases: 
    1) When the Intent URI is redirected from a typed in URL. 
    2) When the Intent URI is initiated without user gesture.

So, when you use `tui.app-loader` in the iframe, we recommend putting a button in case tui.app-loader does not work properly. See [here](http://nhn.github.io/tui.app-loader/latest/tutorial-example01-basic) for an example of using a button.