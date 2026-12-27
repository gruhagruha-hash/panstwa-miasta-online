# Państwa–Miasta Online — prototyp multiplayer

## Co zawiera
- Interfejs na telefon i komputer.
- Pokoje z kodem, do 10 graczy.
- Synchronizację przez Firebase Realtime Database.
- 7 kategorii, 5/10/15/20 rund, timer 60/90/120 s.
- Ranking sumujący zakończone rundy.
- Weryfikację pierwszej litery i punktowanie unikalnych/powtórzonych odpowiedzi.

## Ważne ograniczenia prototypu
To jest kod aplikacji, nie już opublikowana usługa. Aby połączyć urządzenia, trzeba utworzyć własny projekt Firebase i opublikować pliki na hostingu HTTPS. W tej wersji ocena semantyczna kategorii (czy słowo jest rzeczywiście miastem/rośliną itd.) nie jest automatycznie rozstrzygana przez internet; prototyp sprawdza literę, a weryfikację kategorii należy rozbudować przed użyciem turniejowym. Głosowanie nad sporami i bezpieczne reguły uprawnień też wymagają kolejnego etapu.

## Uruchomienie
1. Utwórz projekt w https://console.firebase.google.com/.
2. Dodaj aplikację Web i skopiuj konfigurację do `firebase-config.example.js`; uzupełnij pola i zmień nazwę pliku na `firebase-config.js`.
3. W Authentication -> Sign-in method włącz **Anonymous**.
4. Utwórz Realtime Database (najlepiej region europe-west1).
5. Wklej zawartość `database.rules.json` w zakładce Realtime Database -> Rules i opublikuj.
6. Opublikuj `index.html` i `firebase-config.js` na hostingu HTTPS (np. Firebase Hosting). `firebase-config.js` musi być obok `index.html`.

## Test lokalny
Nie otwieraj pliku przez `file://`. Uruchom serwer lokalny, np. `python -m http.server 8000`, a następnie otwórz http://localhost:8000. Firebase wymaga poprawnej konfiguracji.

## Dalsze prace przed publicznym użyciem
- Walidacja serwerowa (Cloud Functions) i ograniczenie zapisu do własnych odpowiedzi.
- Weryfikacja kategorii przez słownik/bazę wiedzy, z tolerancją synonimów i nazw własnych.
- Głosowanie/odwołania przy odpowiedziach spornych.
- Mechanizm zamykania rundy i startu następnej rundy odporny na równoczesne kliknięcia.
- Reguły prywatności odpowiedzi do czasu zakończenia rundy.
- Zabezpieczenie przed wielokrotnym dołączaniem i nadużyciami.
