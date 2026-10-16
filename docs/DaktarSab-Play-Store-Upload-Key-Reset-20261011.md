# DaktarSab (com.doctorsaab.app) — আপলোড চাবি বদলানোর গাইড

**তারিখ:** ১১ অক্টোবর ২০২৬ · **কারণ:** রেপো public থাকার সময় সাইনিং চাবি (`upload-keystore.jks`) যে কেউ নামাতে পারত (HTTP 200 দিয়ে প্রমাণিত)। চাবি এখন রেপো ও তার ইতিহাস থেকে মুছে ফেলা হয়েছে, কিন্তু **ফাঁস হওয়া চাবি আর নিরাপদ নয়** — অ্যাপ Play Store-এ প্রকাশিত, তাই আপলোড চাবি বদলানো দরকার।

## যা ইতিমধ্যে করা হয়েছে
- রেপোর সব ইতিহাস থেকে পুরোনো চাবি + `.env` মুছে ফেলা (force-push, পাবলিক ইন্টারনেট থেকে 404 ✓)
- `.gitignore`-এ যোগ: `*.jks`, `*.keystore`, `.env`, `.env.*`, `local.properties`
- **নতুন আপলোড চাবি তৈরি** (রেপোর বাইরে, `~/digiverse/daktarsab-secrets/` — chmod 600):
  - `upload-keystore-new.jks` (PKCS12, AES থাকা, ৩০ বছর মেয়াদ)
  - `keystore.properties` (পাসওয়ার্ডসহ — কেবল সার্ভারে)
  - `upload-certificate.pem` ← **এই ফাইলটাই Play Console-এ আপলোড হবে**

নতুন চাবির আঙুলের ছাপ (Play Console-এ মিলিয়ে দেখবেন):
- SHA1: `4C:4A:C5:CA:2D:E1:0A:CA:EE:2A:C5:C5:55:CA:8F:5E:87:BE:42:AC`
- SHA256: `99:6A:49:85:81:49:CE:FF:F5:04:B2:0B:21:EF:F5:12:00:1E:C2:B7:D2:E5:46:F6:13:7A:E2:12:3C:BF:E6:29`

## Google Play Console-এ করার ধাপ
1. https://play.google.com/console → অ্যাপ **DaktarSab / Doctor Saab** খুলুন
2. বাঁ দিকে **Test and release → Setup → App signing** (কিছু অ্যাকাউন্টে: **App integrity**)
3. **Play app signing** অংশে দেখুন — **"Change upload key" / "Request upload key reset"** অপশন থাকলে সেটাই সঠিক পথ
4. নতুন চাবির **PEM সার্টিফিকেট** (`upload-certificate.pem`) আপলোড করুন
5. কারণ লিখুন: *"Original upload keystore was exposed in a public repository; rotated as a precaution."*
6. Google-এর যাচাই শেষে (সাধারণত কয়েক ঘণ্টা–২ দিন) নতুন চাবি সক্রিয় হবে — তারপরই নতুন সংস্করণ আপলোড করা যাবে

⚠️ **যদি "Request upload key reset" অপশন না দেখেন:** অ্যাপটি যদি Play App Signing-এ না থাকে (পুরোনো অ্যাপ), তখন আপলোড চাবি বদলানো যায় না — সেক্ষেত্রে Google Play সাপোর্টে লিখতে হবে। অ্যাপটি ২০২১-এর পরে প্রকাশিত হলে সাধারণত Play App Signing চালু থাকে ✓

## ভবিষ্যতে বিল্ড করার নিয়ম (যাতে আর কখনো ফাঁস না হয়)
1. চাবির ফাইল ও পাসওয়ার্ড **শুধু** সার্ভারে: `~/digiverse/daktarsab-secrets/` (রেপোর বাইরে)
2. বিল্ড মেশিনে `android/local.properties` ফাইলে এই লাইনগুলো দিন (git-এ কখনো যায় না):
   ```
   MYAPP_UPLOAD_STORE_FILE=/home/ubuntu/digiverse/daktarsab-secrets/upload-keystore-new.jks
   MYAPP_UPLOAD_STORE_TYPE=PKCS12
   MYAPP_UPLOAD_KEY_ALIAS=upload
   MYAPP_UPLOAD_STORE_PASSWORD=<keystore.properties থেকে>
   MYAPP_UPLOAD_KEY_PASSWORD=<keystore.properties থেকে>
   ```
3. AAB বানান: `cd android && ./gradlew bundleRelease`
4. Play Console-এ সেই AAB আপলোড করুন

## পাসওয়ার্ড কী হবে
`~/digiverse/daktarsab-secrets/keystore.properties` ফাইলে আছে (chmod 600)। **এটা অবশ্যই আপনার পাসওয়ার্ড-ম্যানেজারে তুলে রাখবেন** — চাবি হারালে অ্যাপের নতুন সংস্করণ প্রকাশ করা কঠিন হয়ে পড়বে (Play App Signing থাকলে অ্যাপ সাইনিং চাবি Google-এর কাছে নিরাপদ থাকে, কিন্তু আপলোড চাবি আপনার কাছে রাখতে হবে)।
