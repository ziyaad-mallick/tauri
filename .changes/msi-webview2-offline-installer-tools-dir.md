---
"tauri-bundler": "patch:enhance"
---

Store the WebView2 offline installer in the tools directory when bundling an MSI, as the NSIS bundler already does, instead of downloading it again on every build.
