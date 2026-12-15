# orebatpar

Agent prompts and images, category by category.
এজেন্টকে এই repo-র লিংক দিলেই সে এখান থেকে prompt/image নিয়ে নেবে।

## Prompts

### Z Evo Admin
- `prompts/z-evo-admin/z-evo-admin-ui-rules-agent-update-2026-12-15.md`
  Admin UI rules: subtitle/technical লেখা নিষেধ, existing canonical
  view ঠিক রেখে update, button/form/header/popup existing pattern-এ।

### Z Evo Image / Metadata
- `prompts/z-evo-image/z-evo-image-metadata-v2-agent-prompt-2026-12-15.md`
  Image metadata v2: library upload-এ media_items-এ hash/মাপ/রঙ/blur,
  GPS strip, XMP-তে Zombie সই; product upload-এ productimages-এ
  media_item_id/alt override/sort/primary; backfill dry-run আগে।

### Earning Digital SMS
- `prompts/earning-digital/earning-digital-sms-verification-prompt-2026-12-15.md`
  SMS verification: settings on/off, existing logic untouched,
  15-day cache, এক role-এ একবার, আলাদা table, admin search/approve।
- `prompts/earning-digital/earning-digital-sms-gateway-correction-v2-2026-12-15.md`
  Gateway সংশোধনী: BulkSMSBD, default log provider-এর মিথ্যা success
  বন্ধ, API key masked।

### Plugin / MCP
- `prompts/plugin/mcp-duplicate-servers-agent-prompt-2026-12-15.md`
  Duplicate MCP server fix: dry-run তদন্ত, stdin-close exit,
  duplicate check, orphan reaper।

### Rasel Project
- `prompts/rasel/rasel-db-fix-no-migration-agent-prompt-2026-12-15.md`
  DB-not-found fix, migration ছাড়া।

### সব প্রম্পট এক পেজে
- `prompts/agent-prompts.html` — category অনুযায়ী, Copy বাটনসহ।

## Images

### Landing Page
- `images/landing-page/landing-preview.html` — কার্ড আকারে preview,
  ছবি পেজের ভিতরে বসানো।
- Landing card image prompt (নতুন ছবি বানাতে):
  Square e-commerce landing page card image, [product], clean light
  background, soft studio light, no text, no letters, no watermark,
  centered product composition.
  Vector version: Flat vector illustration, [product], clean flat
  shapes, solid colors, white background, no text, no letters.
