# Rasel project — DB fix, migration ছাড়া (agent prompt, 2026-12-15)

নিচের অংশটা copy করে local agent-কে দাও।

---

মাইগ্রেশন করা যাবে না, মাইগ্রেশন করতে অনেক সময় লাগবে — এই সিদ্ধান্ত বদলাবি না।
Laravel version আপডেটও করবি না। শুধু local database connection ঠিক কর।

## যা আগেই প্রমাণিত, আবার খুঁজবি না

- Laravel `9.52.24`, এটাই শেষ 9.x। PHP `8.4.28`।
- `composer update --dry-run` = Nothing to modify। অর্থাৎ বর্তমান
  constraint-এর ভিতরে কম সময়ে নিরাপদে করার মতো version update নাই।
  Fix সব major upgrade-এ, সেটা এখন হবে না।
- `composer audit` = 41 advisories (framework 37, carbon 2, predis 2)।
  এগুলো এখন বন্ধ হচ্ছে না, এই সত্য লুকাবি না। Local-এ চালা, public-এ
  expose করিস না।
- App boot করে, `route:list` 1191 line। HTTP 500-এর কারণ log-এ প্রমাণিত:
  `SQLSTATE[HY000] [1045] Access denied for user 'root'@'localhost'`।
- কোনো package বদলানো হয় নাই, lock file অপরিবর্তিত।

## মূল যুক্তি, আগে বুঝ

Server থেকে download করা database import করলে tables আর data আসে,
MySQL user, password, grant আসে না। তাই import ঠিক থাকলেও `.env`-এর
user/password local MySQL-এ না মিললে 1045 আসবেই। Database "পাচ্ছে না"
মানে বেশিরভাগ ক্ষেত্রে এই credential/host/grant mismatch, import নষ্ট না।

## ধাপ ১ — শুধু পড়, কিছু বদলাবি না

1. `.env`-এ `DB_CONNECTION, DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME`
   আছে কিনা আর মানগুলো দেখ। `DB_PASSWORD` কখনো print করবি না, শুধু
   আছে/নাই আর length।
2. `bootstrap/cache/config.php` আছে কিনা দেখ। থাকলে `.env` বদলালেও
   পুরান config চলতে পারে — এইটা মাথায় রাখ।
3. Local MySQL চলছে কিনা দেখ। তারপর admin হিসেবে শুধু এইটুকু যাচাই কর:
   import করা database-এর নাম হুবহু কী, ওই database-এ table কয়টা,
   `.env`-এর username local MySQL-এ আছে কিনা, থাকলে ওই database-এ
   grant আছে কিনা। Personal data print করবি না, শুধু count।
4. Error-এর ধরন আলাদা কর:
   - `1045 Access denied` = user/password/host/grant সমস্যা।
   - `1049 Unknown database` = database নাম মিলে নাই।
   - `2002 Connection refused / socket` = MySQL বন্ধ অথবা host ভুল
     (`localhost` socket ধরে, `127.0.0.1` TCP ধরে — দুইটা এক না)।

## ধাপ ২ — local-এই ঠিক কর, live server-এ হাত না

1. `.env`-এর backup নে আগে। Live server-এর credential বদলাবি না,
   root password reset করবি না।
2. Import করা database নামের সাথে `.env`-এর `DB_DATABASE` না মিললে
   local `.env` import করা নামে মিলা। Database rename করবি না।
3. ওই একটা database-এর জন্যই আলাদা local MySQL user বানা, শুধু ওই
   database-এ grant দে। তারপর local `.env`-এ সেই username/password বসা।
   Password chat/log/report-এ লিখবি না।
4. Config cache থাকলে clear কর। তারপর server আবার চালা।

## ধাপ ৩ — প্রমাণ, দাবি না

সবগুলা output সহ দেখাবি:

- `php artisan about` — Laravel 9.52.24।
- Database-এ `SELECT 1` চলে, table count, একটা পরিচিত table-এর row count
  (data না, শুধু সংখ্যা)।
- Homepage-এ HTTP status 500 না।
- Log-এ নতুন `ERROR` line আসে নাই।
- `composer.lock` hash আগের মতোই, কোনো package বদলায় নাই।

## থামার নিয়ম

- Table count 0 হইলে বা import অসম্পূর্ণ হইলে থাম, report কর। নিজে
  আবার import চালাবি না।
- Sudo/root password লাগলে থাম, আমাকে জিগা। Guess করবি না।
- Migration, composer update, package change — একটাও না।
- বড় log, পুরা `composer show`, Laravel docs আবার fetch করবি না।
  Output ছোট রাখ, দরকারি line-টুকুই নে। আগের session-এ input token
  ১৪ লাখের বেশি গেছে, ওই অপচয় আবার না।
