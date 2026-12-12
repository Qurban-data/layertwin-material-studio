# LayerTwin · Material Studio

**Live demo:** https://layertwin-material-studio-wine.vercel.app

An interactive, browser-based studio for choosing and testing 3D-printing materials.
It links material properties, printer capabilities and part geometry, so a user can see
whether a part can be printed on a given machine and how it is likely to behave.

## What it does

- **10 materials** in three difficulty levels: PLA, PETG, Wood-PLA, Cu-PLA, TPU 95A, ABS,
  PA12-CF (carbon-fibre composite), PC, PEEK and 316L stainless steel
- **3 printer classes:** open-frame FDM, enclosed FDM, industrial FDM with heated chamber,
  with a compatibility check for each material
- **4 parametric parts:** L-bracket, hook, spur gear, vase
- **Print simulation** with a 3D enclosed-printer model (vanilla WebGL, no external libraries)
- **Simplified engineering checks:** load (cantilever bending, Lewis gear-tooth formula,
  thin-wall), heat resistance and printer fit

## Limitations

Material values are typical ranges, not data for a specific spool: check the manufacturer's
technical data sheet (TDS). The engineering calculations are simplified textbook models
for comparison and teaching, not a replacement for testing or FEA.

## Run

Open `index.html` in a browser. It is a single static file with no build step.

---

## Azərbaycanca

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
