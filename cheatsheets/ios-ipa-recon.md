# iOS: rozpoznanie pakietu IPA

Ściągawka do statycznego przeglądu własnej aplikacji lub pakietu objętego zakresem programu. Polecenia są przeznaczone dla macOS i zakładają katalog roboczy z [README](../README.md). Używaj pakietu dostarczonego przez program lub własnej kompilacji.

## 1. Zidentyfikuj i rozpakuj pakiet

```sh
shasum -a 256 input/app.ipa > notes/package.sha256
unzip -l input/app.ipa > notes/archive.txt
ditto -x -k input/app.ipa work/ipa
ls work/ipa/Payload
```

Ustaw ścieżkę do właściwego pakietu i odczytaj nazwę pliku wykonywalnego z `Info.plist`:

```sh
APP='work/ipa/Payload/Example.app'
EXE=$(/usr/libexec/PlistBuddy -c 'Print :CFBundleExecutable' "$APP/Info.plist")
BIN="$APP/$EXE"

for key in CFBundleIdentifier CFBundleShortVersionString CFBundleVersion MinimumOSVersion; do
  printf '%s: ' "$key"
  /usr/libexec/PlistBuddy -c "Print :$key" "$APP/Info.plist"
done
```

Nazwa katalogu `.app` nie musi być taka sama jak nazwa pliku wykonywalnego.

## 2. Przeczytaj Info.plist

```sh
plutil -p "$APP/Info.plist" > work/info-plist.txt
plutil -convert xml1 -o work/Info.plist.xml "$APP/Info.plist"
```

| Klucz | Pytanie kontrolne |
| --- | --- |
| `CFBundleURLTypes` | Jakie schematy URL obsługuje aplikacja? |
| `NSAppTransportSecurity` | Czy istnieją wyjątki pozwalające na nieszyfrowane połączenia? |
| `LSApplicationQueriesSchemes` | Czy lista sprawdzanych aplikacji jest uzasadniona? |
| `UIFileSharingEnabled`, `LSSupportsOpeningDocumentsInPlace` | Jakie dokumenty są udostępniane lub otwierane z zewnątrz? |
| Klucze `*UsageDescription` | Czy opisy dostępu do danych odpowiadają funkcjom aplikacji? |

## 3. Sprawdź podpis i uprawnienia

```sh
codesign -dv "$APP" 2> work/signature.txt
codesign -d --entitlements :- "$APP" > work/entitlements.plist
plutil -p work/entitlements.plist
```

| Uprawnienie | Pytanie kontrolne |
| --- | --- |
| `com.apple.developer.associated-domains` | Z jakimi domenami aplikacja jest powiązana? |
| `keychain-access-groups` | Które aplikacje współdzielą dane w Keychain? |
| `com.apple.security.application-groups` | Jakie dane trafiają do współdzielonego kontenera? |
| `get-task-allow` | Czy w wersji produkcyjnej debugowanie jest wyłączone? |

## 4. Uwzględnij rozszerzenia

```sh
for ext in "$APP"/PlugIns/*.appex; do
  [ -d "$ext" ] || continue
  echo "=== $ext"
  plutil -p "$ext/Info.plist"
  codesign -d --entitlements :- "$ext"
done
ls "$APP/Frameworks"
```

Rozszerzenia mają własną konfigurację i mogą współdzielić dane z aplikacją główną. Zapisz ich identyfikatory i wersje osobno.

## 5. Zinwentaryzuj binarium

```sh
file "$BIN"
lipo -info "$BIN"
otool -L "$BIN"
otool -hv "$BIN"
```

Zapisz architektury i używane frameworki. Pakiety pobrane z App Store mogą zawierać zaszyfrowany plik wykonywalny; do analizy kodu poproś program o kompilację testową lub użyj własnej.

| Obszar | Na co zwrócić uwagę |
| --- | --- |
| `URLSession` | Weryfikacja certyfikatów i przesyłanie tokenów |
| `SecItemAdd`, `SecItemCopyMatching` | Przechowywanie danych w Keychain |
| `UserDefaults` | Czy zapisano tam dane, które powinny być chronione |
| `WKWebView` | Dozwolone treści i komunikacja z JavaScript |
| CryptoKit, CommonCrypto | Użyte algorytmy i sposób przechowywania kluczy |

## 6. Sprawdź oczekiwane zachowanie linków

Otwieraj tylko linki do własnej aplikacji testowej z syntetycznymi danymi:

```sh
xcrun simctl openurl booted 'scheme://notes/BB-NOTE-001'
```

| Warunek | Bezpieczne zachowanie |
| --- | --- |
| Brak sesji | Ekran logowania albo brak treści |
| Obiekt innego własnego konta testowego | Odmowa dostępu |
| Nieznana ścieżka lub obcy host | Odrzucenie linku |
| Powrót aplikacji z tła | Taka sama kontrola sesji jak przy starcie |
| Po wylogowaniu | Brak dostępu do wcześniejszych danych |

Zapisz, czy test dotyczył zimnego startu, powrotu z tła czy już otwartego widoku.

---

Dalej: [lista OWASP M1–M10](../checklists/owasp-mobile-m1-m10.md). Pełna ścieżka od IPA do zgłoszenia jest w książce **Mobile Bug Bounty: APK i IPA krok po kroku**: https://payhip.com/b/up4TI · https://leanpub.com/mobile-bug-bounty-apk-ipa
