# JetView

**JetView** is a lightweight Compose Multiplatform (Android & iOS) WebView library backed by native `WebView` and `WKWebView`.

---

## ✨ Features

- 📱 **Android & iOS Support**: Built on native platform web controls.
- 🌐 **Flexible Content Loading**: Load URLs (with headers), HTML strings, or encoded Data.
- ⚡ **Reactive State (`WebViewState`)**: Progress (`LoadingState`), page title, current URL, navigation state, and errors.
- 🎮 **Navigation Controls (`WebViewNavigator`)**: Programmatic `loadUrl`, `goBack`, `goForward`, `reload`, and `stopLoading`.
- 🌉 **JS Bridge (`WebViewBridge`)**: Post messages from JS (`window.JetViewBridge.postMessage`) and receive via Kotlin `SharedFlow`.
- 🛠 **JS Evaluation**: Execute JavaScript dynamically from Kotlin.
- ⚙️ **Configurable Settings**: Custom User-Agent, JavaScript, DOM storage, zoom, media playback options.
- 🍪 **Cookie Manager**: Native cross-platform cookie handling (`setCookie`, `getCookie`, `removeAllCookies`).

---

## 🚀 Installation

Add to your `commonMain` dependencies in `build.gradle.kts`:

```kotlin
commonMain.dependencies {
    implementation(project(":jetview"))
}
```

---

## 📖 Usage Examples

### 1. Basic Web Browser
```kotlin
val state = rememberWebViewState("https://google.com")
val navigator = rememberWebViewNavigator()

Column(modifier = Modifier.fillMaxSize()) {
    Button(onClick = { navigator.goBack() }, enabled = state.canGoBack) {
        Text("Back")
    }

    WebView(
        state = state,
        navigator = navigator,
        modifier = Modifier.fillMaxSize()
    )
}
```

### 2. Loading HTML & Data Content
```kotlin
val htmlState = rememberWebViewState(WebContent.Html("<h1>Hello JetView!</h1>"))

val dataState = rememberWebViewState(
    WebContent.Data(data = "<p>Data content</p>", mimeType = "text/html", encoding = "utf-8")
)
```

### 3. JavaScript Bridge (JS → Kotlin)
```kotlin
val state = rememberWebViewState(WebContent.Html(htmlWithJsBridge))

LaunchedEffect(state.bridge) {
    state.bridge.messages.collect { message ->
        println("Message from JS: $message")
    }
}
```

### 4. Evaluating JavaScript (Kotlin → JS)
```kotlin
navigator.evaluateJavaScript("document.title") { result ->
    println("Page Title: $result")
}
```

### 5. Settings, Progress & Errors
```kotlin
state.settings = state.settings.copy(
    javaScriptEnabled = true,
    domStorageEnabled = true,
    userAgentString = "CustomApp/1.0"
)

// Observe Progress & Errors
val progress = (state.loadingState as? LoadingState.Loading)?.progress
val pageTitle = state.pageTitle
val errors = state.errors
```

### 6. Cookie Management
```kotlin
val cookieManager = WebViewCookieManager()
cookieManager.setCookie("https://example.com", "token=123; Path=/")
val cookies = cookieManager.getCookie("https://example.com")
cookieManager.removeAllCookies()
```

---

## 🛠 Running Sample Apps

- **Android**: `./gradlew :androidApp:assembleDebug`
- **iOS**: Open `./iosApp` in Xcode and run.
- **Tests**: `./gradlew :shared:testAndroidHostTest` or `./gradlew :shared:iosSimulatorArm64Test`

---
