# MCP সার্ভার জমে যাওয়া — এজেন্টকে copy-paste প্রম্পট (2026-12-15)

নিচের অংশটা হুবহু কপি কইরা এজেন্টকে দাও। উপরের এই লাইনটা দিও না।

---

তুই আগে শুধু তদন্ত করবি (dry-run / read-only), প্রমাণ ছাড়া কিছু বদলাবি না, কিছু মারবি না।

ঘটনা (আমার নিজের ps আউটপুট, 2026-12-15 রাত ~03:06):
- `~/.opencode/mcp/`-এর সার্ভার মোট ৯টা প্রসেস জমছিল।
- 02:39-এর সেট: public-api দুইবার, cdp, code-intel, image-brand — মোট ৫টা।
- 02:48-এর সেট: cdp, code-intel, image-brand, public-api — মোট ৪টা।
- সবগুলার tty `?`, stat `Ssl`। RSS যোগ কইরা মোট ৪৭৩,৩২৮ KB, মানে প্রায় ৪৬২ MB RAM।
- আমি নিজে `pkill -f ".opencode/mcp/"` দিয়া মারছি। ওইটা সমাধান না, ওইটা ঝাড়ু।

তোর তদন্তে এই প্রশ্নগুলার উত্তর প্রমাণসহ দিবি:

১. মালিক কে: প্রতিটা সার্ভারের ppid, pgid, session id কত? parent বাঁইচা আছে, নাকি ppid 1 হইয়া orphan হইছে?
   কমান্ড: `ps -eo pid,ppid,pgid,sess,tty,stat,lstart,rss,cmd | grep -E "opencode/mcp|opencode" | grep -v grep`
   আর `pstree -aps <pid>` একটা সার্ভারের জন্য।

২. public-api 02:39-এ দুইবার কেন? opencode config-এ mcp entry duplicate আছে কিনা দেখ।
   plugin installer auto-register করে — সে কি প্রতিবার নতুন entry যোগ করে, পুরানটা চেক না কইরা?
   config ফাইলে প্রতিটা সার্ভারের নাম কয়বার আছে গুইনা দেখা।

৩. সেশন বন্ধ হইলে সার্ভার মরে না কেন? MCP stdio সার্ভারের নিয়ম: parent মরলে stdin বন্ধ হয়,
   সার্ভারের নিজের exit করা উচিত। প্রতিটা server.mjs-এ stdin close / end / SIGTERM handler আছে কিনা
   file:line দিয়া দেখা। handler না থাকলে ওইটাই মূল কারণ — আগে ওইটা ঠিক করবি।

৪. দুইটা সেশন একসাথে চললে দুই সেট সার্ভার থাকা বৈধ — stdio pipe প্রতিটা সেশনের আলাদা।
   তাই "একটাই থাকবে" singleton বসাবি না। সমস্যা শুধু orphan: যার parent মইরা গেছে।
   এই পার্থক্যটা তোর সমাধানে থাকতে হইব, নাইলে চলতি সেশনের সার্ভার মাইরা কাজ ভাঙবি।

সমাধান এই ক্রমে, একটা শেষ কইরা প্রমাণ, তারপর পরেরটা:

ক. server.mjs-গুলাতে stdin বন্ধ হইলে আর SIGTERM পাইলে পরিষ্কার exit। এটাই আসল ওষুধ।
খ. config-এ duplicate entry থাকলে installer-এ check-before-add: একই নাম থাকলে আবার যোগ না।
গ. plugin-এ session শুরুর সময় orphan reaper: শুধু সেই প্রসেস মারবে যার cmdline হুবহু
   `~/.opencode/mcp/<name>/server.mjs`, ppid == 1, আর বয়স অন্তত ৬০ সেকেন্ড।
   প্রতিটা reap log-এ লিখবে: pid, নাম, বয়স, RSS। broad pkill pattern কোডে থাকবে না।

প্রমাণের তালিকা (PASS/FAIL, আসল আউটপুটসহ):
১. সেশন খোলার আগে count, খোলার পরে count, বন্ধের ১০ সেকেন্ড পরে count — বন্ধের পর আগের সংখ্যায় ফিরতে হইব।
২. দুই সেশন একসাথে খুইলা একটা বন্ধ কর: অন্য সেশনে tool call চলতে হইব, তার সার্ভার মরবে না।
৩. parent-কে kill -9 কর: সার্ভারগুলা ১০ সেকেন্ডের মধ্যে নিজে exit করবে, orphan থাকবে না।
৪. RAM হিসাব: আগে/পরে RSS যোগফল।
৫. config-এ প্রতিটা সার্ভারের entry ঠিক একটা কইরা।

থামার নিয়ম:
- `node start.js --start-all` (gateway) প্রসেসে হাত দিবি না, ওইটা আলাদা জিনিস।
- চলতি সেশনের সার্ভার মারবি না। সন্দেহ হইলে থামবি, জিগাইবি।
- config বদলানোর আগে backup নিবি, backup-এর path report-এ দিবি।
- প্রমাণ ছাড়া "ঠিক হইছে" কইবি না। কোনটা NOT_TESTED, হুবহু লিখবি।
