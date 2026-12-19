# SRM

İki statik sayt. Build lazım deyil, `index.html` faylını brauzerdə aç.

## Qovluqlar

- `petshop-srm/` — Pet shop üçün SRM (müştəri və satış idarəsi) paneli. Tək fayl: `index.html`.
- `femina-sayt/` — Femina mağaza saytı. `index.html` + şəkillər `img/cut/` (webp) və `img/p3.jpg`.

## Lokal açmaq

```bash
cd femina-sayt && python3 -m http.server 8000
# http://localhost:8000
```

## Yayımlamaq

GitHub Pages: Settings → Pages → Branch `main`, qovluq `/ (root)`. Sonra:
- `https://<user>.github.io/SRM/petshop-srm/`
- `https://<user>.github.io/SRM/femina-sayt/`
