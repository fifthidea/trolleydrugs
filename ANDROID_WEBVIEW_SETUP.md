# تنظیم اندروید WebView برای باز کردن لینک‌های خارجی

## مشکل
وقتی اپ با WebView خروجی می‌گیرید، کلیک روی لینک‌های کافه‌بازار یا وب‌سایت ارور `web page not available` می‌دهد.

## راه‌حل
در فایل `MainActivity.java` یا `MainActivity.kt`، باید `shouldOverrideUrlLoading` را تنظیم کنید:

### Java:
```java
webView.setWebViewClient(new WebViewClient() {
    @Override
    public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
        String url = request.getUrl().toString();
        // لینک‌های خارجی (http/https) را در مرورگر خارجی باز کن
        if (url.startsWith("http://") || url.startsWith("https://")) {
            Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse(url));
            startActivity(intent);
            return true;
        }
        return false;
    }
});
```

### Kotlin:
```kotlin
webView.webViewClient = object : WebViewClient() {
    override fun shouldOverrideUrlLoading(view: WebView?, request: WebResourceRequest?): Boolean {
        val url = request?.url?.toString() ?: return false
        if (url.startsWith("http://") || url.startsWith("https://")) {
            val intent = Intent(Intent.ACTION_VIEW, Uri.parse(url))
            startActivity(intent)
            return true
        }
        return false
    }
}
```

## همچنین در AndroidManifest.xml اضافه کنید:
```xml
<uses-permission android:name="android.permission.INTERNET" />
```

## نکته
اگر از کافه‌بازار Intent استفاده می‌کنید، URL آن با `market://` شروع می‌شود که باید جداگانه handle شود. URL فعلی `https://cafebazaar.ir/...` است که با کد بالا کار می‌کند.
