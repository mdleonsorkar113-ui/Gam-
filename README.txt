1) github.com এ নতুন repo বানাও, এই ফোল্ডারের সব ফাইল upload করো (.github ফোল্ডার সহ)
2) Actions ট্যাবে "Build APK" চলবে (~5 মিনিট)
3) শেষে Artifacts থেকে star-defender ডাউনলোড করো -> app-debug.apk (ফোনে install) + app-release.aab
Play Store এর জন্য: AAB কে নিজের keystore দিয়ে sign করতে হবে, আর appId বদলাও (capacitor.config.json)।
