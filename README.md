# تُؤدة | Tu'adah

تطبيق المهام والقرآن والعبادات — صفحة واحدة، بدون build.

- الواجهة: `index.html` (ملف واحد، القرآن والأذكار جوّاه، بيفتح أوفلاين).
- البيانات: على جهاز المستخدم (localStorage). مفيش أي مشروع Supabase مربوط دلوقتي:
  `window.TUADAH_CONFIG` في أول الملف فاضي عن قصد. لما يبقى لمشروع تُؤدة مشروع
  Supabase خاص بيه، بيتحط فيه `supabaseUrl` و `supabaseAnonKey` (أو من الإعدادات ← السحابة).
- PWA: `manifest.webmanifest` + `sw.js` + `icons/`.
- كل المسارات نسبية (`./`) عشان يشتغل على GitHub Pages تحت `/tuadah/`.

## النشر

```
git add -A && git commit -m "..." && git push
```
GitHub Pages بيخدم من فرع `main` في الجذر.
