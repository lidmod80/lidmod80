# Lida Modanloo

**AI consultant & full-stack developer.** I design and ship multilingual AI assistants — retrieval-grounded, tool-calling, voice-capable — and the systems that live behind them.

Most of my work runs in Persian, English and Turkish at the same time, RTL-first. That constraint shapes everything I build: model routing, prompt design, UI layout, database seeding.

---

## What I build

**Multichannel AI assistants.** One brain, several surfaces: a chat widget on the site, an embeddable version for external pages, a Telegram bot, and voice notes in and out. Retrieval over a pgvector knowledge base keeps answers grounded in the client's own approved content instead of invented, with function calling to capture leads and hand off to humans when a question needs one.

**The systems around them.** An assistant that captures a lead is only useful if someone acts on it, so I build the rest too: sales pipelines, contact records with interaction history, timed follow-ups with scheduled digests, and authenticated client portals with row-level security.

**Mobile, when the problem needs it.** On-device inference with TFLite, cloud fallback, and audio-first interfaces.

---

## Selected work

### ROMEL — trilingual property-management platform *(private)*
A production site and back office for an Istanbul hospitality and property-management company, in Persian, English and Turkish.

- Retrieval-augmented assistant over pgvector, exposed on web, an embeddable widget, and Telegram — with speech-to-text and text-to-speech for voice conversations
- Quality-first, language-aware model routing across OpenRouter, with tool-capable fallbacks so the assistant always answers even when a provider rate-limits
- CRM: six-stage pipeline, auto-created contact records with phone/email normalisation, interaction history, scheduled follow-up digests
- Owner portal: authenticated monthly statements, permit status, and turnover photos, with row-level security on every table and all writes server-side

`Next.js 16` · `React 19` · `TypeScript` · `Tailwind 4` · `Supabase` · `pgvector` · `ElevenLabs` · `Vercel`

### AIsens — walking assistance for blind and low-vision users *(private)*
A Flutter app giving real-time obstacle detection and spoken guidance.

- On-device TFLite detection with an online backend, switching automatically on connectivity
- Depth estimation, path guidance, scene description, and stereo-panned spatial audio cues
- Optional cloud sync for settings, event logs and model storage

`Flutter` · `Dart` · `TFLite` · `Supabase`

### [mafia-ai](https://github.com/lidmod80/mafia-ai) — AI-hosted Mafia platform
A full browser game with an AI narrator, nine roles, night/day phases and live voting. Persistent ELO leaderboard on Supabase with RLS and a guarded `record_match` function — and a local-storage fallback so the game works fully even with no backend configured.

[Live demo](https://mafia-ai-lidamoda.vercel.app) · `Supabase` · `Vercel`

---

## Toolbox

**AI:** RAG · pgvector embeddings & chunking · function calling · multi-model routing & fallback · conversation memory · speech-to-text / text-to-speech
**Web:** Next.js · React · TypeScript · Tailwind · i18n & RTL
**Data:** Supabase · PostgreSQL · SQL migrations · row-level security · triggers
**Mobile:** Flutter · Dart · on-device inference
**Ship:** Vercel · scheduled jobs · Claude Code

---

<div dir="rtl">

## فارسی

مشاور هوش مصنوعی و توسعه‌دهنده‌ی فول‌استک. دستیارهای هوشمند چندزبانه می‌سازم — مبتنی بر محتوای رسمیِ خودِ کسب‌وکار (RAG)، با قابلیت فراخوانی ابزار و گفتگوی صوتی — به‌همراه سیستم‌هایی که پشت آن‌ها لازم است: CRM، قیف فروش، پنل مدیریت و پورتال مشتری.

تمرکز من روی پروژه‌های سه‌زبانه‌ی فارسی/انگلیسی/ترکی و راست‌به‌چپ است؛ از انتخاب و مسیریابی مدل تا چیدمان رابط کاربری، همه‌چیز با همین محدودیت طراحی می‌شود.

**در دسترس برای:** طراحی و راه‌اندازی دستیار هوشمند چندکاناله، بهینه‌سازی و فعال‌سازی فروش وب‌سایت، و مشاوره‌ی هوش مصنوعی برای کسب‌وکارها.

</div>

---

📫 **lidmod80@gmail.com**
