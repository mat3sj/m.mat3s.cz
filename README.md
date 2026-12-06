# m.mat3s.cz

Statický rozcestník her a miniaplikací pro nejmenší. Žádný build, celý web je `public/`.

| Cesta | Co to je |
| --- | --- |
| `/` | rozcestník, jedna dlaždice na hru nebo aplikaci |
| `/komarisezenili/` | písničky z knížky Komáři se ženili, každá dlaždice odkazuje na nahrávku |
| `style.css` | společný vzhled všech stránek |

## Přidání písničky

V `public/komarisezenili/index.html` přidej do pole `SONGS` řádek s názvem, odkazem na nahrávku
(z QR kódu na stránce knížky) a obrázkem:

```js
{ title: 'Já mám koně', url: 'https://www.infoa.cz/qr/…', img: 'img/03-ja-mam-kone.jpg' },
```

Obrázek je výřez ilustrace ze stránky knížky, 800 × 600 px (4 : 3), v `public/komarisezenili/img/`.
Číslo a barva dlaždice se doplní samy podle pořadí.

## Přidání hry nebo aplikace

Nová složka v `public/` s vlastním `index.html`, který načítá `/style.css`, a další `<li>`
s dlaždicí v `public/index.html`.

## Náhled

Stránky odkazují na `/style.css` od kořene, takže je potřeba lokální server:

```bash
cd public && python3 -m http.server
```

## Nasazení

Web servíruje společný Caddy v `/srv/edge` na dropletu z `/srv/static/m.mat3s.cz`
(blok `m.mat3s.cz` v `/srv/edge/Caddyfile`). DNS: A záznam `m` na `207.154.251.240`.

```bash
rsync -av --delete --exclude .git --exclude .idea --exclude .DS_Store public/ root@207.154.251.240:/srv/static/m.mat3s.cz/
```

Caddy čte soubory z disku, takže restart není potřeba.
