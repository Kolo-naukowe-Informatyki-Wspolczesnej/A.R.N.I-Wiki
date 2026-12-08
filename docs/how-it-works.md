# Jak to działa

System robota **A.R.N.I** składa się z dwóch niezależnych urządzeń opartych na układach ESP32 — **kontrolera (nadajnika)** oraz **robota (odbiornika)** — które komunikują się bezpośrednio między sobą za pomocą protokołu **ESP-NOW** (bez udziału zewnętrznego routera Wi-Fi).

---

## Instrukcja obsługi (Sterowanie)

Robot został zaprogramowany tak, aby sterowanie jednym joystickiem było maksymalnie intuicyjne:

| Akcja operatora                            | Reakcja robota                                                             |
| ------------------------------------------ | -------------------------------------------------------------------------- |
| **Drążek w przód / w tył**                 | Płynna jazda do przodu lub do tyłu z regulacją prędkości (PWM)             |
| **Drążek na boki podczas jazdy**           | Łagodne skręcanie (sterowanie różnicowe z czułością `0.8`)                 |
| **Drążek na boki w miejscu** *(gaz < 10%)* | **Obrót w miejscu (czołgowy)** — koła kręcą się w przeciwnych kierunkach   | 
| **Wciśnięcie drążka (przycisk `SW`)**      | Zatrzymanie napędu, otwarcie serwa (`0°`) i odtworzenie MP3 na **5 s**     |
| **Wyłączenie kontrolera / utrata zasięgu** | **Failsafe:** po `500 ms` bez pakietu silniki automatycznie się zatrzymują |

!!! info "Blokada napędu podczas sekwencji"
    Po wciśnięciu przycisku jazda zostaje zablokowana na czas trwania sekwencji (5 sekund), aby robot bezpiecznie wykonał ruch serwem i odtworzył dźwięk. Ponowne wciśnięcie przycisku w trakcie trwania sekwencji jest ignorowane aż do jej zakończenia.

---

## Przepływ danych w czasie rzeczywistym

Poniższy diagram przedstawia pełną komunikację między operatorem, kontrolerem i robotem — zarówno w trybie normalnej jazdy, jak i podczas wywołania mechanizmu oraz zadziałania zabezpieczenia Failsafe.

```mermaid
sequenceDiagram
    autonumber
    actor U as Operator
    participant K as Kontroler (ESP32-C3)
    participant R as Robot (ESP32)

    loop Co 20 ms (50 Hz)
        U->>K: Wychylenie joysticka
        K->>R: ESP-NOW: ControlerData {steer, throttle, button=false}
        R->>R: Chassis::drive() -> silniki PWM
    end

    U->>K: Wciśnięcie przycisku (SW)
    K->>R: ESP-NOW: ControlerData {..., button=true}
    Note over R: Wykrycie zbocza narastającego + blokada jazdy
   R->>R: robot.stop() + serwo 0° + audio.play("/song.mp3")
    Note over R: Sekwencja trwa 5 sekund (nieblokujące odtwarzanie MP3)
    R->>R: Po 5 s: serwo 90° + audio.stop() + odblokowanie jazdy

    opt Brak pakietu przez > 500 ms
        Note over R: Timeout Failsafe
        R->>R: robot.stop()
    end
```

---

## Wspólny protokół komunikacji (`ControlerData`)

Kontroler co `20 ms` wysyła surową strukturę binarną `ControlerData`. Aby komunikacja działała poprawnie, definicja tej struktury w pliku `config.h` **musi być identyczna** w repozytorium nadajnika i odbiornika:

```cpp
struct ControlerData {
    int16_t steer;     // Skręt: -100% (lewo) .. 0 .. +100% (prawo)
    int16_t throttle;  // Gaz:   -100% (tył)  .. 0 .. +100% (przód)
    bool button;       // Stan przycisku: true = wciśnięty, false = puszczony
};
```

!!! warning "Uwaga przy wymianie ESP32"
    Kontroler wysyła dane na konkretny adres MAC odbiornika (`Config::RECEIVER_MAC` w kodzie nadajnika). Po wymianie płytki ESP32 w robocie należy odczytać jej adres MAC (np. przez `WiFi.macAddress()`) i zaktualizować konfigurację kontrolera.


Odbiornik w przerwaniu `Receiver::onDataRecv()` weryfikuje, czy długość odebranej ramki zgadza się z `sizeof(ControlerData)`, po czym kopiuje dane do pamięci i aktualizuje znacznik czasu `_lastRecvTime`.




