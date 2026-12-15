# Z Evo Image Metadata v2 — Agent Prompt (2026-12-15)

Copy-paste prompt for the local agent. আগের removal/metadata/SEO prompt page-এর বদলে এইটা — কারণ এইটা আসল table ধরে লেখা।
ভিত্তি: 2026-12-13-এর project copy-তে দেখা schema। **কাজ শুরুর আগে agent বর্তমান code-এ মিলিয়ে নেবে** — copy পুরনো হতে পারে, মিল না থাকলে থামবে আর report দেবে, নিজে ধরে নেবে না।

---

## যা ইতিমধ্যে আছে (নতুন করে বানাবে না)

`media_items` টেবিলে আছে: `path` (unique), `original_name`, `mime`, `size`, `width`, `height`, `hash` (SHA-256, `MediaStoreService`-এ `hash_file('sha256', ...)`), `watermarked`, `original_path`, `uploaded_by`, `title`, `alt_text`, `caption`, `description`, `source`, `category_id`, background-removal field (`bg_removed`, `bg_removed_percent`, `bg_route`)।

`productimages` টেবিলে আছে শুধু: `id`, `image`, `product_id`। **এখানেই আসল ফাঁক** — media library-র সাথে কোনো যোগ নেই, alt নেই, order নেই।

`seo_meta_tags` টেবিল আছে (`meta_title`, `meta_description`, `canonical_url`, `og_image`)। নতুন SEO টেবিল বানাবে না; আগের SeoResolver থাকলে সেটাই ব্যবহার হবে।

## মূল নীতি (ভাঙা যাবে না)

1. **যন্ত্রের মাপা সত্য আর মানুষের লেখা আলাদা।** যন্ত্র যা মাপে (hash, মাপ, রঙ) তা admin বদলাতে পারবে না। মানুষ যা লেখে (alt, title) তা যন্ত্র মুছতে পারবে না।
2. **GPS কখনো public ফাইলে যাবে না, database-এও রাখা হবে না।** Upload-এর সময় EXIF পড়ে orientation ঠিক করে, তারপর public copy থেকে সব EXIF/GPS strip। শুধু `gps_removed = true` এই হিসাবটা থাকবে, coordinate না।
3. **Zombie-র সই নামফলক, তালা না।** XMP-তে সই বসবে (নিচে), কিন্তু চুরি ঠেকানোর আসল কাজ watermark + hash-এর। সই মুছে ফেলা যায় — এই সত্য ধরে design, সইকে প্রমাণ বলে দাবি করা যাবে না।
4. **এক ছবি, এক media row।** একই ছবি library-তে আর product-এ আলাদা copy হবে না; product শুধু media row-কে নির্দেশ করবে।

## ১. Library upload-এ যা যা সংরক্ষণ হবে — `media_items`-এ নতুন column

Migration দিয়ে যোগ করো (সব nullable/default, পুরনো row ভাঙবে না):

| Column | কী | কী কাজে |
|---|---|---|
| `phash` string(16) index | perceptual hash (dHash/aHash) | একই ছবি resize/crop করে আবার upload হলে ধরা; duplicate সতর্কতা |
| `dominant_color` string(7) | প্রধান রঙ `#rrggbb` | placeholder background, রঙ দিয়ে search/filter |
| `palette` json | ৪–৬টা প্রধান রঙ | design মেলানো, "এই রঙের ছবি" খোঁজা |
| `blur_score` float nullable | ঝাপসা মাপ (Laplacian variance জাতীয়) | ঝাপসা ছবি upload-এ সতর্কতা, admin-কে বলা |
| `aspect_ratio` string(12) | যেমন `4:3`, `1:1`, `9:16` | কোন জায়গায় (slider/card/reels) বসবে তা আগেই জানা |
| `orientation` tinyint | EXIF orientation ঠিক করা হয়েছে কিনা তার হিসাব | উল্টা ছবি সমস্যা debug |
| `exif_stripped_at` timestamp nullable | public copy strip-এর সময় | প্রমাণ যে GPS গেছে |
| `gps_present` boolean default false | আসল ফাইলে GPS ছিল কিনা (coordinate না) | privacy audit |
| `xmp_signed_at` timestamp nullable | সই বসানোর সময় | কোন ফাইলে সই আছে জানা |
| `derivative_of_id` bigint nullable index | এই row কোন আসল ছবির derivative | watermark/bg-removed/webp/thumb-এর বংশ |
| `variant` string(20) default `original` | `original` / `watermarked` / `bg_removed` / `webp` / `thumb` | কোনটা কোন রূপ |
| `metadata` json nullable | যন্ত্রের মাপা বাকি হিসাব, `metadata_version` সহ | পরে নতুন মাপ যোগ হলে schema না ভেঙে |
| `metadata_version` smallint default 1 | কোন নিয়মে মাপা | পুরনো row re-extract দরকার কিনা বোঝা |
| `extracted_at` timestamp nullable | শেষ মাপার সময় | backfill হিসাব |

নিয়ম:
- সব মাপ **PHP দিয়েই** (GD/Imagick যা project-এ ইতিমধ্যে আছে), কোনো model/AI না, কোনো বাইরের API না।
- মাপা ব্যর্থ হলে upload আটকাবে না; column null থাকবে, log-এ কারণ। মিথ্যা মান বসানো যাবে না।
- `hash` (SHA-256) আগের মতোই; একই hash আবার এলে নতুন row না বানিয়ে পুরনোটা ফেরত দেবে কিনা — **বর্তমান আচরণ আগে দেখে report, বদলানোর আগে অনুমতি**।

## ২. Zombie-র সই — XMP-তে

Public copy-তে (JPEG/WebP/PNG যেখানে সমর্থন আছে) XMP packet-এ বসবে:

- `dc:creator` = দোকানের নাম (database থেকে, hardcode না)
- `xmp:CreatorTool` = `ZombieCoder Z Evo`
- `photoshop:Credit` = দোকানের নাম
- Custom namespace-এ: `zombie:media_id`, `zombie:sha256` (আসল ফাইলের hash), `zombie:signed_at`

নিয়ম:
- সই বসাতে গিয়ে ছবি নষ্ট হলে সই বাদ, ছবি ঠিক থাকবে; ব্যর্থতা log, success দাবি না।
- সইতে কোনো গোপন তথ্য না — media_id আর hash ছাড়া কিছু না। Customer-এর তথ্য, server path, API key কখনো না।
- Admin setting-এ on/off; default on কিনা Sahon ঠিক করবে — agent নিজে ঠিক করবে না, প্রশ্ন রেখে যাবে।

## ৩. Product upload-এ যা হবে — `productimages`-এ নতুন column

| Column | কী | কী কাজে |
|---|---|---|
| `media_item_id` bigint nullable index | কোন media row | library আর product এক ছবি; alt/metadata এক জায়গায় |
| `alt_text` string nullable | এই product-এর জন্য আলাদা alt (override) | একই ছবি দুই product-এ ভিন্ন alt হতে পারে |
| `sort_order` int default 0 | gallery ক্রম | admin টেনে সাজালে থাকে |
| `is_primary` boolean default false | প্রধান ছবি | card/OG-তে কোনটা যাবে |

নিয়ম:
- পুরনো `image` column মুছবে না; backfill-এ path মিলিয়ে `media_item_id` বসাবে, না মিললে null + report-এ তালিকা। চুপচাপ বাদ না।
- Alt দেখানোর ক্রম: `productimages.alt_text` → `media_items.alt_text` → product নাম দিয়ে auto (শেষ আশ্রয়, আর সেটা auto বলে admin panel-এ চিহ্নিত)।
- Product save-এর সময় নতুন ছবি এলে আগে library-তে row, তারপর product-এ যোগ — উল্টোটা না।

## ৪. SEO — যা অটো হবে, যা হবে না

- OG image = primary ছবির watermarked/webp variant; `seo_meta_tags.og_image`-এ path, নতুন টেবিল না।
- Canonical-এ query string থাকলে strip — **আগে বর্তমান SeoResolver-এর আচরণ দেখে report**, তারপর বদল।
- Alt/title auto-draft হতে পারে (product নাম + category), কিন্তু admin-এর চোখের সামনে, Apply ছাড়া publish না। Auto লেখা আর মানুষের লেখা panel-এ আলাদা চিহ্নে।
- Image sitemap-এ primary + gallery ছবি, alt সহ।

## ৫. Backfill (পুরনো ছবি)

- Artisan command: একবারে নির্দিষ্ট সংখ্যা (যেমন ২০০) করে, resumable, `--dry-run` আগে।
- পুরনো ফাইলে GPS থাকলে strip করে `gps_present`/`exif_stripped_at` বসাবে — **আসল ফাইল বদলানোর আগে dry-run report Sahon-কে দেখাবে**।
- ব্যর্থ ফাইলের তালিকা আলাদা, গোনা সংখ্যা report-এ: মোট / সফল / ব্যর্থ / বাদ।

## প্রমাণ (সব screenshot/log সহ, দাবি শুধু মুখে না)

1. GPS-ওয়ালা ছবি upload → public ফাইলে EXIF/GPS নেই (exiftool বা PHP দিয়ে পড়ে দেখাও), `gps_present=1`, `exif_stripped_at` বসেছে।
2. একই ছবি আবার upload → hash মিল ধরা পড়েছে, আচরণ যা ঠিক হয়েছে তাই।
3. Resize করা একই ছবি → `phash` কাছাকাছি, duplicate সতর্কতা।
4. XMP সই পড়ে দেখাও (media_id, sha256 মিলছে), setting off করলে সই বসে না।
5. Product-এ ছবি যোগ → `media_item_id` বসেছে, alt ক্রম ঠিক, sort বদলালে gallery বদলায়।
6. ঝাপসা ছবি → `blur_score` কম, admin সতর্কতা; পরিষ্কার ছবিতে সতর্কতা নেই।
7. Migration rollback চলে, পুরনো product page আগের মতোই খোলে।
8. Backfill dry-run report: সংখ্যা মিলছে।

## যা করবে না

- কোনো AI/model দিয়ে metadata বানাবে না এই ধাপে।
- GPS coordinate কোথাও সংরক্ষণ করবে না।
- পুরনো column/table মুছবে না, route নাম/URL বদলাবে না।
- সইকে চুরি-প্রমাণ বলে দাবি করবে না।
- বর্তমান schema copy-র সাথে না মিললে নিজে ধরে এগোবে না — থামবে, report দেবে।
