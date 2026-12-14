# Acorn — offline-first JEE/NEET study platform

Installable PWA for phone use, with offline study support.

## Final feature set
- Installable phone app / PWA with versioned service-worker cache.
- Daily goal, streak and gentle weekly parent-share summary.
- Formula sheets and one-page chapter revision cards.
- Smart practice picker based on recorded chapter accuracy.
- Teacher/class progress dashboard and class codes.
- English, Hindi, Marathi, Bengali, Tamil, Telugu and Kannada UI.
- Existing Supabase project configuration is retained.

## School analytics
Run `supabase/schema.sql`, `supabase/schema_phase3.sql`, then `supabase/schema_phase4.sql` in Supabase SQL Editor.

The first visit needs internet so the PWA can cache the app. After installation, the core app and Acorn Plus tools are available offline; cloud analytics sync when connectivity returns.