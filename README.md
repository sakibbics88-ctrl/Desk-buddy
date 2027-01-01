# Desk Buddy — Android Always-On Overlay APK (GitHub Actions)

Android Studio ছাড়াই সরাসরি **GitHub Actions** দিয়ে ইনস্টলযোগ্য `.apk` ফাইল তৈরি করুন।

## কীভাবে APK বানাবেন (৩টি সহজ ধাপ)
1. GitHub-এ একটি নতুন Repository তৈরি করুন (Private বা Public)।
2. এই ZIP ফাইলটি আনজিপ করে ভেতরের **সব ফাইল ও ফোল্ডার** (`.github/` ফোল্ডারসহ!) GitHub রিপোজিটরিতে আপলোড করে Commit করুন।
3. GitHub-এর **Actions** ট্যাবে যান → `Build Desk Buddy Overlay APK` রান শেষ হলে নিচে **Artifacts** থেকে **`DeskBuddyOverlay-APK`** ডাউনলোড করুন → ফোনে আনজিপ করে `app-debug.apk` ইনস্টল করুন।

## ফোনে চালু করার নিয়ম
1. অ্যাপটি ওপেন হলে **Microphone**, **Camera**, ও **Notification** অনুমতি দিন।
2. নিচে **অ্যান্ড্রয়েড কোড** বাটনে ট্যাপ করে **Gemini Live ভয়েস সেটিংস**-এ আপনার API Key বসিয়ে **সেভ ও কানেক্ট** দিন।
3. ল্যান্ডস্কেপ স্ট্যান্ডে ফুলস্ক্রিনে চালাতে পারেন, অথবা ওপরের **ভাসমান ওভারলে** বাটনে ট্যাপ করে **Display over other apps** অনুমতি দিলে যেকোনো অ্যাপের ওপরে সবসময় ভাসিয়ে রাখতে পারবেন!
