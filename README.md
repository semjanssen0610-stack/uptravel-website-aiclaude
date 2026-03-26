# UpTravel Website

Officiële website van UpTravel — exclusieve, volledig verzorgde luxe groepsreizen naar Marbella, Ibiza en Curaçao.

## Bestanden

| Bestand | Pagina |
|---|---|
| `index.html` | Homepage |
| `marbella.html` | Marbella landingspagina |
| `ibiza.html` | Ibiza landingspagina |
| `curacao.html` | Curaçao landingspagina |
| `style.css` | Gedeelde stijlen |
| `main.js` | Gedeelde scripts (animaties, cursor, nav) |

## GitHub Pages instellen

1. Ga naar je repository → **Settings**
2. Klik links op **Pages**
3. Onder **Source**: kies **Deploy from a branch**
4. Branch: **main** → map: **/ (root)** → **Save**

Je site is live op: `https://jouwgebruikersnaam.github.io/jouwreponaam/`

## Eigen domein koppelen

1. **Settings → Pages → Custom domain** → vul je domein in → Save
2. Bij je domeinregistrar voeg je toe:

**A-records** (voor `uptravel.nl`):
```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

**CNAME** (voor `www.uptravel.nl`):
```
jouwgebruikersnaam.github.io
```

DNS-wijzigingen kunnen tot 24 uur duren. GitHub activeert daarna automatisch HTTPS.

## Foto's vervangen

Alle foto's komen van Unsplash. Vervang de URL's in de HTML-bestanden door eigen foto's:
- Upload je foto's ergens (bijv. GitHub zelf, of Cloudinary gratis tier)
- Vervang de `https://images.unsplash.com/...` URL's door jouw eigen URL's

## KVK & Links

- KVK: 99733528
- Reisvoorstel formulier: https://www.survio.com/survey/d/V3O0A8Y4U1M3D2J5M
