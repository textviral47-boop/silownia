# Siłownia – PWA

To jest wersja PWA Twojej aplikacji treningowej. Oryginalny wygląd i logika aplikacji zostały zachowane; dodane zostały manifest, ikony, rejestracja service workera oraz cache aplikacji do pracy offline.

## Instalacja na iPhonie

1. Umieść **całą zawartość tego folderu** na hostingu obsługującym HTTPS (np. Netlify Drop lub GitHub Pages).
2. Otwórz otrzymany adres w Safari na iPhonie.
3. Naciśnij **Udostępnij** → **Do ekranu początkowego**.
4. Zostaw włączone „Otwórz jako aplikację internetową” (jeżeli ta opcja jest widoczna), a następnie wybierz **Dodaj**.
5. Uruchom aplikację z nowej ikony. Po pierwszym załadowaniu aplikacja powinna być dostępna również offline.

## Ważne informacje

- Dane treningowe są zapisywane w `localStorage` przeglądarki na tym urządzeniu. Nie ma synchronizacji między urządzeniami ani automatycznej kopii zapasowej.
- Analiza progresu oparta na regułach działa lokalnie. Oryginalny przycisk „Analiza AI” korzysta z `window.claude.use`, czyli środowiska Claude; poza nim funkcja może być niedostępna.
- Service worker działa na HTTPS (lub na localhost podczas testów). Nie instaluj aplikacji przez otwieranie pliku HTML bezpośrednio z pamięci telefonu.
- Aby zaktualizować aplikację po zmianach plików, podmień pliki na hostingu. Przy kolejnej wizycie pobierze się nowa wersja cache.
