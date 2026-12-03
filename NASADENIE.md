# Ako spustiť nový web Olivero na olivero.sk

1. **Nahrať súbory.** Celý obsah tohto priečinka `web/` nahrať na hosting olivero.sk (cez FTP alebo správcu súborov). Starý web si najprv zálohovať.
2. **Ochrana osobných údajov.** V súbore `ochrana-osobnych-udajov.html` doplniť obchodné meno, IČO a sídlo (žlto vyznačené miesta).
3. **Menu z Google tabuľky.** Tabuľku `olivero-menu.xlsx` nahrať do Google Tabuliek, dať Zdieľať → „Ktokoľvek s odkazom: čitateľ“. V `index.html` nájsť riadok `const CONFIG={SHEET_ID:""` a medzi úvodzovky vložiť ID tabuľky (časť odkazu medzi `/d/` a `/edit`).
4. **Rezervácie (voliteľné).** Bez nastavenia sa rezervácia odošle e-mailom z telefónu hosťa na olivero@olivero.sk. Pre odosielanie priamo z webu založiť zadarmo formulár napr. na formspree.io a jeho adresu vložiť do `FORM_ENDPOINT:""`.
5. **Google.** Overiť web v Google Search Console a odoslať `sitemap.xml`. Aktualizovať Google profil firmy (odkaz na web, fotky, hodiny).
6. **HTTPS.** Na hostingu zapnúť certifikát (https://www.olivero.sk).
