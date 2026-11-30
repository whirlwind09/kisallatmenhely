# Mancs Menhely – kisállat örökbefogadás (PHP + MySQL)

## Telepítés XAMPP-pal
1. A `kisallatmenhely` mappát másold a `C:\xampp\htdocs\` mappába (bárhova, almappába is, a név tetszőleges).
2. Indítsd el az XAMPP Control Panelben az **Apache** és a **MySQL** szolgáltatást.
3. Nyisd meg: http://localhost/phpmyadmin → **Importálás** → válaszd ki az `adatbazis/kisallatmenhely.sql` fájlt → **Importálás**.
   (Az adatbázist a fájl létrehozza `kisallatmenhely` néven.)
4. Nyisd meg: http://localhost/ + a mappa neve (pl. http://localhost/kisallatmenhely/)

Ha más MySQL jelszavad van, az `kozos/konfig.php` fájlt írd át.

## Teszt belépések
| Szerep | E-mail | Jelszó |
|---|---|---|
| Admin | admin@kisallatmenhely.hu | Admin123! |
| Felhasználó | teszt@kisallatmenhely.hu | Teszt123! |
| Felhasználó | anna@kisallatmenhely.hu | Teszt123! |

## Mappaszerkezet
- `index.php`, `allatok.php`, `allat.php` – főoldal, állatlista, adatlap + örökbefogadási kérelem
- `regisztracio.php`, `belepes.php`, `kilepes.php` – felhasználókezelés
- `uj_allat.php` – állat bejelentése (felvételi kérelem), `kerelmeim.php` – saját kérelmek
- `admin/` – admin felület (állatok, kérelmek elbírálása, felhasználók)
- `kozos/` – közös részek (konfiguráció, adatbázis, függvények, fejléc, lábléc)
- `eroforrasok/` – CSS és JavaScript
- `feltoltesek/` – feltöltött képek
- `adatbazis/kisallatmenhely.sql` – adatbázis szerkezet + tesztadatok
