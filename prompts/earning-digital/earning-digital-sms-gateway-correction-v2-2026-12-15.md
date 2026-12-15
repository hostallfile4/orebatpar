# Earning Digital SMS — সংশোধনী প্রম্পট v2 (2026-12-15)

আগের দুই ফাইল (মূল প্রম্পট + gateway fix) আলাদা আলাদা দিও না।
এইটাই একমাত্র সংশোধনী। নতুন করে কিছু বানাবে না — যা বানানো
হইছে, আগে পড়ে মিলাবে, তারপর শুধু নিচের ফাঁকগুলা ঠিক করবে।

## যা ইতিমধ্যে বানানো আছে (session ফাইল থেকে পড়া, live যাচাই হয় নাই)

- `app/Services/Sms/SmsGatewayService.php` — provider তিনটা:
  `log`, `bulksmsbd`, `generic`। BulkSMSBD endpoint
  `https://bulksmsbd.net/api/smsapi`, params: api_key, type=text,
  number, senderid, message। Response code 202 হইলেই ok।
- Settings DB-তে: `sms_gateway_status`, `sms_gateway_provider`
  (default `log`), `sms_gateway_api_key`, `sms_gateway_sender_id`,
  `sms_gateway_url`, expiry 300s, max attempts 5, rate limit।
- Admin page-এ API key-র input `type="text"`, value-তে আসল key
  plain দেখায়।

## ফাঁদ ১ — default `log` provider-এ মিথ্যা success

`log` provider OTP পাঠায় না, `storage/logs/phone-verification.log`-এ
plain OTP লিখে `ok => true` ফেরত দেয়। Toggle on কইরা provider
`log` থাকলে user কিছুই পাবে না, কিন্তু system বলবে পাঠানো হইছে।
এইটা চলবে না:

- `log` provider শুধু `APP_ENV=local`-এ চলবে। Local না হইলে
  `ok => false`, error স্পষ্ট: provider configure করা হয় নাই।
- Log-এ plain OTP/message লেখা বন্ধ। Local-এও শুধু phone-এর
  শেষ ৪ digit আর সময়, OTP না।
- Admin settings save-এর সময় status on + provider log হইলে
  save আটকাবে, কারণ দেখাবে।

## ফাঁদ ২ — key কোথায় থাকবে, একটাই উৎস

আগের fix ফাইলে `.env` বলা হইছিল, কিন্তু বানানো হইছে settings DB
দিয়া। দুই উৎস একসাথে চলবে না। সিদ্ধান্ত: **settings DB-ই একমাত্র
উৎস** (client admin নিজে key বসাতে পারবে, server-এ হাত লাগবে না)।
`.env`-এ SMS key রাখা/পড়া যাবে না।

- Admin page-এ key কখনো plain দেখাবে না: input `type="password"`,
  value খালি, placeholder-এ শুধু "সেট করা আছে / সেট করা নাই"।
- Key field খালি রাইখা save করলে আগের key অপরিবর্তিত থাকবে —
  খালি বা `0` দিয়া মুইছা ফেলা যাবে না। নতুন key দিলেই বদলাবে।
- Page source / screenshot-এ key দেখা গেলে fail।

## ফাঁদ ৩ — 202 মানে submitted, delivered না

- 202 = gateway গ্রহণ করছে। User-রে "পৌঁছেছে" বলা যাবে না,
  status pending থাকবে যতক্ষণ OTP verify না হয়।
- ভুল key / balance শেষ / ভুল number — gateway-র response code
  log-এ থাকবে (key আর OTP বাদে), status pending, success দাবি না।

## প্রমাণ (প্রতিটার screenshot/output, দাবি না)

1. Status on + provider log (local ছাড়া) save আটকায় — দেখাও।
2. ভুল key দিয়া OTP পাঠাইলে pending থাকে, success বলে না — দেখাও।
3. আসল key + sender ID দিয়া নিজের নম্বরে OTP পৌঁছায় — screenshot।
4. Admin page খুললে key plain দেখা যায় না, খালি রাইখা save করলে
   key মুছে না — দুইটাই দেখাও।
5. Log ফাইলে plain OTP নাই — grep output (OTP-র মান না, "নাই" প্রমাণ)।
6. আগের প্রমাণগুলা আগের মতোই: inactive-এ login আগের মতো,
   একই number একই role-এ দ্বিতীয়বার হয় না, ভিন্ন role-এ হয়,
   ১৫ দিন cache-এ আবার OTP চায় না।

Live server-এ হাত না। Existing login logic-এ হাত না।
