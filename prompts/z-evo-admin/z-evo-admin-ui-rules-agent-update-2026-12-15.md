# Z Evo Admin UI Rules — Agent Update (2026-12-15)

Syllabus-এ এই নিয়মগুলো লিখে রাখো। এই প্রজেক্টের admin-এ সবসময় প্রযোজ্য।

## ১. Subtitle / ব্যাখ্যামূলক লেখা নিষেধ

- Page title, card header, form field-এর নিচে কোনো subtitle,
  helper text, ব্যাখ্যামূলক বাক্য বসানো যাবে না।
  উদাহরণ (Removal Settings পেজে এখন আছে, তুলে দিতে হবে):
  "Local PHP runs first. When it fails or removes less than 60%..."
  ধরনের নীল বাক্স/অনুচ্ছেদ admin-এ থাকবে না।
- File path, endpoint, API route (`POST /api/...` ধরনের লেখা),
  free-plan সীমা, technical note — কোনোটাই admin UI-তে দেখানো যাবে না।
- সাধারণ মানুষ (দোকানদার) admin ব্যবহার করে; technical লেখা দেখলে
  ভয় পায়, দেখতেও খারাপ লাগে।
- Label শুধু নাম: "Name", "Base URL", "API Key" — নিচে ব্যাখ্যা না।
  Placeholder-এ উদাহরণ চলতে পারে, field-এর নিচে বাক্য না।

## ২. Existing canonical view-ই মাপকাঠি

- নতুন পেজ/ফর্ম বানানোর আগে admin-এর existing পেজগুলো দেখো:
  একই card, একই header, একই button style, একই form alignment।
- Template-এর existing canonical view ঠিক রেখে update করো —
  নিজের মতো নতুন design, নতুন spacing, নতুন রঙ বসানো যাবে না।
- Alignment না মিললে responsive design ভেঙে যায়। Desktop আর
  mobile দুইটাতেই existing পেজের মতো ভাঙবে কিনা যাচাই করো।

## ৩. প্রতিটি উপাদান existing pattern অনুযায়ী

- **Button:** existing পেজের primary/secondary button-এর style,
  আকার, অবস্থান হুবহু। Header-এ action button থাকলে এক লাইনে,
  ডানদিকে — existing পেজ যেভাবে করে।
- **Form:** label উপরে, field নিচে, দুই column হলে existing
  grid অনুযায়ী। Required চিহ্ন existing নিয়মে।
- **Header:** page title বামে, action ডানে — subtitle ছাড়া।
- **Popup/modal:** existing modal pattern; নতুন ধরনের popup বানানো
  যাবে না। ভিতরে technical লেখা না, শুধু দরকারি কথা।
- **Table:** existing table header style, empty state-এ এক লাইন
  সাধারণ কথা ("No provider rows yet" চলবে, technical ব্যাখ্যা না)।
- **Toggle/badge:** existing component; নিজের বানানো switch না।

## ৪. যাচাই (প্রমাণ)

- Removal Settings পেজ থেকে subtitle বাক্স তুলে screenshot।
- Add Provider ফর্মে field-এর নিচের ব্যাখ্যা লাইন তুলে screenshot।
- নতুন পেজের পাশে existing পেজের screenshot — alignment মিল
  দেখাও।
- Mobile width-এ পেজ ভাঙে না — screenshot।
- Syllabus-এ এই নিয়ম লেখা হয়েছে — file:line দেখাও।
