# Państwa–Miasta Online — wersja testowa bez płatnego backendu

Ta wersja jest przeznaczona do testów ze znajomymi i korzysta z Firebase Authentication (logowanie anonimowe), Firebase Realtime Database, GitHub Pages oraz publicznego endpointu Wikidata. Nie wymaga Firebase Cloud Functions ani planu Blaze.

## Pliki
- `index.html` — aplikacja gry.
- `firebase-config.js` — konfiguracja Twojego projektu Firebase.
- `database.rules.json` — reguły dostępu do Realtime Database.

## Co działa w tej wersji
- pokoje i kody dołączania, 2–10 osób;
- synchronizacja stanu pokoju przez Realtime Database;
- rundy z losową literą i timerem;
- prywatne odpowiedzi do końca rundy;
- sprawdzanie pierwszej litery;
- wstępna kontrola kategorii przez Wikidata dla państw, miast, imion, zwierząt, roślin i zawodów;
- głosowanie graczy nad odpowiedziami oznaczonymi „Do oceny”;
- punktacja 10 za unikalną zaakceptowaną odpowiedź i 5 za powtórzoną.

## Ograniczenia
- To wersja testowa, nie produkt produkcyjny. Gracze w pokoju są sobie wzajemnie zaufani; członek pokoju ma szerokie uprawnienia do danych tego pokoju.
- Weryfikacja Wikidata może nie rozpoznać odmiany, synonimu, nazwy regionalnej lub nowego hasła. Takie odpowiedzi trafiają do głosowania. „Rzecz” zawsze wymaga głosowania.
- Wikidata jest zewnętrzną, publiczną usługą i może czasem odpowiadać wolno lub ograniczać zapytania.
- Nie ma serwerowej ochrony przed celowym manipulowaniem wynikami. Nie używaj tej wersji do rozgrywek z nieznajomymi.
- Przy wyjściu gracza jego wpis jest usuwany, więc wynik wcześniejszych rund tego gracza może przestać być widoczny. Warto kończyć grę w jednym składzie.

## Konfiguracja Firebase
1. W Firebase Console otwórz Authentication → Sign-in method i włącz **Anonymous**.
2. Otwórz Realtime Database → Rules.
3. Wklej zawartość `database.rules.json` i opublikuj reguły.
4. W Authentication → Settings → Authorized domains dodaj domenę GitHub Pages po opublikowaniu strony (np. `twoj-login.github.io`).
5. Nie włączaj planu Blaze. Ta wersja nie korzysta z Cloud Functions.

## Publikacja przez GitHub Pages
1. W repozytorium `panstwa-miasta-online` podmień `index.html`, `firebase-config.js` i `database.rules.json` na pliki z tego pakietu.
2. Otwórz Settings → Pages.
3. W sekcji Build and deployment wybierz Deploy from a branch, branch `main`, folder `/ (root)`, a następnie Save.
4. Po opublikowaniu dodaj domenę `twoj-login.github.io` w Firebase Authentication → Settings → Authorized domains.
5. Otwórz adres GitHub Pages na dwóch urządzeniach i przetestuj utworzenie pokoju oraz dołączenie kodem.

## Ważne
Konfiguracja Firebase w `firebase-config.js` jest publiczna z założenia dla aplikacji webowej. Bezpieczeństwo opiera się na regułach bazy i uwierzytelnianiu, a nie na ukrywaniu `apiKey`. Nigdy nie umieszczaj w repozytorium haseł, prywatnych kluczy ani plików service account.
