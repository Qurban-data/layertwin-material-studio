# LayerTwin · Material Studio

3D printer üçün interaktiv material studiyası: 10 material (asan / orta / çətin, metal və kompozitlər daxil),
real görünüşlü qapalı printer modeli, 4 parametrik dizayn (L-kronşteyn, qarmaq, dişli çarx, vaza),
çap simulyasiyası, yük / istilik / printer uyğunluğu testləri.

Tək statik `index.html` — build lazım deyil, xarici kitabxana yoxdur (vanilla WebGL).

## Lokal açmaq
`index.html` faylını brauzerdə aç.

## Vercel-ə deploy (GitHub ilə)
1. GitHub-da yeni repo yarat: `layertwin-material-studio` (Public və ya Private).
2. Bu qovluğu push et:
   ```bash
   git init
   git add .
   git commit -m "LayerTwin Material Studio"
   git branch -M main
   git remote add origin https://github.com/<istifadəçi>/layertwin-material-studio.git
   git push -u origin main
   ```
3. https://vercel.com/new → **Import Git Repository** → repo-nu seç.
4. Framework Preset: **Other**. Build Command: boş. Output Directory: boş (kök). → **Deploy**.
5. Link: `https://layertwin-material-studio.vercel.app` (ad tutulubsa Vercel başqa ad verir).

Hər yeni `git push` avtomatik yenidən deploy edir.

## Vercel CLI ilə (GitHub-sız)
```bash
npm i -g vercel
vercel login
vercel --prod
```

## Qeyd
Material dəyərləri tipik diapazondur; konkret makara üçün istehsalçının TDS sənədinə bax.
Mühəndis hesabları sadələşdirilmişdir (konsol, Lewis, nazik divar).
