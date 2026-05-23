# olphi.se — webb

Statisk webbplats för **Olphi**: hub på [www.olphi.se](https://www.olphi.se) med info och länkar till apparna **Olphi Drive** och **Arbetsorder**.

Mobilappen [olphi-drive](https://github.com/kattlukt/olphi-drive) länkar hit för priser, företag, support, villkor och integritet.

## Sidor

| URL | Fil |
|-----|-----|
| `/` | `index.html` |
| `/olphi-drive/` | `olphi-drive/index.html` |
| `/olphi-drive/priser` | `olphi-drive/priser/index.html` |
| `/olphi-drive/foretag` | `olphi-drive/foretag/index.html` |
| `/olphi-drive/support` | `olphi-drive/support/index.html` |
| `/olphi-drive/villkor` | `olphi-drive/villkor/index.html` |
| `/olphi-drive/integritetspolicy` | `olphi-drive/integritetspolicy/index.html` |

**Arbetsorder:** [arbetsorder.olphi.se](https://arbetsorder.olphi.se) (separat webbapp).

## Publicera på Strato

1. STRATO Kundcenter → **FTP & SSH** (eller filhanterare).
2. Ladda upp **innehållet i detta repo** till webbroten för **www.olphi.se** (`index.html`, `.htaccess`, `assets/`, `olphi-drive/`).
3. Verifiera t.ex. `https://www.olphi.se/olphi-drive/priser`.

Företags-API för Olphi Drive ska ligga på **`drive.olphi.se`**, inte i denna mapp.

## Lokal förhandsgranskning

```bash
cd /path/to/olphi-website
python3 -m http.server 8080
```

Öppna `http://localhost:8080/` (sökvägar utan trailing slash kan skilja sig från Apache på Strato).

## Anpassa

- E-post på supportsidan (`support@olphi.se`).
- Play Store / App Store-länkar när apparna är publicerade.
- Priser på `/olphi-drive/priser/`.
- Komplettera villkor och integritetspolicy innan butikslansering.
