ŠEBELA TOOL, s.r.o. — web
=========================

Statický web (index.html s vloženým CSS a JS), bez buildu. Nasazení: Vercel napojený na GitHub (Framework: Other).

STRUKTURA STRÁNKY
  Hero (Strojírenství | Plasty) → Strojírenství → Plasty a pryž → Kapacity → Výrobky → Proces → O nás → FAQ → Poptávka
  Staré kotvy #sluzby, #zamereni, #portfolio a #process dál fungují (přesměrují na nové sekce).

SOUBORY
  index.html          stránka
  404.html            chybová stránka
  img/*.webp + *.jpg  fotky (WebP, při chybě se načte JPEG). Nová fotka = uložit pod stejným názvem v obou formátech
                      + menší verzi NAZEV-800.webp (šířka 800 px) pro mobily (srcset).
  fonts/              Oswald + DM Sans (woff2, self-host, latin + latin-ext)
  js/                 GSAP + ScrollTrigger (self-host). ScrollToPlugin.min.js se už nepoužívá.
  og-image.jpg, favicon*, icon-*, apple-touch-icon.png, site.webmanifest
  robots.txt, sitemap.xml, vercel.json (cache + bezpečnostní hlavičky)
  headpage-web.mp4, hero-poster.jpg   stará hero videa, stránka je nepoužívá (lze smazat)

CO DOPLNIT PŘED OSTRÝM PROVOZEM
  V index.html hledat: "todo", "[DOPLNIT", "[OVĚŘIT", "[FOTO", "[ROZHODNOUT"
  1) Kapacity: stroje (model, osy, rozsah), max. rozměr obrobku, tolerance, termíny, měření, povrchové úpravy.
  2) Plasty: technologie a materiály (plasty i pryž); potvrdit, že formy na plasty dělá vlastní nástrojárna.
  3) Formy: typy forem. Formáty výkresů (PDF, STEP, IGES, DWG, DXF) potvrdit.
  4) Fotky: nahradit dočasné obrázky v img/ reálnými (dílna, stroje, obrobky, formy, plastové díly).
  5) Reference: sekce #reference je skrytá (atribut hidden). Zobrazit, až budou skutečné.
  6) Kontakt: ověřit telefon 582 373 843, e-mail a provozní dobu. Doporučení: e-mail na vlastní doméně.
  7) Doména: canonical/OG/sitemap/robots míří na https://www.sebela-tool.cz/ → připojit doménu ve Vercelu.
  8) Formulář: zatím mailto. Později služba s nahráním výkresu + GDPR text a zásady zpracování údajů.
  9) Profily (Firmy.cz, Mapy.cz, Google): doplnit do JSON-LD "sameAs" (návod v komentáři v <head>).
 10) Vercel Web Analytics: po zapnutí v dashboardu vrátit <script defer src="/_vercel/insights/script.js">.

TESTY PO NASAZENÍ
  Google Rich Results Test (LocalBusiness, Service, FAQPage), PageSpeed Insights, náhled sdílení (OG).
