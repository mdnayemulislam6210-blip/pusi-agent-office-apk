# পুষি এজেন্ট অফিস (Pusi Agent Office) — Android APK (v1.0.1 Fixed)

Redmi 13 ও আধুনিক 64-bit (`arm64-v8a`) Android ফোনের জন্য বাগ-ফিক্সড Release APK (**21.5 MB**)।

## সরাসরি ডাউনলোড (লগইন ছাড়াই)
**[ডাউনলোড করুন: pusi-agent-office-arm64.apk](https://github.com/mdnayemulislam6210-blip/pusi-agent-office-apk/raw/main/pusi-agent-office-arm64.apk)**

- **ফাইল সাইজ:** 21.5 MB
- **আর্কিটেকচার:** `arm64-v8a` (Redmi 13 সাপোর্টেড)
- **SHA-256:** `f65850a179184332b52864f7b8445113ea93aaf94b5810125cf1f7d0833c2f2f`

## v1.0.1-এ যেসব বাগ ঠিক করা হয়েছে
1. **Google Sign-In ফিক্স:** `serverClientId` যুক্ত + Firebase-এ `SHA-1` ও `SHA-256` রেজিস্টার।
2. **ভয়েস কল ফিক্স:** Answer চাপলে কল আর কেটে যাবে না; pending TTS queue ও `tts_done` wait যুক্ত।
3. **ইন-অ্যাপ ব্রাউজার ফিক্স:** রিয়েল `AgentWebViewScreen` (URL bar, Back/Forward/Reload, Lite Mode, SafetyGuard)।
4. **কাজ ও ভিডিও পাইপলাইন:** "ভিডিও বানাও" দিলে আসল `VideoJob` ও অনুমোদন কার্ড তৈরি হয়।
5. **UI ফিক্স:** চ্যাটের সেন্ড বাটনের ওপর থেকে `Stop` বাটন সরিয়ে AppBar-এ নেওয়া হয়েছে এবং ড্রয়ার পেজে নিচের নেভিগেশন হাইলাইট ঠিক করা হয়েছে।

## ইনস্টল করার নিয়ম
1. আগের ভার্সন ইনস্টল থাকলে আগে আনইনস্টল করুন (অথবা সরাসরি আপডেট করুন)।
2. উপরের লিংকে ট্যাপ করে `pusi-agent-office-arm64.apk` ডাউনলোড করুন।
3. ইনস্টল করে প্রথমবার খুলে প্রয়োজনীয় পারমিশনগুলো দিন।
4. লাইভ AI চালু করতে **Key Vault**-এ Gemini AI Studio / Groq / OpenRouter-এর একটি ফ্রি API key যোগ করুন।
