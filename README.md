# VERSUS AI – strona firmowa

Strona internetowa firmy VERSUS AI, która robi strony www, czatboty, agentów AI i automatyzacje dla małych firm.

Na stronie są: opis usług, jak wygląda współpraca, przykładowy cennik, częste pytania, formularz zamówienia i prosty asystent (czatbot), który pomaga ten formularz wypełnić.

## Jak otworzyć stronę

Kliknij dwa razy plik `index.html`. Strona otworzy się w przeglądarce. Nic nie trzeba instalować.

## Pliki

- `index.html` – cała strona (wygląd, teksty i skrypty w jednym pliku)
- `logo.jpg` – logo
- `tlo.jpg` – obrazek w tle

## Formularz zamówienia

Teraz formularz wysyła zamówienie przez `mailto:`, czyli otwiera program pocztowy odwiedzającego z gotową wiadomością na adres biuro.versusai@gmail.com.

Żeby formularz wysyłał dane sam, bez otwierania poczty, wystarczy założyć formularz na [Formspree](https://formspree.io) i wpisać jego adres w stałej `FORM_ENDPOINT` na dole pliku `index.html` (np. `const FORM_ENDPOINT='https://formspree.io/f/abcdwxyz';`).
