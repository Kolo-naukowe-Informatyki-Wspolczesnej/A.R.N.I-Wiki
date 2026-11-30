# Kontroler (Nadajnik)

Bezprzewodowy nadajnik oparty na płytce **ESP32-C3 Super Mini**, wyposażony w dwuosiowy joystick analogowy z przyciskiem. Odpowiada za odczyt wychyleń drążka (12-bit ADC), odfiltrowanie strefy martwej, asymetryczne skalowanie do wartości procentowych oraz cykliczne przesyłanie pakietów sterujących do robota przez **ESP-NOW** z częstotliwością **50 Hz**.

---

## Lista komponentów

* **Mikrokontroler:** ESP32-C3 Super Mini
* **Element sterujący:** Moduł dwuosiowego joysticka analogowego z przyciskiem (np. KY-023)
* **Zasilanie:** Zewnętrzne źródło zasilania (np. bateria 9 V lub pakiet ogniw)
* **Przetwornica step-down:** Mini360 (lub dowolny stabilizator obniżający napięcie do **5,0 V**)
* **Połączenia:** Złączki WAGO do wspólnej szyny zasilania i masy `GND`

---

## Zasilanie i podłączenie modułów

!!! warning "Ważne przed pierwszym uruchomieniem"
    1. **Regulacja przetwornicy Mini360:** Przetwornice step-down typu Mini360 fabrycznie bywają ustawione na pełne napięcie wejściowe (~9 V). Przed podłączeniem ESP32-C3 należy bezwzględnie wyregulować przetwornicę multimetrem na **4,9 V – 5,0 V**.
    2. **Zasilanie joysticka z `3.3V`:** Piny GPIO i przetwornik ADC w ESP32-C3 tolerują maksymalnie **3,3 V**. Pin zasilający modułu joysticka (często opisany na płytce jako `+5V`) **musi** zostać podłączony do pinu **`3.3V`** na ESP32-C3, a nie do szyny `5V`.
    3. **Programowanie przez USB:** Na czas wgrywania kodu lub odczytu Serial Monitora przez złącze USB-C należy odłączyć zewnętrzne zasilanie z pinu `5V` (`VIN`). Przewód wspólnej masy `GND` może pozostać podłączony.

### Zasilanie (Przetwornica Mini360 → ESP32-C3)

| Przetwornica | ESP32-C3 | Opis |
| :--- | :--- | :--- |
| `IN+` / `IN-` | Bateria 9 V | Napięcie wejściowe z koszyka baterii |
| `OUT-` | `GND` | Wspólna masa układu (np. przez złączkę WAGO) |
| `OUT+` | `5V` (`VIN`) | Wyregulowane napięcie wyjściowe **5,0 V** |

### Joystick analogowy (Oś X, Oś Y)

| Pin joysticka | Pin ESP32-C3 | Opis |
| :--- | :--- | :--- |
| `GND` | `GND` | Wspólna masa układu |
| `+5V` | `3.3V` | Zasilanie potencjometrów bezpiecznym napięciem dla ADC |
| `VRX` | `GPIO 0` | Odczyt analogowy osi X (`steer`) |
| `VRY` | `GPIO 1` | Odczyt analogowy osi Y (`throttle`) |

### Przycisk mechanizmu (`SW`)

| Pin przycisku | Pin ESP32-C3 | Opis |
| :--- | :--- | :--- |
| `SW` (Nóżka 1) | `GPIO 3` *(lub `GPIO 2`)* | Wyzwalacz mechanizmu (tryb `INPUT_PULLUP`) |
| Nóżka 2 | `GND` | Wspólna masa |

!!! info "Uwaga dotycząca pinu przycisku (`PIN_SW`)"
    W pliku `config.h` domyślnie skonfigurowano **`GPIO 3`**. Jeśli przycisk w obudowie kontrolera został podpięty do `GPIO 2`, należy zaktualizować stałą `Config::PIN_SW` w `config.h`.

---

## Schemat podłączenia

W prezentowanym układzie zastosowano przetwornicę **Mini360**, ale można użyć dowolnego modułu step-down przyjmującego napięcie baterii i stabilizującego je do **5,0 V**.

![Schemat podłączeń kontrolera](assets/schemat_kontroler.drawio.png)

---

## Odczyt joysticka i kalibracja (`config.h`)

Mikrokontroler odczytuje napięcie z potencjometrów z rozdzielczością **12-bitową** (surowy zakres `0–4095`).

### Mapowanie sygnałów wejściowych

| Wejście | Kierunek / Stan | Pole `ControlerData` | Zakres wyjściowy |
| :--- | :--- | :--- | :--- |
| `VRX` (`GPIO 0`) | Lewo / Prawo | `steer` | `-100` do `100` [%] |
| `VRY` (`GPIO 1`) | Tył / Przód | `throttle` | `-100` do `100` [%] |
| `SW` (`GPIO 3`/`2`) | Wciśnięty / Puszczony | `button` | `true` / `false` (`!digitalRead`) |

### Martwa strefa i asymetryczne skalowanie

Potencjometry w tanich modułach analogowych rzadko wracają idealnie do połowy skali (`2047`). Z tego powodu w klasie `Joystick` zastosowano dwa rozwiązania:

1. **Martwa strefa (`DEADZONE = 80`):** Jeśli odczyt różni się od skalibrowanego środka o nie więcej niż `80` jednostek ADC (~2% zakresu), funkcja zwraca dokładnie `0`. Zapobiega to drganiom i samoistnemu ruszaniu robota przy puszczonym drążku.
2. **Asymetryczne mapowanie:** Po wyjściu poza martwą strefę osobno skalowany jest zakres ujemny `[0 .. center - DEADZONE]` na `[-100 .. 0]` oraz dodatni `[center + DEADZONE .. 4095]` na `[0 .. 100]` wraz z ograniczeniem `constrain()`. Gwarantuje to pełne `100%` wychylenia w obu kierunkach niezależnie od przesunięcia środka.

### Kalibracja nowego egzemplarza joysticka

1. Wgraj kod kontrolera i otwórz Serial Monitor (`115200 baud`).
2. Pozostaw joystick w pozycji spoczynkowej i odczytaj surowe wartości `analogRead(PIN_VRX)` oraz `analogRead(PIN_VRY)`.
3. Wpisz zmierzone wartości do stałych `Config::CENTER_X` oraz `Config::CENTER_Y` w `config.h` (aktualnie `2138` i `2195`).
4. Jeśli w spoczynku wartości nadal lekko „pływają” mimo kalibracji środka, zwiększ nieznacznie `Config::DEADZONE`.

*(Uwaga: stałe `SERVO_MIN` i `SERVO_MAX` w `config.h` kontrolera są pozostałością po wcześniejszej wersji projektu — logiką kątów serwa zarządza obecnie w całości kod odbiornika w robocie).*

---

## Komunikacja bezprzewodowa (ESP-NOW)

Kontroler inicjuje interfejs Wi-Fi w trybie stacji (`WIFI_STA`) i wysyła binarną strukturę `ControlerData` bezpośrednio na adres MAC robota z interwałem **`20 ms`** (**50 Hz**).

### Dlaczego moc nadajnika to `WIFI_POWER_8_5dBm`?

Płytki **ESP32-C3 Super Mini** ze względu na kompaktową antenę ceramiczną oraz niewielki wbudowany stabilizator `3.3V` są podatne na zakłócenia własnego sygnału i spadki napięcia przy domyślnej maksymalnej mocy nadawania (`19.5 dBm`). Obniżenie mocy w `Radio::begin()` do **`8.5 dBm`** zapewnia znacznie stabilniejszą transmisję ESP-NOW bez gubienia pakietów.

### Parowanie z odbiornikiem (`RECEIVER_MAC`)

Adres MAC odbiornika należy zdefiniować w `config.h` jako 6-bajtową tablicę:

```cpp
constexpr uint8_t RECEIVER_MAC[6] = {0x68, 0x25, 0xDD, 0x21, 0x3D, 0xB8};
```

Każde wysłanie pakietu wywołuje asynchroniczny callback `Radio::onDataSent()`, który wypisuje na port szeregowy status dostarczenia ramki na poziomie warstwy łączności:
* `OK` (`ESP_NOW_SEND_SUCCESS`) — robot odebrał i potwierdził ramkę,
* `ERROR` — brak potwierdzenia (robot wyłączony, poza zasięgiem lub błędny `RECEIVER_MAC`).

---

## Środowisko i struktura kodu

### Konfiguracja pod ESP32-C3 Super Mini

Przy kompilacji w **PlatformIO** (lub Arduino IDE) dla płytki ESP32-C3 Super Mini z natywnym portem USB-C należy upewnić się, że włączona jest flaga USB CDC:

```ini
build_flags =
    -D ARDUINO_USB_MODE=1
    -D ARDUINO_USB_CDC_ON_BOOT=1
```

Bez flagi `ARDUINO_USB_CDC_ON_BOOT=1` komunikaty z `Serial.printf()` nie pojawią się na monitorze portu szeregowego po podłączeniu przez USB-C.

### Mapa plików

| Moduł | Opis odpowiedzialności |
| :--- | :--- |
| `main.cpp` | Inicjalizacja modułów, pętla odczytu i wysyłki pakietów co `20 ms`, logowanie na Serial |
| `config.h` | Piny GPIO, kalibracja środka joysticka, martwa strefa, adres MAC robota, struktura `ControlerData` |
| `joystick.*` | Konfiguracja `INPUT_PULLUP` oraz `12-bit` ADC, obróbka osi (`processAxis`) i odczyt stanu przycisku |
| `radio.*` | Inicjalizacja Wi-Fi STA, ustawienie mocy `8.5 dBm`, dodanie odbiorcy (Peer) i obsługa callbacku `onDataSent` |

---

## Algorytmy działania

### Główna pętla nadajnika

```mermaid
flowchart TD
    Start([Start programu]) --> InitSerial["Serial.begin(115200)"]
    InitSerial --> JoyBegin["joystick.begin()<br/>- PIN_SW jako INPUT_PULLUP<br/>- rozdzielczość ADC = 12 bitów"]
    JoyBegin --> RadioBegin["radio.begin()<br/>- tryb WiFi STA, moc 8.5 dBm"]
    
    RadioBegin --> EspInit{"esp_now_init() == OK?"}
    EspInit -- Nie --> ErrInit["Serial: 'ESP-NOW init error'<br/>zwróć false"] --> LoopStart
    EspInit -- Tak --> RegCb["Rejestracja callbacku onDataSent()<br/>Konfiguracja i dodanie odbiorcy (Peer)"]
    
    RegCb --> PeerOk{"esp_now_add_peer() == OK?"}
    PeerOk -- Nie --> ErrPeer["Serial: 'Failed to add receiver'<br/>zwróć false"] --> LoopStart
    PeerOk -- Tak --> Ready["Serial: 'ESP-NOW transmitter ready!'<br/>zwróć true"] --> LoopStart

    subgraph Pętla główna [loop]
        LoopStart([Początek loop]) --> ReadJoy["joystick.read()<br/>- odczyt rawX, rawY (ADC)<br/>- przeliczenie osi przez processAxis()<br/>- odczyt przycisku (!digitalRead)"]
        ReadJoy --> SendRadio["radio.send(data)<br/>wysłanie struktury ControlerData przez ESP-NOW"]
        SendRadio --> PrintSerial["Serial.printf(...)<br/>wypisanie danych na monitor portu"]
        PrintSerial --> Delay["delay(20 ms)"]
        Delay --> LoopStart
    end

    SendRadio -. "Asynchronicznie po wysłaniu" .-> Callback(["Callback: Radio::onDataSent()"])
    Callback --> CheckStatus{"status == ESP_NOW_SEND_SUCCESS?"}
    CheckStatus -- Tak --> PrintOK["Serial.println('OK')"]
    CheckStatus -- Nie --> PrintErr["Serial.println('ERROR')"]
```

### Przetwarzanie osi analogowej (`Joystick::processAxis`)

```mermaid
flowchart TD
    Start([Start: processAxis rawVal, center]) --> CheckDeadzone{"|rawVal - center| <= DEADZONE (80)?"}
    CheckDeadzone -- Tak --> RetZero(["Zwróć 0"])
    CheckDeadzone -- Nie --> CheckSide{"rawVal < center?"}
    
    CheckSide -- Tak --> MapNeg["Przeskaluj zakres:<br/>(0 .. center - DEADZONE) -> (-100 .. 0)<br/>Ogranicz przez constrain(-100, 0)"]
    MapNeg --> RetNeg(["Zwróć wynik ujemny"])
    
    CheckSide -- Nie --> MapPos["Przeskaluj zakres:<br/>(center + DEADZONE .. 4095) -> (0 .. 100)<br/>Ogranicz przez constrain(0, 100)"]
    MapPos --> RetPos(["Zwróć wynik dodatni"])
```

---

## Rozwiązywanie problemów (Troubleshooting)

* **Callback `onDataSent` cały czas wypisuje `ERROR`:**  
  Upewnij się, że robot jest włączony i znajduje się w zasięgu, a tablica `Config::RECEIVER_MAC` w kontrolerze dokładnie zgadza się z adresem MAC płytki ESP32 w robocie.
* **Brak jakichkolwiek logów w Serial Monitorze po USB-C:**  
  W PlatformIO dla ESP32-C3 Super Mini dopisz do `platformio.ini` flagi `-D ARDUINO_USB_MODE=1` oraz `-D ARDUINO_USB_CDC_ON_BOOT=1` (w Arduino IDE włącz opcję *USB CDC On Boot: Enabled*).
* **Robot sam lekko jedzie lub obraca się przy puszczonym joysticku:**  
  Należy ponownie zmierzyć spoczynkową wartość ADC i skorygować `CENTER_X` / `CENTER_Y` lub zwiększyć `DEADZONE` w `config.h`.
* **Przycisk (`SW`) nie reaguje lub jest stale wciśnięty:**  
  Sprawdź, czy fizyczny przewód podpięty jest pod ten sam pin (`GPIO 2` vs `GPIO 3`), który ustawiono w `Config::PIN_SW` w pliku `config.h`.
