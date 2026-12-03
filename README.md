# হিডেন ক্যামেরা চেকার — APK বানানোর নিয়ম

## সহজ উপায়: GitHub দিয়ে (কম্পিউটারে কিছু ইনস্টল লাগবে না)

1. github.com-এ লগইন করুন → উপরে **+** → **New repository** → নাম দিন `HiddenCamChecker` → **Create repository**।
2. **uploading an existing file** লিংকে ক্লিক করুন। zip খুলে ভেতরের **সব ফাইল ও ফোল্ডার** টেনে এনে ছেড়ে দিন (`.github` ফোল্ডারটাও যেন যায়) → **Commit changes**।
   - `.github` ফোল্ডার দেখা না গেলে: Add file → Create new file → নাম লিখুন `.github/workflows/build.yml` → এই প্রজেক্টের `build.yml`-এর লেখা পেস্ট করে Commit করুন।
3. উপরের **Actions** ট্যাবে যান। "Build APK" চলবে (৩–৫ মিনিট)। সবুজ টিক হলে সেটাতে ক্লিক করুন।
4. নিচে **Artifacts** থেকে **HiddenCamChecker-APK** ডাউনলোড করুন → zip খুললে `HiddenCamChecker.apk`।
5. ফোনে APK খুলে Install করুন (প্রথমবার "Install unknown apps" অনুমতি চাইবে, Allow দিন)।

## Android Studio দিয়ে

Android Studio → Open → এই ফোল্ডার → উপরে **Build → Build APK(s)**। APK থাকবে `app/build/outputs/apk/debug/` ফোল্ডারে।

## অ্যাপে যা আছে

| ধাপ | কাজ |
|---|---|
| ১. লেন্স খুঁজুন | পেছনের ক্যামেরা লাইভ চলে, টর্চ নিজে থেকে জ্বলে। লেন্সের প্রতিফলন পেলে লাল বৃত্ত, শব্দ আর ভাইব্রেশন হয়। লাল ফিল্টার, থামানোর বাটন আর সেনসিটিভিটি স্লাইডার আছে। |
| ২. IR টেস্ট | সেলফি ক্যামেরা দিয়ে অন্ধকারে নাইট ভিশনের বেগুনি বা সাদা আলো খোঁজে। |
| ৩. Wi-Fi চেক | হোটেলের Wi-Fi-র সব ডিভাইসে ক্যামেরার পোর্ট (RTSP, Hikvision, Dahua, XMEye) খুঁজে দেখায়। |
| ৪. আয়না টেস্ট | এক বাটনে টর্চ জ্বলে, সাথে নখ টেস্টের নিয়ম। |
| চেকলিস্ট | কোথায় কোথায় দেখতে হবে তার তালিকা, টিক দেওয়া যায়। |
| পেলে কী করবেন | প্রমাণ রাখা, রুম বদলানো, ৯৯৯-এ ফোন করা। |

অ্যাপ ইন্টারনেটে কিছু পাঠায় না। Wi-Fi চেক শুধু লোকাল নেটওয়ার্কের ভেতরেই কাজ করে।

## পরে কিছু বদলাতে চাইলে

- লেখা বা ডিজাইন: `app/src/main/assets/index.html`
- অ্যাপের নাম: `app/src/main/res/values/strings.xml`
- আইকন: `app/src/main/res/drawable/ic_fg.xml`
- ক্যামেরা পারমিশন, টর্চ আর Wi-Fi স্ক্যান: `app/src/main/java/com/mun/hiddencam/MainActivity.java`
