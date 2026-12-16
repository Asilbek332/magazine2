# AURA TECH — React + Vite

## Ishga tushirish
1. Kompyuterda Node.js 20 yoki undan yangi versiya o'rnatilgan bo'lsin.
2. Shu papkani VS Code'da oching.
3. Terminalda quyidagilarni bajaring:

```bash
npm install
npm run dev
```

Terminal ko'rsatgan `http://localhost:5173` manzilini brauzerda oching.

## Netlify'ga GitHub orqali joylash
1. Loyihani GitHub repository'ga yuklang. `node_modules` papkasini yuklamang.
2. Netlify'da **Add new site → Import an existing project** ni tanlang.
3. GitHub repository'ni ulang.
4. Build settings quyidagicha bo'lishi kerak:
   - Build command: `npm run build`
   - Publish directory: `dist`
5. **Deploy** ni bosing.

Bu loyiha uchun `netlify.toml` sozlamalari ham qo'shilgan.

## Vercel
- Framework preset: Vite
- Build command: `npm run build`
- Output directory: `dist`

## Asosiy imkoniyatlar
- Smartfonlar katalogi va brendlar bo'yicha filtrlash
- Qidiruv va narx/reytинг bo'yicha saralash
- Mahsulotni tez ko'rish, rang va xotira tanlash
- Savatga qo'shish, miqdorni o'zgartirish va o'chirish
- Saralangan mahsulotlar
- Ro'yxatdan o'tish oynasi
- Mobil qurilmalarga moslashuvchan interfeys
