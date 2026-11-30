# Polityka prywatności – Bingownia

Obowiązuje od 30 listopada 2026 r.

Polityka dotyczy aplikacji Bingownia na Androida (`com.silver.bingownia`) oraz jej wersji przeglądarkowej. Aplikację tworzy Koło Naukowe Silver.NET działające w SGGW w Warszawie.

## W skrócie

- Aplikacja nie wymaga konta ani logowania.
- Nie wyświetla reklam.
- Nie prowadzimy własnego serwera gry i nie przechowujemy plansz ani nicków.
- Nie sprzedajemy danych.

## Jakie dane są używane

**Plansze.** Zapisane plansze są przechowywane na urządzeniu użytkownika. System Android może dołączyć je do kopii zapasowej na koncie Google, jeśli użytkownik ma ją włączoną.

**Nick i przebieg gry.** Nick wpisany przy tworzeniu pokoju lub dołączaniu, treść planszy i zaznaczone pola są przesyłane szyfrowanym połączeniem do uczestników tego samego pokoju. Nick nie jest zapisywany po zakończeniu gry. Nie wpisuj danych, których nie chcesz pokazać innym graczom.

**Aparat.** Aparat służy tylko do skanowania kodu QR pokoju. Obraz jest przetwarzany na urządzeniu, nie jest zapisywany ani wysyłany.

**Dane techniczne połączenia.** Aby połączyć graczy, aplikacja korzysta z usług zewnętrznych, które otrzymują adres IP i dane potrzebne do zestawienia połączenia:

- PeerJS – nawiązanie połączenia, otrzymuje też identyfikatory uczestników i pokoju,
- serwer STUN Google – ustalenie adresu urządzenia w sieci,
- ExpressTURN – przekazywanie zaszyfrowanych danych, gdy bezpośrednie połączenie jest niemożliwe; dostawca nie może odczytać treści gry.

Przy bezpośrednim połączeniu urządzenia uczestników mogą poznać nawzajem swoje adresy IP.

**Diagnostyka skanera.** Na Androidzie do odczytu kodów QR służy Google ML Kit. Biblioteka może wysyłać do Google informacje o urządzeniu i aplikacji, identyfikator instalacji, dane o wydajności i kody błędów. Według Google dane są szyfrowane podczas przesyłania i nie są przekazywane podmiotom trzecim. Szczegóły: https://developers.google.com/ml-kit/android-data-disclosure

**Wersja przeglądarkowa.** Jest udostępniana przez GitHub Pages, które może rejestrować adres IP odwiedzających.

## Przechowywanie i usuwanie danych

Zapisaną planszę można usunąć w aplikacji, w ekranie „Moje plansze”. Wszystkie dane lokalne usuwa odinstalowanie aplikacji lub wyczyszczenie jej danych, a w przeglądarce wyczyszczenie danych strony. Kopią zapasową zarządza się w ustawieniach konta Google. Dane przetwarzane przez usługi zewnętrzne podlegają zasadom ich dostawców.

## Dzieci

Aplikacja nie jest kierowana do dzieci poniżej 13 lat.

## Zmiany i kontakt

Zmiany polityki publikujemy na tej stronie. Pytania o prywatność można zgłaszać przez https://github.com/SilverNETGroupSGGW/Bingownia/issues (zgłoszenia są publiczne, nie podawaj w nich danych osobowych) lub na adres e-mail podany na stronie aplikacji w Google Play.
