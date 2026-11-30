# Robot (Odbiornik)

Moduł odbiorczy robota mobilnego 2WD oparty na mikrokontrolerze ESP32. Odpowiada za bezprzewodowy odbiór komend sterujących (ESP-NOW), obsługę silników napędowych przez mostek H, kontrolę zasilania z zabezpieczeniem Failsafe oraz sterowanie mechanizmem serwa i odtwarzaczem audio MP3.

---

## Lista komponentów

* **Mikrokontroler:** ESP32 (np. NodeMCU-32 / uPesy ESP32 Wroom)
* **Sterownik silników:** Mostek H L298N
* **Napęd:** 2x silnik DC z przekładnią (typu TT) + koła
* **Zasilanie główne:** Koszyk na 8 baterii AA (~12 V) *(koszyk 4xAA jest niewystarczający)*
* **Przetwornica step-down:** MP1584EN (wyregulowana na **4,9 V – 5,0 V**)
* **Rozprowadzenie zasilania:** Złączki WAGO (szyny `+5V`, `+12V` oraz `GND`)
* **Mechanizm wykonawczy:** Serwomechanizm SG90
* **Moduł pamięci:** Czytnik kart microSD (SPI) + karta sformatowana w **FAT32** z plikiem `/song.mp3`
* **System audio:** Wzmacniacz I2S MAX98357A + głośnik (np. 3 W)

---

## Zasilanie i szyny prądowe (WAGO)

W projekcie zasilanie silników (12 V) jest odseparowane od zasilania elektroniki (5 V), aby uniknąć spadków napięcia i restartów ESP32 podczas ruszania oraz odtwarzania dźwięku.

!!! warning "Ważne przed pierwszym uruchomieniem"
    1. **Przetwornica MP1584EN** musi zostać wyregulowana multimetrem na **4,9 V – 5,0 V** przed podłączeniem jakichkolwiek modułów.
    2. **Zworka `5V Enable` na płytce L298N** musi być **zdjęta** — logika L298N zasilana jest z zewnętrznej przetwornicy, a nie z wbudowanego stabilizatora.
    3. **Wgrywanie kodu przez USB:** Na czas programowania lub korzystania z Serial Monitora należy wypiąć przewód z pinu `VIN` (`5V`) w ESP32. Przewód `GND` musi pozostać podłączony.

### Rozkład połączeń zasilania

1. **Linia `+12V` (z koszyka 8xAA):**
   * Przewód dodatni (`+12V`) trafia na zacisk `+12V` w L298N oraz na wejście `IN+` przetwornicy MP1584EN (można spiąć za pomocą złączki WAGO).
2. **Szyna `+5V` (złączka WAGO z wyjścia `OUT+` przetwornicy MP1584EN):**
   * **ESP32** → pin `VIN` (lub `5V`)
   * **L298N** → zacisk `+5V` (zasilanie części logicznej przy zdjętej zworce)
   * **Serwo SG90** → przewód czerwony (środkowy)
   * **Czytnik kart SD** → pin `+5V` *(pin `+3.3V` pozostaje pusty)*
   * **Wzmacniacz MAX98357A** → pin `Vin`
3. **Wspólna masa `GND` (złączki WAGO):**
   * Przewód czarny z koszyka 8xAA
   * `IN-` oraz `OUT-` przetwornicy MP1584EN
   * `GND` z ESP32
   * `GND` z L298N
   * Przewód brązowy z serwa SG90
   * `GND` z czytnika kart SD (wystarczy jeden z dwóch pinów GND)
   * `GND` ze wzmacniacza MAX98357A

!!! info "Dlaczego nie zasilamy ESP32 z L298N?"
    Układ L298N charakteryzuje się dużym spadkiem napięcia (1,8 V – 4,9 V), dlatego silniki wymagają zasilania 7,4 V – 12 V. Zasilanie ESP32 z wbudowanego stabilizatora 78M05 na płytce L298N powoduje restarty przy skokach poboru prądu przez Wi-Fi / ESP-NOW — stąd zastosowanie zewnętrznej przetwornicy MP1584EN.

---

## Połączenia modułów (Pinout)

### Sterownik silników L298N

| Pin L298N | Pin ESP32 | Opis |
| :--- | :--- | :--- |
| `ENA` | `GPIO 25` | Regulacja prędkości (PWM) — kanał A (lewy) |
| `IN1` | `GPIO 26` | Kierunek obrotów — kanał A |
| `IN2` | `GPIO 27` | Kierunek obrotów — kanał A |
| `ENB` | `GPIO 13` | Regulacja prędkości (PWM) — kanał B (prawy) |
| `IN3` | `GPIO 14` | Kierunek obrotów — kanał B |
| `IN4` | `GPIO 12` | Kierunek obrotów — kanał B |
| `GND` | WAGO `GND` | Wspólna masa dla sygnałów sterujących |

**Podłączenie silników do wyjść L298N** *(zachowanie polaryzacji gwarantuje zgodny kierunek jazdy)*:

| Silnik | Przewód czerwony | Przewód czarny |
| :--- | :--- | :--- |
| **Lewy (Kanał A)** | `OUT1` | `OUT2` |
| **Prawy (Kanał B)** | `OUT3` | `OUT4` |

### Serwomechanizm SG90

| Przewód serwa | Miejsce podłączenia | Opis |
| :--- | :--- | :--- |
| **Żółty** (sygnał) | ESP32 `GPIO 32` | Sygnał PWM (przypisany osobny Timer 2) |
| **Czerwony** (środkowy) | WAGO `+5V` | Zasilanie z przetwornicy MP1584EN |
| **Brązowy** | WAGO `GND` | Wspólna masa |

### Czytnik kart microSD (SPI)

Karta pamięci musi być sformatowana w systemie **FAT32**, a plik dźwiękowy umieszczony w katalogu głównym pod nazwą zdefiniowaną w `Config::AUDIO_FILE` (domyślnie `/song.mp3`).

| Pin czytnika SD | Miejsce podłączenia | Opis |
| :--- | :--- | :--- |
| `+5V` | WAGO `+5V` | Zasilanie modułu (wbudowany stabilizator) |
| `+3.3V` | *Nie podłączać* | Pozostawić puste przy zasilaniu z `+5V` |
| `GND` | WAGO `GND` | Wspólna masa |
| `CS` | ESP32 `GPIO 5` | Chip Select |
| `MOSI` | ESP32 `GPIO 23` | Master Out Slave In |
| `SCK` | ESP32 `GPIO 18` | Zegar magistrali SPI |
| `MISO` | ESP32 `GPIO 19` | Master In Slave Out |

### Wzmacniacz audio MAX98357A (I2S)

!!! warning "Uwaga na wyjście głośnikowe"
    Nigdy nie zwieraj ze sobą przewodów głośnika (`+` i `-`) ani nie podłączaj żadnego z nich do masy `GND` — grozi to trwałym uszkodzeniem wzmacniacza.

| Pin MAX98357A | Miejsce podłączenia | Opis |
| :--- | :--- | :--- |
| `Vin` | WAGO `+5V` | Zasilanie wzmacniacza |
| `GND` | WAGO `GND` | Wspólna masa |
| `BCLK` | ESP32 `GPIO 21` | Zegar bitowy I2S |
| `LRC` | ESP32 `GPIO 22` | Wybór kanału (LRCLK) |
| `DIN` | ESP32 `GPIO 17` | Dane audio (często opisany jako `TX2`) |
| `GAIN` | *Nie podłączać* | Domyślne wzmocnienie 9 dB |
| `SD` | *Nie podłączać* | Domyślnie aktywny (miksowanie L+R) |
| `+` / `-` | Głośnik | Złącze śrubowe (czerwony do `+`, czarny do `-`) |

---

## Schemat podłączenia

![Schemat podłączenia robota](assets/schemta_podłączenia_robota.drawio.png)

---

## Oprogramowanie i konfiguracja

Projekt kompilowany jest w środowisku **PlatformIO** (framework Arduino dla platformy `espressif32`, płytka `upesy_wroom`).

### Zależności (`platformio.ini`)
* `madhephaestus/ESP32Servo@^3.2.1` — obsługa serwomechanizmu na wybranym timerze sprzętowym
* `earlephilhower/ESP8266Audio@^2.4.3` — dekodowanie plików MP3 z karty SD przez magistralę I2S

### Kluczowe parametry (`config.h`)
* **Częstotliwość PWM silników:** `5000 Hz`, rozdzielczość `8-bit` (`MIN_PWM = 120` — minimalne wypełnienie potrzebne do ruszenia silników TT)
* **Czułość skrętu:** `STEERING_SENSITIVITY = 0.8`
* **Interwał pętli sterowania:** `20 ms` (50 Hz)
* **Timeout Failsafe:** `500 ms` (brak pakietu zatrzymuje napęd)
* **Czas otwarcia serwa:** `5000 ms` (kąt zamknięcia `0°`, kąt otwarcia `90°`)
* **Głośność audio:** `AUDIO_GAIN = 0.5`

---

## Algorytmy działania

### Główna pętla sterowania i obsługa zdarzeń

```mermaid
flowchart TD
    Start([Start odbiornika]) --> Setup["setup()<br/>- Serial (115200)<br/>- robot.begin() [PWM silników]<br/>- radio.begin() [WiFi STA + ESP-NOW]<br/>- audio.begin() [SD SPI + I2S + MP3]<br/>- mechanism.begin() [Serwo na 0°]"]
    Setup --> LoopStart

    subgraph Pętla główna [loop]
        LoopStart([Początek loop]) --> AudioUpd["audio.update()<br/>Dekodowanie kolejnej ramki MP3<br/>(jeśli gra, a koniec pliku -> stop)"]
        AudioUpd --> CheckTimer{"millis() - lastLoopTime<br/>< 20 ms?"}
        CheckTimer -- Tak --> LoopStart
        CheckTimer -- Nie --> UpdateTimer["lastLoopTime = millis()"]
        
        UpdateTimer --> CheckConn{"radio.isConnected()?<br/>(czas od paczki <= 500 ms)"}
        CheckConn -- Nie --> Failsafe["FAILSAFE: robot.stop()"] --> LoopStart
        CheckConn -- Tak --> GetData["data = radio.getData()"]
        
        GetData --> CheckBtn{"data.button == 1<br/>AND !lastButtonState<br/>AND !mechanism.isActive()?"}
        CheckBtn -- Tak --> TriggerMech["robot.stop()<br/>mechanism.trigger() [Serwo 90°, start 5s]<br/>audio.play('/song.mp3')"] --> SaveBtn
        CheckBtn -- Nie --> SaveBtn["lastButtonState = data.button"]
        
        SaveBtn --> UpdateMech{"mechanism.update()?<br/>(minęło 5000 ms?)"}
        UpdateMech -- Tak --> StopAudio["Serwo -> 0°, _isActive = false<br/>audio.stop()"] --> CheckActive
        UpdateMech -- Nie --> CheckActive{"mechanism.isActive()?"}
        
        CheckActive -- Tak --> LockDrive["robot.stop()<br/>(jazda zablokowana)"] --> PrintLog
        CheckActive -- Nie --> Drive["robot.drive(throttle, steer)"] --> PrintLog
        
        PrintLog["Serial.printf(...)"] --> LoopStart
    end

    RxInt(["Przerwanie WiFi: Receiver::onDataRecv()"]) --> CheckLen{"len == sizeof(ControlerData)?"}
    CheckLen -- Tak --> CopyData["memcpy do _incomingData<br/>_lastRecvTime = millis()"]
    CheckLen -- Nie --> Ignore(["Ignoruj paczkę"])
```

### Algorytm miksowania napędu (`Chassis::drive` + `Motor::setSpeed`)

```mermaid
flowchart TD
    Start([Start: drive throttle, steer]) --> Invert["Uwzględnij flagi odwrócenia osi:<br/>accelerate = REVERSE_ACCELERATE ? -throttle : throttle<br/>turn = REVERSE_TURN ? -steer : steer"]
    Invert --> CheckDead{"abs(accelerate) < 10?"}
    
    CheckDead -- Tak --> Spin["Obrót w miejscu (czołgowy):<br/>leftWheel = turn<br/>rightWheel = -turn"] --> SetMotors
    
    CheckDead -- Nie --> CalcCorr["turnCorrection = turn * 0.8"]
    CalcCorr --> CheckDir{"accelerate > 0?<br/>(jazda do przodu)"}
    
    CheckDir -- Tak --> MixFwd["leftWheel = accelerate + turnCorrection<br/>rightWheel = accelerate - turnCorrection"] --> Norm
    CheckDir -- Nie --> MixBwd["leftWheel = accelerate - turnCorrection<br/>rightWheel = accelerate + turnCorrection"] --> Norm
    
    Norm{"max(|left|, |right|) > 100?"}
    Norm -- Tak --> Scale["Skaluj proporcjonalnie do max 100%:<br/>wheel = (wheel * 100) / maxVal"] --> SetMotors
    Norm -- Nie --> SetMotors
    
    SetMotors["Zapisz _lastLeftSpeed, _lastRightSpeed<br/>Wywołaj Motor::setSpeed() dla obu kół"] --> MotorStart

    subgraph Motor [Motor::setSpeed dla każdego koła]
        MotorStart["Ogranicz speedPct do [-100, 100]"] --> IsZero{"setPct == 0?"}
        IsZero -- Tak --> MStop["IN1=LOW, IN2=LOW, PWM=0"]
        IsZero -- Nie --> MapPWM["pwmVal = map(|setPct|, 1..100 -> 120..255)"]
        MapPWM --> MDir{"setPct > 0?"}
        MDir -- Tak --> MFwd["IN1=HIGH, IN2=LOW<br/>writePWM(pwmVal)"]
        MDir -- Nie --> MBwd["IN1=LOW, IN2=HIGH<br/>writePWM(pwmVal)"]
    end
```

## Struktura kodu (`src/` i `include/`)

| Moduł | Opis odpowiedzialności |
| :--- | :--- |
| `main.cpp` | Pętla główna (20 ms), integracja modułów, obsługa zbocza przycisku |
| `config.h` | Wszystkie piny GPIO, stałe PWM, parametry timingu oraz struktura `ControlerData` |
| `receiver.*` | Inicjalizacja Wi-Fi STA / ESP-NOW, przerwanie odbiorcze i sprawdzanie Failsafe |
| `chassis.*` | Mikser jazdy różnicowej (obrót w miejscu, korekcja skrętu, skalowanie do 100%) |
| `motor.*` | Niskopoziomowe sterowanie kanałem PWM (LEDC) i kierunkiem na L298N |
| `servo_mechanism.*` | Nieblokująca obsługa serwa SG90 (otwarcie na 5 s i powrót) |
| `audio_player.*` | Inicjalizacja karty SD (SPI) oraz asynchroniczne dekodowanie MP3 po I2S |


## Protokół ESP-NOW

Robot oczekuje ramek binarnych zgodnych ze strukturą `ControlerData` (musi być identyczna po stronie nadajnika i odbiornika):

```cpp
struct ControlerData {
    int16_t steer;     // Skręt: od -100 do 100 [%]
    int16_t throttle;  // Gaz:   od -100 do 100 [%]
    bool button;       // Wyzwalacz mechanizmu (true = wciśnięty)
};
```
!!! warning "Uwaga przy wymianie ESP32"
    Kontroler wysyła dane na konkretny adres MAC odbiornika (Config::RECEIVER_MAC w kodzie nadajnika). Po wymianie płytki ESP32 w robocie należy odczytać jej adres MAC (np. przez WiFi.macAddress()) i zaktualizować konfigurację kontrolera.

## Rozwiązywanie problemów (Troubleshooting)

* **ESP32 resetuje się przy próbie ruszenia lub włączenia dźwięku:**  
  Sprawdź napięcie baterii (rozładowane ogniwa AA) oraz ustawienie przetwornicy MP1584EN (powinna dawać stabilne 4,9–5,0 V). Upewnij się, że zworka `5V Enable` na L298N jest zdjęta.
* **Robot nie reaguje na kontroler (silniki stoją):**  
  Sprawdź, czy adres MAC odbiornika w kodzie kontrolera jest poprawny. Jeśli robot nie otrzyma pakietu przez `500 ms`, aktywuje się Failsafe i zatrzymuje silniki.
* **Brak dźwięku z głośnika:**  
  Upewnij się, że karta microSD jest sformatowana w **FAT32**, a plik nazywa się dokładnie `/song.mp3`. Zweryfikuj komunikaty na Serial Monitorze (`115200 baud`).
* **Silniki kręcą się w złym kierunku lub skręt jest odwrócony:**  
  Zamiast przepinać przewody można szybko skorygować kierunek flagami `REVERSE_ACCELERATE` oraz `REVERSE_TURN` w pliku `config.h`.