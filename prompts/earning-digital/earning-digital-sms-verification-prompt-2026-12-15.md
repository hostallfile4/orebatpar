# Earning Digital — SMS Verification System Prompt (2026-12-15)

Copy-paste prompt for the local agent. Existing project logic stays
exactly as it is. Nothing existing is changed.

---

প্রজেক্টের বিদ্যমান লজিক যেমন আছে ঠিক তেমন থাকবে, কোনো পরিবর্তন হবে না।
Existing লজিকে কোনো হাত না দিয়ে, নতুন টেবিলে ডেটা ঢুকিয়ে নতুন
লজিকটা apply করতে হবে।

## ১. Settings-এ একটি row

Settings টেবিলে একটি row যুক্ত করো: **SMS gateway active / inactive**।

- Inactive থাকলে: আগে যেমন ছিল সিস্টেম তেমনই থাকবে, কোনো
  verification logic চলবে না।
- Active হলে: user login করার পরে নিচের verification form-এর
  logic apply হবে।

## ২. Verification logic (active থাকলে)

- Login-এর পরে phone verification form আসবে (সংযুক্ত design অনুযায়ী)।
- **১৫ দিন cache**: একবার login/verify হলে ১৫ দিন যাচাই বহাল থাকবে,
  বারবার OTP চাইবে না। Cache/cookie-তে মেয়াদসহ রাখো, মেয়াদ শেষ হলে
  আবার যাচাই।
- **এক role-এ একবারই**: একজন user একটা phone number দিয়ে একবারই
  verification করতে পারবে প্রতি role-এ। Role ভিন্ন হলে (student,
  trainer, team leader, senior team leader ইত্যাদি) একই number আবার
  ব্যবহার করা যাবে — student হিসেবে verify করা number trainer
  হিসেবেও verify করা যাবে। অর্থাৎ uniqueness হবে (phone + role),
  শুধু phone না।

## ৩. আলাদা verification table

নতুন একটি verification table তৈরি করো। ডেটা থাকবে user ID-র সাথে:
user_id, role, phone, status (pending/approved/verified), OTP hash,
OTP expiry, attempts, verified_at, cache expiry (১৫ দিন), created/updated।
Existing কোনো table-এ হাত দেবে না।

## ৪. নতুন controller + SMS gateway

নতুন একটি controller তৈরি করে ভালো একটি SMS gateway যুক্ত করো।
OTP পাঠানো, যাচাই, resend, মেয়াদ — সব এই controller-এ। OTP plain
text-এ সংরক্ষণ না, hash করে রাখো। Rate limit রাখো: এক number-এ
বারবার OTP পাঠিয়ে balance শেষ করা যাবে না। SMS পাঠাতে ব্যর্থ হলে
সফল বলে দাবি করা যাবে না, status pending থাকবে।

## ৫. Admin page

বিদ্যমান admin layout-এর উপর ভিত্তি করে admin page তৈরি করো:

- Verification-এর সব ডেটা দেখা যাবে।
- Phone number দিয়ে search করে বের করা যাবে।
- যাদের message যাবে না, admin pending থেকে approve করে দিতে পারবে।
- Admin চাইলে কোনো number-এর verification ওখান থেকে add করে দিতে
  পারবে; add করলে তার verification পাস হিসেবে গৃহীত হবে।

## প্রমাণ

- Settings inactive অবস্থায় login আগের মতোই চলে — screenshot।
- Active করে login-এর পর verification form আসে — screenshot।
- একই number একই role-এ দ্বিতীয়বার verify হয় না, ভিন্ন role-এ হয় —
  দুটোই দেখাও।
- ১৫ দিন cache: verify-এর পর আবার login-এ OTP চায় না — দেখাও।
- Admin page: phone search, pending approve, manual add — screenshot।
- Migration চালিয়ে নতুন table-এর column যাচাই।
