# Hello Shihab

Jetpack Compose (Material 3) দিয়ে বানানো একটা ছোট্ট অ্যাপ। বাটন টিপলে বাংলা/ইংরেজি গ্রিটিং বদলায়।

Repo: https://github.com/shihabxpro/HelloShihab
GitHub Actions-এ সফল বিল্ড: run `48951940394` (APK artifact: `hello-shihab-debug`)।

## ফোনে (AndroidIDE) বিল্ড

1. AndroidIDE-তে **Open Project** দিয়ে `HelloShihab` ফোল্ডার খুলুন।
2. Gradle sync হতে দিন (প্রথমবার ডিপেন্ডেন্সি ডাউনলোড হবে)।
3. `app` মডিউল সিলেক্ট করে **Run**/'assembleDebug' চালান → APK পাবেন `app/build/outputs/apk/debug/`-এ।

> `gradle.properties`-এ RAM-বান্ধব ভ্যালু আছে (`-Xmx1536m`, worker 1, daemon off)। AndroidIDE daemon নিয়ে কমপ্লেইন করলে `org.gradle.daemon=false`→`true` করে দেখুন।

## ফোনের বাইরে (GitHub Actions) বিল্ড — RAM-এর ঝামেলা এড়িয়ে

1. GitHub-এ নতুন repo বানান (public/private যেকোনো)।
2. এই ফোল্ডারের সব ফাইল repo-তে push করুন (`.github/workflows/build.yml` সহ)। Termux/AndroidIDE-র git দিয়েই push করা যায়।
3. Repo-র **Actions** ট্যাব → **Build APK** রান শেষ হলে নিচ থেকে `hello-shihab-debug` artifact ডাউনলোড করুন → ZIP খুলে `app-debug.apk` ইনস্টল করুন।

মোবাইলে শুধু `git push` করলেই হয়ে যাবে — কম্পাইলের ভার পড়বে GitHub-এর সার্ভারে, ফোন গরম/RAM কমจะ না।

## versions

- Kotlin 1.9.25 · Compose Compiler 1.5.15 · Compose BOM 2024.06.00
- AGP 8.3.2 · Gradle 8.4 · compileSdk 34 · minSdk 24 · JDK 17
