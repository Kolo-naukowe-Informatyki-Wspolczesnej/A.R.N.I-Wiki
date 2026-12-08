# Uruchomienie od zera (Quick Start)

Kompletna instrukcja pobrania kodu, kompilacji, parowania bezprzewodowego ESP-NOW oraz uruchomienia gotowego zestawu robota **A.R.N.I** (robot + kontroler).

---

## Wymagania wstępne

* **Edytor i toolchain:** Visual Studio Code z rozszerzeniem **PlatformIO IDE** (lub PlatformIO CLI).
* **Narzędzia warsztatowe:** Multimetr (do weryfikacji napięć przetwornic przed podłączeniem elektroniki).
* **Karta pamięci:** microSD o pojemności do 32 GB (lub partycja sformatowana jako **FAT32**).

!!! danger "Zasada bezpieczeństwa przy wgrywaniu kodu przez USB"
    Przed podłączeniem kabla USB do któregokolwiek z mikrokontrolerów **odłącz zewnętrzne zasilanie z pinu `VIN` / `5V`** (wypnij przewód z szyny WAGO lub wyłącz zasilanie bateryjne). Jednoczesne podanie `5 V` z przetwornicy i z portu USB komputera może uszkodzić port USB lub stabilizator na płytce.

---

## Krok 1: Pobranie repozytoriów

Sklonuj oba repozytoria z kodem do osobnych folderów lokalnych:

```bash
git clone https://github.com/Kolo-naukowe-Informatyki-Wspolczesnej/esp32-robot
git clone https://github.com/Kolo-naukowe-Informatyki-Wspolczesnej/esp-32-robot-controller
```

---

## Krok 2: Wgranie oprogramowania na Robota i odczyt MAC

1. Otwórz folder repozytorium **robota** w VS Code (PlatformIO automatycznie pobierze biblioteki `ESP32Servo` oraz `ESP8266Audio`).
2. Odłącz zasilanie bateryjne z `VIN`, podłącz ESP32 robota przewodem USB i wgraj kod:
   ```bash
   pio run -t upload
   ```
3. **Odczyt adresu MAC odbiornika** *(wymagane przy nowej płytce ESP32)*:  
   Kontroler musi znać sprzętowy adres MAC płytki zamontowanej w robocie. Możesz go odczytać bezpośrednio przez narzędzie `esptool` (np. w terminalu PlatformIO po wgraniu kodu):
   ```bash
   pio pkg exec -p tool-esptoolpy -- esptool.py read_mac
   ```
   Alternatywnie można tymczasowo dopisać w `setup()` robota linijkę `Serial.println(WiFi.macAddress());` i odczytać wynik w Serial Monitorze (`115200 baud`).

   Otrzymany adres w formacie tekstowym (np. `68:25:DD:21:3D:B8`) należy zapisać w formacie bajtowym na potrzeby kolejnego kroku:
   ```cpp
   {0x68, 0x25, 0xDD, 0x21, 0x3D, 0xB8}
   ```

---

## Krok 3: Konfiguracja, kalibracja i wgranie Kontrolera

1. Otwórz folder repozytorium **kontrolera** w VS Code i edytuj plik `include/config.h`:
   * Wpisz adres MAC robota do stałej `Config::RECEIVER_MAC`.
   * Zweryfikuj stałą `Config::PIN_SW` (`GPIO 3` lub `GPIO 2` — zależnie od fizycznego podłączenia przycisku).
2. Odłącz zewnętrzne `5V` z przetwornicy Mini360, podłącz **ESP32-C3 Super Mini** przez USB-C i wgraj kod:
   ```bash
   pio run -t upload
   ```
3. **Kalibracja środka joysticka (opcjonalnie przy nowym module):**  
   Uruchom monitor portu szeregowego (`115200 baud`):
   ```bash
   pio device monitor -b 115200
   ```
   Jeśli przy puszczonej gałce kontroler wysyła niezerowe wartości `Turn` lub `Acc` (inne niż `0%`), zmierz surowe odczyty `analogRead()` w spoczynku i zaktualizuj `CENTER_X`, `CENTER_Y` lub zwiększ `DEADZONE` w `config.h`.

---

## Krok 4: Przygotowanie karty microSD (Audio)

1. Włóż kartę microSD do komputera i sformatuj ją w systemie plików **FAT32**.
   *(Uwaga: karty powyżej 32 GB domyślnie formatowane są jako exFAT — biblioteka `SD.h` w ESP32 obsługuje wyłącznie FAT16/FAT32).*
2. Skopiuj wybrany plik dźwiękowy do głównego katalogu karty i zmień jego nazwę na **`song.mp3`** (lub zmień ścieżkę w `Config::AUDIO_FILE` po stronie robota).
3. Włóż kartę do czytnika SPI w robocie.

---

## Krok 5: Checklista przed pierwszym uruchomieniem na bateriach

Przed podaniem zasilania bateryjnego wykonaj szybką kontrolę:

- [ ] Przetwornica **MP1584EN** (robot) daje stabilne **5,0 V – 5,1 V** (zmierzone multimetrem).
- [ ] Przetwornica **Mini360** (kontroler) daje stabilne **5,0 V** (zmierzone multimetrem).
- [ ] Zworka **`5V Enable` na płytce L298N jest zdjęta**.
- [ ] Kable USB są odłączone, a przewody zasilające `VIN` / `5V` podpięte do szyn WAGO.

### Weryfikacja działania po włączeniu zasilania

1. **Test łączności:** Włącz robota i kontroler. Jeśli kontroler jest podpięty do Serial Monitora, status callbacku powinien zmienić się z `ERROR` na `OK`.
2. **Test napędu:** Delikatnie wychyl joystick w przód/tył (jazda) oraz na boki bez gazu (obrót w miejscu). Jeśli kierunki są odwrócone, skoryguj flagi `REVERSE_ACCELERATE` / `REVERSE_TURN` w `config.h` robota.
3. **Test mechanizmu:** Wciśnij przycisk joysticka (`SW`) — robot powinien się zatrzymać, otworzyć serwo (`0°`) i odtwarzać dźwięk przez `5 s`, po czym zamknąć serwo (`90°`) i odblokować jazdę.
4. **Test Failsafe:** Podczas powolnej jazdy odłącz zasilanie kontrolera — w ciągu maksymalnie `0,5 s` koła robota muszą się całkowicie zatrzymać.