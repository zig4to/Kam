# Kam

Naključna pohodna točka: zemljevid (Leaflet prek CDN, podloga Bergfex OSM), gumb "Vrži kompas"
izbere naključno točko ali vrh v izbranem polmeru. Vanilla PWA brez builda in brez odvisnosti.

## Zagon in deploy

- `npm start` (= `node serve.js`) na portu **8084**. `npm run icons` znova ustvari ikone.
- Deploy: GitHub Pages iz `main` (push = objava).

## Struktura

| Datoteka | Vsebina |
|---|---|
| `js/app.js` | Vsa logika zemljevida in UI (velika datoteka, ~3000 vrstic) |
| `js/db.js` | Supabase klient (`window.sb`) in podatkovni sloj `window.KamData` (get/set/init) |
| `js/auth.js` | Prijava, registracija, odjava |
| `js/config.js` | Supabase URL in anon ključ |
| `js/si-regions.js` | Poenostavljene meje 12 statističnih regij za določanje regije iz koordinat |
| `supabase/NNN_*.sql` | Tabele in RLS (oštevilčeno, nova = naslednja številka) |

## Podatki

- Supabase, skupni projekt `abjnxhfxjolwwxlckkje`. `kam_data`: **ena vrstica na uporabnika**, vsa
  vsebina (shranjene točke, območja, gorovja, seznam "Vem kam grem") je en jsonb v stolpcu `data`.
  `kam_profiles`: deljenje seznama (`share_enabled`, `shared_wishlist`).
- `localStorage` (`kam-data-cache`) je samo zrcalo za delo brez povezave; spremembe se zapišejo
  lokalno in z zamikom potisnejo v oblak.
- Supabase klient ima `storageKey: "kam-auth"`, ker si GitHub Pages aplikacije delijo izvor
  `zig4to.github.io`. Ne briši tega.

## Pravila

- **Service worker**: ob spremembi datotek lupine povečaj `VERSION` v `sw.js` (`'kam-vN'`). SW je
  network-first; ploščice zemljevida (drug izvor) namenoma ne gredo v predpomnilnik.
- **Overpass** (`overpass-api.de`, izbira vrhov): za koordinate vozlišč uporabi `out body`, ne
  `out tags` (ta vrne vozlišča brez `lat`/`lon`).
- Kretnje zemljevida so privzete Leafletove. "Cooperative gestures" so bile odstranjene na
  uporabnikovo željo: ne dodajaj jih nazaj.
