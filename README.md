# Visa Verse CV (Android)

ছবি + পাসপোর্ট + সার্টিফিকেট → তথ্য যাচাই → ২ পেইজ CV → মার্জড PDF
(Passport > Picture > CV > Certificate)

## ১. Firebase সেটআপ (একবার)
1. console.firebase.google.com এ নতুন project খুলুন।
2. Android app যোগ করুন। Package name: com.visaverse.cv
   - SHA-1: 5D:E6:F2:F2:B0:23:BB:F0:AF:D1:7B:05:11:1C:79:19:C2:12:FE:03
   - SHA-256: 4F:46:73:72:65:20:28:11:14:64:3E:94:34:E6:A8:65:D2:47:4A:B5:55:37:2A:A2:3E:DE:8F:0E:D8:C3:51:6A
3. Authentication > Sign-in method > Google চালু করুন।
4. AI Logic > Get started > Gemini Developer API।
5. এরপর google-services.json ডাউনলোড করে app/ ফোল্ডারে রাখুন
   (Google sign-in চালু করার পরে ডাউনলোড করা জরুরি)।

## ২. APK বানানো
- Android Studio: প্রজেক্ট খুলে Run।
- অথবা GitHub: **Private** repository তে সব ফাইল (.github সহ) আপলোড করুন।
  Actions > Build APK > শেষ হলে VisaVerseCV-apk ডাউনলোড করুন।

## ৩. প্রথমবার চালানো
লগইন করে ফাইল দিয়ে "তথ্য পড়ুন" চাপুন (প্রথমবার error আসবে)।
"App Check token কপি করুন" চেপে Firebase Console > App Check > Apps >
Manage debug tokens এ যোগ করুন। তারপর আবার চেষ্টা করুন।

## সতর্কতা
- Gemini এর খরচ/কোটা আপনার Firebase project থেকে যাবে, ব্যবহারকারীর Google account থেকে নয়।
- আসল প্রার্থীর পাসপোর্টের জন্য Blaze (paid) plan ব্যবহার করুন; ফ্রি tier এর ডেটা
  Google তাদের পণ্য উন্নত করতে ব্যবহার করতে পারে।
- যেকোনো Google account লগইন করতে পারে। APK শুধু নিজের স্টাফকে দিন।
- এটি টেস্ট/অভ্যন্তরীণ build। Play Store এ দিতে হলে Play Integrity ও release key লাগবে।
- debug.keystore ও google-services.json পাবলিক করবেন না।
