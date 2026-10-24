# Tylko na Deser – kontekst projektu

Strona https://www.tylkonadeser.pl to domowa pracownia cukiernicza w Poznaniu prowadzona przez Julię Polak (zatwierdzenie Sanepidu, zarejestrowana działalność). Oferta: torty na zamówienie (urodzinowe, komunijne, weselne), makaroniki, serniki, słodkie stoły (wesela, chrzciny, eventy firmowe), ciasta i tarty, zamówienia specjalne.

**Cel:** więcej zapytań ze strony i widoczność w Google na lokalne frazy („tort komunijny Poznań”, „tort urodzinowy Poznań”, „słodki stół wesele Poznań”).

Treści strony są po polsku. Z właścicielem repo rozmawiamy po polsku.

## Zasady pracy

1. **Małe kroki.** Jeden commit to jedna logiczna zmiana, opis commita po polsku. Po każdym kroku pokaż, co się zmieniło, i poczekaj na akceptację, zanim przejdziesz dalej.
2. **Nie wymyślaj danych biznesowych.** Ceny, porcje, smaki, zasady, opinie i liczby trafiają jako placeholdery do jednego miejsca (`content/dane.json`) z komentarzem `TODO: uzupełnić z Julią`. Na stronie mają wyglądać na gotowe.
3. Zachowaj obecny styl wizualny i kolorystykę. Projektuj mobile first.
4. Nie psuj zgód cookies ani zapisów RODO. Każde zdarzenie analityczne wysyłaj tylko po zgodzie użytkownika.
5. **Zapytaj przed:** zmianą stacku lub sposobu wdrażania (np. migracją do Astro), zastąpieniem FormSubmit, dodaniem zewnętrznej usługi lub biblioteki albo usunięciem istniejącej treści.

## Stack i wdrożenie

- Czysty HTML bez kroku budowania. `index.html` zawiera inline cały CSS (zminifikowany, w jednej linii `<style>`) i cały JS (na końcu `<body>`). Obok jest `polityka-prywatnosci.html`.
- Hosting: Cloudflare (najpewniej Cloudflare Pages, serwujące pliki z repo bez builda).
- Podgląd lokalny: `npm run dev` (browser-sync, port 3000).
- `resources/` (pliki źródłowe logo, PDF) jest w `.gitignore`.

## Stan techniczny (audyt z 2026-10-24)

**Analityka**
- GA4 `G-9B9Z6LRLRN` przez `gtag.js`. Skrypt ładuje się dopiero po kliknięciu „Akceptuję wszystkie” (`localStorage.tnd_consent` = `accepted` / `declined`). To blokada skryptu, nie Consent Mode v2.
- Kod GA i banera jest powielony w `index.html` i `polityka-prywatnosci.html`.
- Zdarzenia własne wysyła `track()` (tylko po zgodzie): `click_phone`, `click_email`, `click_whatsapp` (`link_url`, `link_location`), `generate_lead` (`form_name`, `order_type`). Na `dziekujemy.html` i `404.html` GA ładuje się tylko przy wcześniejszej zgodzie, bez banera. `404.html` wysyła `page_not_found`.

**Formularz**
- FormSubmit AJAX: `https://formsubmit.co/ajax/tylkonadeser@gmail.com`. Walidacja własna w JS. Po wysłaniu następuje przekierowanie na `dziekujemy.html` (po `generate_lead`, maks. 1,2 s).
- Pola: `name`, `email`, `phone` (wymagany jeden z dwóch), `order_type` (select), `message`, `consent`.

**Instagram**
- Feed z Behold.so (`BEHOLD_FEED_ID` w JS). Ładuje się w `requestIdleCallback` i podmienia kafelki `[data-insta]` na zdjęcia. Bez JS albo przy błędzie zostają kafelki z ikoną. Rozwiązanie działa i **zostaje**.

**Dane strukturalne**
- JSON-LD `LocalBusiness` w `<head>` `index.html`. Zawiera `aggregateRating` 5/3, ale opinie na stronie są zakomentowane. Docelowo: `Bakery` + `FAQPage`, a ocena spójna z widocznymi opiniami.

**Treść i SEO**
- Hero: logo jako maska CSS, H1 ukryty (`sr-only`), przyciski „Złóż zamówienie” / „Poznaj ofertę”. Zdjęcie `uploads/wizu_2.jpg` (opakowanie) jest w sekcji O mnie, nie w hero.
- Kolejność sekcji: Hero → O mnie → Oferta (6 kafelków bez cen) → Galeria (17 zdjęć) → [Opinie: zakomentowane] → Instagram → Kontakt.
- `sitemap.xml` zawiera adresy z kotwicami (`/#oferta` itd.) i `lastmod` 2026-05-11.
- `https://tylkonadeser.pl` zwraca 200 bez przekierowania na `www` (duplikat; trzeba to ustawić w Cloudflare). `http://` → `https://` działa.
- `404.html` w katalogu głównym, ze ścieżkami bezwzględnymi (Pages zwraca ją z kodem 404 dla nieistniejących adresów).

**Zdjęcia**
- Galeria: `<picture>` z WebP i fallbackiem JPEG, `loading="lazy"`, `width`/`height` (wszędzie wpisane 1350×1800). Brak `srcset`, nazwy plików to UUID, alty są ogólne. Pojedyncze WebP ważą do ~460 KB.
- Lightbox otwiera `img.src`, czyli JPEG zamiast WebP.

**Kolory** (`:root`): `--primary #e16850`, `--secondary #e69a6f`, `--accent #d888af`, `--bg #f5ece1`, `--light #fbf7f2`, `--dark #3a2218`, `--muted #9a7060`. Fonty: Playfair Display (nagłówki), Montserrat (tekst).

## Ustalenia z właścicielem

- Docelowy e-mail kontaktowy to `kontakt@tylkonadeser.pl`, także w formularzu. Zmiana adresu w FormSubmit wymaga kliknięcia maila aktywacyjnego.
- Telefon: `+48 669 591 519` (`tel:+48669591519`). WhatsApp pod tym samym numerem: `https://wa.me/48669591519`.
- Instagram: zostaje Behold.so.
- Etap 0 i 1 robimy w obecnym HTML-u. Przed Etapem 2 przygotować propozycję migracji do Astro (do decyzji właściciela).
- Search Console i powiązanie z GA4 właściciel konfiguruje sam.
- **Dane biznesowe** są w `content/dane.json`. Lokalny skrypt Node (`npm run dane`, bez zależności) wstawia je do HTML między znaczniki `<!-- dane:NAZWA -->…<!-- /dane:NAZWA -->`, a wynik się commituje. Nie wczytywać JSON-a w przeglądarce (SEO). Treści między znacznikami nie edytować ręcznie.

## Plan (postęp)

### Krok 0: porządek
- [x] Commit zaległych zmian
- [x] `CLAUDE.md`
- [x] `content/dane.json` z placeholderami

### Etap 0: pomiar
- [x] Wspólna funkcja śledzenia, działająca tylko po zgodzie
- [x] Zdarzenia `click_phone`, `click_email`, `click_whatsapp`
- [x] Zdarzenie wysłania formularza jako `generate_lead` (nie `form_submit`, żeby nie mieszać się z automatycznym zdarzeniem GA4)
- [x] `dziekujemy.html` (noindex, „odpowiem w ciągu 24 h”) i przekierowanie po wysłaniu formularza
- [x] `404.html`
- [ ] Lista kroków dla właściciela: Search Console, konwersje GA4, przekierowanie bez-www → www w Cloudflare

### Etap 1: strona główna
- [ ] Hero: widoczny H1 z ofertą i miastem, CTA „Zapytaj o termin”, pasek zaufania, slot na zdjęcie
- [ ] Nowa kolejność sekcji: Hero, Oferta, Jak zamówić, Opinie, Smaki, Galeria, O mnie, FAQ, Kontakt
- [ ] Oferta: ceny „od”
- [ ] Jak zamówić w 3 krokach oraz zasady (wyprzedzenie, zadatek, odbiór/dostawa)
- [ ] Opinie: 5–6 opinii ze zdjęciem
- [ ] Smaki i tabela porcji
- [ ] FAQ (~10 pytań) z `FAQPage`
- [ ] Formularz: data wydarzenia, liczba osób, odbiór/dostawa, zdjęcie inspiracji, nowe opcje selecta
- [ ] Przyklejony pasek na mobile: Zadzwoń i WhatsApp
- [ ] Ujednolicenie danych kontaktowych

### Etapy 2–5 (później)
- Etap 2: podstrona `/swieta` (dla firm / dla domu), treść sezonowa w łatwym do podmiany pliku.
- Etap 3: JSON-LD `Bakery` + `FAQPage`, zdjęcia (opisowe nazwy, `srcset`, WebP/AVIF, skrypt konwersji), sitemap bez kotwic, 301 na www, unikalne `title`/`description`, LCP < 2,5 s.
- Etap 4: podstrony kategorii (`/torty-komunijne-poznan` jako pierwsza, potem weselne, słodki stół, urodzinowe, makaroniki, `/cennik`, `/jak-zamowic`) z jednego szablonu.
- Etap 5: kalkulator wyceny z cennikiem w pliku konfiguracyjnym.
