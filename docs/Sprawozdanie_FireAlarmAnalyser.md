# Sprawozdanie z projektu

## System zdalnego monitorowania alarmu przeciwpożarowego  
### FireAlarmAnalyser (ESP8266) + PPozAlarm (Android)

| | |
|---|---|
| **Autor** | Damian Odrowąż |
| **Repozytorium** | [CzytelnyNick/FireAlarmAnalyser](https://github.com/CzytelnyNick/FireAlarmAnalyser) |
| **Składniki** | firmware `FireAlarmAnalyser.ino`, aplikacja `PPozAlarm` |
| **Data** | 2026 |

---

## 1. Cel projektu

Celem projektu było zbudowanie prostego systemu, w którym:

1. moduł **ESP8266** działa jako lokalny serwer HTTP przechowujący stan alarmu przeciwpożarowego,
2. aplikacja mobilna **PPozAlarm** (Android) łączy się z tym serwerem w sieci Wi‑Fi i umożliwia:
   - sprawdzenie statusu połączenia oraz stanu alarmu,
   - skasowanie (reset) alarmu,
   - zdalny restart urządzenia ESP8266.

Projekt pokazuje komunikację mikrokontrolera z aplikacją mobilną w sieci lokalnej, bez chmury i bez pośredniego serwera internetowego.

---

## 2. Założenia i wymagania

| Wymaganie | Realizacja |
|---|---|
| Lokalna sieć Wi‑Fi | ESP8266 w trybie Station (STA) |
| Udostępnienie stanu alarmu | endpoint HTTP `GET /` → `true` / `false` |
| Zmiana stanu alarmu | endpoint `GET /setAlarm?alarm=…` |
| Restart urządzenia | endpoint `GET /setReset?reset=true` |
| Interfejs użytkownika | aplikacja Android z przyciskami akcji |
| Brak HTTPS w LAN | cleartext HTTP (port 80) |

**Uwaga dotycząca czujnika:** w obecnym firmware stan alarmu jest flagą programową (`alarmActive`). Nie ma odczytu pinów GPIO czujnika dymu/płomienia — alarm ustawia się przez HTTP (`/setAlarm`). Schemat połączeń poniżej odzwierciedla faktyczną konfigurację sprzętową wynikającą z kodu.

---

## 3. Użyty sprzęt i oprogramowanie

### 3.1. Sprzęt

- moduł **ESP8266** (typ. NodeMCU / podobny),
- zasilanie przez **micro‑USB 5 V** (komputer lub zasilacz),
- router / punkt dostępowy Wi‑Fi (sieć lokalna),
- smartfon z systemem **Android**.

### 3.2. Oprogramowanie

| Element | Technologia |
|---|---|
| Firmware ESP | Arduino (C++), biblioteki `ESP8266WiFi`, `ESP8266WebServer` |
| Aplikacja mobilna | Android (Java), `HttpURLConnection` |
| Protokół | HTTP/1.1, metody GET |
| Diagnostyka | Monitor szeregowy 115200 baud |

---

## 4. Schemat połączeń

### 4.1. Połączenia sprzętowe

![Schemat połączeń sprzętowych](schematy/schemat-polaczen.svg)

**Opis połączeń:**

1. **Zasilanie** — kabel micro‑USB dostarcza 5 V do modułu ESP8266 i jednocześnie udostępnia UART do programowania oraz monitora szeregowego.
2. **Sieć Wi‑Fi** — połączenie bezprzewodowe (brak kabli sygnałowych): ESP8266 łączy się z routerem jako klient (STA).
3. **Smartfon** — musi być w tej samej sieci LAN co ESP; komunikacja odbywa się po HTTP do adresu IP modułu.
4. **Piny GPIO** — w aktualnym kodzie nieużywane; nie podłączono czujnika ani sygnalizatora.

### 4.2. Architektura systemu

![Schemat architektury](schematy/schemat-architektury.svg)

### 4.3. Przepływ komunikacji

![Schemat przepływu HTTP](schematy/schemat-przeplywu.svg)

---

## 5. Opis oprogramowania

### 5.1. Firmware ESP8266 (`FireAlarmAnalyser.ino`)

Po starcie urządzenie:

1. inicjuje UART (115200),
2. łączy się z siecią Wi‑Fi (`WiFi.begin`),
3. wypisuje uzyskany adres IP na Serial,
4. uruchamia serwer HTTP na porcie **80** z trzema endpointami.

| Endpoint | Parametry | Działanie |
|---|---|---|
| `GET /` | — | zwraca `true` lub `false` (stan `alarmActive`) |
| `GET /setAlarm` | `alarm=true\|false` | ustawia flagę alarmu |
| `GET /setReset` | `reset=true` | po krótkim opóźnieniu wywołuje `ESP.reset()` |

Stan systemu trzymany jest w zmiennej globalnej:

```cpp
bool alarmActive = false;
```

### 5.2. Aplikacja Android (`PPozAlarm`)

Ekran główny zawiera:

- status połączenia (`Status: Połączono` / `Brak połączenia`),
- status alarmu (`Aktywny` / `Brak`),
- przycisk **Połącz z urządzeniem** → `GET /`,
- przycisk **Reset alarmu** → `GET /setAlarm?alarm=false`, potem odświeżenie statusu,
- przycisk **Reset urządzenia** → `GET /setReset?reset=true`.

Adres ESP jest wpisany na stałe w kodzie aplikacji, np.:

```text
http://192.168.100.188/
```

Aplikacja wymaga uprawnień: `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE` oraz zezwolenia na ruch cleartext (HTTP).

---

## 6. Przebieg działania (scenariusz użytkownika)

1. Podłączyć ESP8266 do zasilania USB i wgrać firmware.
2. W monitorze szeregowym odczytać adres IP po udanym połączeniu z Wi‑Fi.
3. Upewnić się, że telefon jest w tej samej sieci; w razie potrzeby zaktualizować IP w `MainActivity`.
4. Uruchomić **PPozAlarm** i nacisnąć **Połącz z urządzeniem**.
5. Gdy status alarmu ma zostać skasowany — **Reset alarmu**.
6. W razie zawieszenia / potrzeby ponownego startu ESP — **Reset urządzenia**.

---

## 7. Testy i obserwacje

| Test | Oczekiwany wynik | Uwagi |
|---|---|---|
| Start ESP + Serial | komunikat o IP | wymaga poprawnych danych Wi‑Fi |
| `GET /` z telefonu | `true` lub `false` | telefon i ESP w jednej sieci |
| `GET /setAlarm?alarm=true` | status = Aktywny | można wywołać przeglądarką |
| `GET /setAlarm?alarm=false` | status = Brak | przycisk w aplikacji |
| `GET /setReset?reset=true` | restart ESP | chwilowa utrata połączenia |

---

## 8. Możliwe rozwinięcia

- podłączenie czujnika dymu/płomienia do GPIO i automatyczne ustawianie `alarmActive`,
- sygnał dźwiękowy / LED na ESP przy aktywnym alarmie,
- usunięcie hasła Wi‑Fi z kodu źródłowego (np. WiFiManager / sekret),
- dynamiczna konfiguracja IP w aplikacji zamiast wartości na sztywno,
- komunikacja asynchroniczna w Androidzie (bez `StrictMode` na wątku UI).

---

## 9. Wnioski

Zrealizowano działający prototyp lokalnego systemu powiadamiania o stanie alarmu PPoż: mikrokontroler ESP8266 udostępnia prosty interfejs HTTP, a aplikacja Android pozwala go odczytać i sterować resetem. Schemat połączeń ogranicza się do zasilania USB oraz łącza Wi‑Fi — warstwa „czujnikowa” w obecnym firmware jest programowa i może być uzupełniona o fizyczny sensor w kolejnej iteracji.

---

## Załączniki

1. [schemat-polaczen.svg](schematy/schemat-polaczen.svg) — połączenia sprzętowe  
2. [schemat-architektury.svg](schematy/schemat-architektury.svg) — architektura systemu  
3. [schemat-przeplywu.svg](schematy/schemat-przeplywu.svg) — sekwencja HTTP  
4. Kod: `FireAlarmAnalyser/FireAlarmAnalyser.ino`, `PPozAlarm/`
