# Mobile Bug Bounty — listy kontrolne Android i iOS

Darmowe materiały do uporządkowanego, **autoryzowanego** przeglądu bezpieczeństwa aplikacji mobilnych. Towarzyszą polskiej książce **Mobile Bug Bounty: APK i IPA krok po kroku** autorstwa PocketLedger Lab.

*English: free checklists for authorized Android and iOS security reviews. The companion book is written in Polish.*

## Materiały

| Plik | Do czego służy |
| --- | --- |
| [Lista kontrolna OWASP Mobile Top 10](checklists/owasp-mobile-m1-m10.md) | Przegląd aplikacji według kategorii M1–M10 z 2024 roku |
| [Android: rozpoznanie APK](cheatsheets/android-apk-recon.md) | Inwentaryzacja pakietu, manifestu, kodu i zasobów |
| [iOS: rozpoznanie IPA](cheatsheets/ios-ipa-recon.md) | Inwentaryzacja `Info.plist`, uprawnień, rozszerzeń i binariów |

## Od czego zacząć

1. Zapisz aktualne zasady programu w karcie zakresu poniżej.
2. Utwórz osobny katalog dla jednego programu i jednego wydania aplikacji.
3. Przejdź ściągawkę dla Androida lub iOS.
4. Uzupełnij listę OWASP, zapisując przy każdym punkcie wynik i dowód.
5. Zgłoś tylko potwierdzone problemy, kanałem wskazanym przez program.

## Karta zakresu

```text
Program i adres regulaminu:
Data sprawdzenia zakresu (ze strefą czasową):
Aplikacje i wersje (package name / Bundle ID / build):
Dozwolone domeny i API:
Własne konta testowe i urządzenia:
Dozwolone techniki:
Wyłączenia i limity:
Kanał zgłoszeń:
```

Przygotowanie katalogu (macOS lub Linux):

```sh
umask 077
mkdir mobile-review-001
cd mobile-review-001
mkdir input work notes evidence report
```

Umieść oryginalny pakiet w `input/`. W `work/` zapisuj wyniki analizy, w `notes/` dziennik, w `evidence/` dowody, a w `report/` wersję do wysłania.

## Jak zapisywać wyniki

| Status | Znaczenie |
| --- | --- |
| Obserwacja | Coś, co widać w pliku, konfiguracji lub zachowaniu aplikacji |
| Hipoteza | Możliwy problem, którego jeszcze nie potwierdzono |
| Potwierdzony skutek | Powtarzalny wynik pokazujący wpływ na dane lub działanie aplikacji |
| Blokada | Brak materiału, środowiska albo zgody |
| Poza zakresem | Aplikacja, host lub czynność niedozwolona przez program — zatrzymaj test |

Przykład: eksportowana aktywność w manifeście to obserwacja. Staje się podatnością dopiero wtedy, gdy test wykaże nieuprawniony dostęp do danych lub funkcji.

## Zasady

Testuj wyłącznie aplikacje, do których masz zgodę, w granicach aktualnego regulaminu programu. Używaj własnych kont i danych syntetycznych. Domena znaleziona w pakiecie nie rozszerza zakresu programu. Nie uzyskuj dostępu do danych innych użytkowników. Zgłaszaj problemy prywatnie, kanałem wskazanym przez organizatora.

## Pełna książka

**Mobile Bug Bounty: APK i IPA krok po kroku** — PocketLedger Lab, wydanie 07, 91 stron, 19 rozdziałów. Książka prowadzi przez pełne ścieżki dla Androida i iOS, testy API, triage i pisanie raportów.

- Payhip (49 PLN brutto): https://payhip.com/b/up4TI
- Leanpub (od 9,99 USD + VAT): https://leanpub.com/mobile-bug-bounty-apk-ipa

## Źródła

- [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/)
- [OWASP Mobile Application Security Testing Guide](https://mas.owasp.org/MASTG/)
