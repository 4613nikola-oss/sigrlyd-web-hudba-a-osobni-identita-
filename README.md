# Sigrlýð Skjaldmær

Osobní web s písněmi ze Suna ve vikingském stylu (runy, mlha, přehrávač se 4 písněmi).
Čistý HTML/CSS/JS, sestavení přes Vite a pnpm.

## Požadavky
- Node.js 20 nebo novější
- pnpm (`npm i -g pnpm` nebo `corepack enable`)

## Spuštění
```bash
pnpm install
pnpm dev        # vývoj na http://localhost:5173
pnpm build      # hotový web do složky dist/
pnpm preview    # ukázka sestaveného webu
```

## Struktura
- `index.html` celý web (texty, styly, skripty, přehrávač)
- `public/img/` fotky a textury (runy, kámen, mlha)
- `public/audio/` písně (MP3)
- `public/video/` videoklip (MP4)

## Přidání nové písně
1. Nahraj MP3 do `public/audio/`.
2. V `index.html` v poli `tracks` doplň `src:'./audio/nazev.mp3'` a délku `d` v sekundách.

## Nasazení
- **Netlify / Vercel / Cloudflare Pages:** build příkaz `pnpm build`, výstup `dist`.
- **GitHub Pages:** nahraj obsah `dist/` (cesty jsou relativní).
