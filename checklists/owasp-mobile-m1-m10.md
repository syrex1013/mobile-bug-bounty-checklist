# Lista kontrolna OWASP Mobile Top 10 (2024)

Oryginalna lista kontrolna do autoryzowanych przeglądów. Kategorie pochodzą z [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/). Przy każdym punkcie zapisz: **OK**, **problem**, **nie dotyczy** albo **nie sprawdzono**, a także identyfikator dowodu.

Używaj własnych kont testowych i danych syntetycznych. Sama nietypowa konfiguracja nie musi oznaczać podatności — sprawdź, czy ma rzeczywisty wpływ.

## M1 — Niewłaściwe użycie poświadczeń

- [ ] W zasobach, kodzie i bibliotekach natywnych nie ma sekretów usług ani haseł wspólnych dla wszystkich instalacji.
- [ ] Znalezione identyfikatory rozróżniono na publiczne (np. identyfikator klienta OAuth) i poufne.
- [ ] Sekrety po stronie serwera nie są dostarczane do aplikacji.
- [ ] Klucze, które muszą trafić do klienta, mają ograniczone uprawnienia.

## M2 — Nieodpowiednie bezpieczeństwo łańcucha dostaw

- [ ] Spisano biblioteki i SDK wraz z wersjami.
- [ ] Sprawdzono znane podatności tych wersji i ustalono, czy podatny kod jest używany.
- [ ] Pakiet pochodzi ze źródła wskazanego przez program; zapisano jego SHA-256 i podpis.
- [ ] Aplikacja nie pobiera ani nie uruchamia kodu z niezweryfikowanych źródeł.

## M3 — Nieprawidłowe uwierzytelnianie i autoryzacja

- [ ] Serwer sprawdza uprawnienia do każdego obiektu, niezależnie od tego, co pokazuje interfejs.
- [ ] Na dwóch własnych kontach testowych konto B nie może odczytać ani zmienić syntetycznego obiektu konta A.
- [ ] Po wylogowaniu i wygaśnięciu sesji chronione funkcje wymagają ponownego zalogowania.
- [ ] Zmiana roli lub uprawnień jest egzekwowana po stronie serwera.
- [ ] Jednorazowe operacje nie wykonują się wielokrotnie po ponowieniu.

## M4 — Niewystarczająca walidacja wejścia i wyjścia

- [ ] Spisano deep linki, URL scheme, pliki otwierane z zewnątrz i inne wejścia.
- [ ] Aplikacja odrzuca nieoczekiwane hosty, ścieżki i parametry.
- [ ] Deep link do prywatnego ekranu bez sesji pokazuje logowanie albo nie pokazuje treści.
- [ ] WebView ładuje tylko zaufane treści, a interfejsy JavaScript nie są dostępne dla niezaufanych stron.
- [ ] Zapytania do lokalnej bazy używają parametrów.

## M5 — Niezabezpieczona komunikacja

- [ ] Cała komunikacja z danymi wrażliwymi używa TLS.
- [ ] Sprawdzono wyjątki ATS na iOS oraz `networkSecurityConfig` i ruch cleartext na Androidzie.
- [ ] Aplikacja weryfikuje certyfikaty serwera.
- [ ] W adresach URL nie są przesyłane tokeny ani dane osobowe.

## M6 — Nieodpowiednia kontrola prywatności

- [ ] Logi, analityka i raporty awarii nie zawierają zbędnych danych osobowych ani tokenów.
- [ ] Podgląd aplikacji w przełączniku aplikacji i powiadomienia nie ujawniają danych wrażliwych.
- [ ] Eksport plików i schowek nie udostępniają danych dłużej, niż to potrzebne.
- [ ] Aplikacja prosi tylko o uprawnienia potrzebne do jej funkcji.

## M7 — Niewystarczająca ochrona binariów

- [ ] Wersja produkcyjna nie jest kompilacją debugową.
- [ ] Sprawdzono, czy ważne decyzje o dostępie zapadają na serwerze, a nie tylko w aplikacji.
- [ ] Oceniono mechanizmy ochrony integralności zgodnie z wymaganiami produktu.
- [ ] Nie zgłoszono samego braku obfuskacji jako podatności bez wykazanego wpływu.

## M8 — Błędna konfiguracja bezpieczeństwa

- [ ] Eksportowane komponenty Androida są potrzebne i chronione odpowiednimi uprawnieniami.
- [ ] Kopie zapasowe i przenoszenie danych wykluczają dane wrażliwe.
- [ ] Uprawnienia iOS (entitlements), grupy Keychain i kontenery aplikacji odpowiadają funkcjom produktu.
- [ ] Rozszerzenia aplikacji mają równie restrykcyjną konfigurację jak aplikacja główna.

## M9 — Niezabezpieczone przechowywanie danych

- [ ] Tokeny i dane wrażliwe nie trafiają jawnym tekstem do `SharedPreferences`, `UserDefaults`, SQLite ani plików tymczasowych.
- [ ] Po wylogowaniu usunięto dane sesji i prywatne dane z pamięci podręcznej.
- [ ] Sprawdzono kopie zapasowe, katalogi współdzielone i pliki eksportu.
- [ ] Dane w Keychain mają odpowiednie ustawienia dostępności.

## M10 — Niewystarczająca kryptografia

- [ ] Aplikacja używa standardowych, aktualnych algorytmów i bibliotek systemowych.
- [ ] Klucze są przechowywane w Android Keystore lub iOS Keychain, a nie na stałe w pakiecie.
- [ ] Wektory inicjalizacyjne i nonce nie są używane ponownie tam, gdzie wymagana jest ich unikalność.
- [ ] Tokeny i wartości bezpieczeństwa powstają z kryptograficznie bezpiecznego generatora losowego.

## Notatka do znaleziska

```text
ID i kategoria OWASP:
Aplikacja, wersja, build, SHA-256:
Obserwacja i jej źródło:
Oczekiwane bezpieczne zachowanie:
Potwierdzony skutek (własne konta, dane syntetyczne):
Dowody: E01, E02 ...
Decyzja: zgłoś / odrzuć / wymaga dalszego sprawdzenia
```

---

Pełny proces od rozpoznania do zgłoszenia opisuje książka **Mobile Bug Bounty: APK i IPA krok po kroku**: https://payhip.com/b/up4TI · https://leanpub.com/mobile-bug-bounty-apk-ipa
