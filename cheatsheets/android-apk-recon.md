# Android: rozpoznanie pakietu APK

Ściągawka do statycznego przeglądu własnej aplikacji lub pakietu objętego zakresem programu. Polecenia zakładają katalog roboczy z [README](../README.md).

## 1. Zidentyfikuj wydanie

```sh
shasum -a 256 input/app.apk > notes/package.sha256
unzip -l input/app.apk > notes/archive.txt
apkanalyzer apk summary input/app.apk > notes/android-version.txt
apksigner verify --print-certs input/app.apk > notes/signature.txt
```

Zapisz nazwę pakietu, `versionName`, `versionCode`, minimalny i docelowy SDK oraz SHA-256. Porównaj identyfikator z regulaminem programu. Jeśli program dostarcza split APK, zachowaj cały zestaw. Zmiana pakietu wymaga osobnego rekordu.

| Element | Zawartość |
| --- | --- |
| `AndroidManifest.xml` | Komponenty, uprawnienia, konfiguracja aplikacji |
| `classes*.dex` | Kod aplikacji i bibliotek |
| `res/`, `assets/` | Zasoby, teksty, konfiguracja |
| `lib/<abi>/` | Biblioteki natywne |
| `META-INF/` | Metadane archiwum i, zależnie od wersji podpisu, dane podpisu |

AAB to format publikacji w Google Play. Do instalacji powstaje z niego zestaw APK, więc badaj wariant dostarczony do testów.

## 2. Przeczytaj manifest z pakietu

```sh
apkanalyzer manifest print input/app.apk > work/manifest.xml
rg -n -C 3 'android:exported|android:debuggable|android:allowBackup|android:usesCleartextTraffic|android:networkSecurityConfig|dataExtractionRules' work/manifest.xml
```

Manifest z gotowego pakietu zawiera scalone deklaracje bibliotek. Manifest w repozytorium projektu może ich nie mieć. Brak atrybutu `android:exported` nie zawsze oznacza, że komponent jest niedostępny: w starszych konfiguracjach o dostępności mogą decydować filtry intencji. Sprawdź też `targetSdkVersion`.

| Deklaracja | Pytanie kontrolne |
| --- | --- |
| `activity`, `service`, `receiver`, `provider` | Czy komponent musi być dostępny dla innych aplikacji? Jakie uprawnienie go chroni? |
| `intent-filter` z `VIEW` i `BROWSABLE` | Jakie linki przyjmuje aplikacja i czy sprawdza ich parametry? |
| `provider`, `grantUriPermissions` | Jakie dane udostępnia i komu? |
| `debuggable` | Czy w wersji produkcyjnej debugowanie jest wyłączone? |
| `allowBackup`, `fullBackupContent`, `dataExtractionRules` | Czy dane wrażliwe są wyłączone z kopii zapasowych? |
| `usesCleartextTraffic`, `networkSecurityConfig` | Czy aplikacja dopuszcza nieszyfrowany ruch lub dodatkowe urzędy certyfikacji? |

## 3. Przejrzyj kod

```sh
jadx -d work/jadx input/app.apk

rg -n 'SharedPreferences|openOrCreateDatabase|SQLiteDatabase' work/jadx/sources
rg -n 'AndroidKeyStore|KeyStore|Cipher.getInstance' work/jadx/sources
rg -n 'WebView|addJavascriptInterface|setJavaScriptEnabled' work/jadx/sources
rg -n 'getIntent|getData|getStringExtra' work/jadx/sources
```

Pseudokod z JADX nie jest oryginalnym źródłem. Jeśli metoda jest nieczytelna, porównaj ją z kodem smali:

```sh
apktool d input/app.apk -o work/apktool
```

Zawężaj wyszukiwanie do pakietu aplikacji, aby oddzielić jej kod od kodu bibliotek SDK.

## 4. Sprawdź zasoby i biblioteki natywne

```sh
unzip -l input/app.apk | rg 'assets/|lib/|classes.*\.dex'
unzip -q input/app.apk 'lib/*' -d work/native
file work/native/lib/*/*.so
```

Jeśli pakiet nie zawiera bibliotek natywnych, pomiń ten krok. Zapisz nazwy i wersje bibliotek. Klucz publiczny lub identyfikator klienta OAuth nie jest sam w sobie sekretem; ustal, do czego służy znaleziona wartość.

## 5. Zapisz obserwacje

```text
Komponent lub plik:
Konfiguracja / fragment kodu:
Oczekiwane bezpieczne zachowanie:
Hipoteza:
Plan sprawdzenia na własnym koncie:
Wynik i identyfikator dowodu:
```

Prowadź dziennik także dla wyników negatywnych. Dalej przejdź do [listy OWASP M1–M10](../checklists/owasp-mobile-m1-m10.md).

---

Pełna ścieżka od APK do zgłoszenia jest w książce **Mobile Bug Bounty: APK i IPA krok po kroku**: https://payhip.com/b/up4TI · https://leanpub.com/mobile-bug-bounty-apk-ipa
