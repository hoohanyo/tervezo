# Gyorstervező – webapp telepítése (GitHub Pages)

Ugyanúgy megy, mint a Flottakezelő és a Metrum: egy saját GitHub-repó, a fájlok a repó gyökerében.

1. GitHub → **New repository**, név például: `tervezo` (Public).
2. **Add file → Upload files**: húzd be a zip **tartalmát** (nem a mappát):
   `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`,
   `icon-maskable-512.png`, `apple-touch-icon.png`, `.nojekyll` → **Commit changes**.
3. **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main` / `(root)` → **Save**.
4. Egy-két perc múlva elérhető: `https://hoohanyo.github.io/tervezo/`

## Telefonra, appként
- **Android (Chrome):** nyisd meg a címet → ⋮ menü → *Alkalmazás telepítése* (vagy *Hozzáadás a kezdőképernyőhöz*).
- **iPhone (Safari):** Megosztás gomb → *Főképernyőhöz adás*.
Telepítve saját ikonnal, címsor nélkül indul, és net nélkül is működik.

## Frissítés
Új verziónál csak az új fájlokat kell ugyanígy feltölteni (felülírják a régieket).
Az app a következő megnyitáskor magától frissül (a láblécben látszik a verziószám).
Ha a GitHub még a régit mutatja, várj pár percet: a Pages-közzététel sorban áll (Actions fül).

## Adatok
A tervek a telefonon, a böngésző tárhelyén vannak – nem a GitHubon, és senki más nem látja őket.
- A Niotron-app tervei ide nem jönnek át, az külön tárhely.
- Ha a böngésző adatait törlöd (vagy az appot eltávolítod), a tervek is törlődnek.
- iPhone-on a Safariban megnyitott és a főképernyőre tett app külön tárhelyet használ.
