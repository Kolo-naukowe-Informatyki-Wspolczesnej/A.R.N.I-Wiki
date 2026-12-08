---
hide:
  - navigation
  - toc
---

![Logo Koła Naukowego Informatyki Współczesnej](assets/logo.svg){ width="155" align="right" }

# A.R.N.I

**Zdalnie sterowany robot mobilny 2WD oparty na platformie ESP32 i protokole ESP-NOW**, wyposażony w bezprzewodowy kontroler analogowy, układ wykonawczy na serwomechanizmie oraz system odtwarzania dźwięku MP3 z karty SD.

Projekt realizowany przez **Koło Naukowe Informatyki Współczesnej Collegium Witelona**.

[Jak to działa](how-it-works.md){ .md-button .md-button--primary }
[GitHub Koła Naukowego](https://github.com/Kolo-naukowe-Informatyki-Wspolczesnej){ .md-button }

<!-- ![Widok ogólny robota](assets/robot-hero.jpg) -->

---

## Architektura systemu

Projekt podzielony jest na trzy niezależne moduły (osobne repozytoria), spięte wspólną specyfikacją komunikacji i wymiarów montażowych.

<div class="grid cards" markdown>

-   **Robot (Odbiornik)**

    ---

    Napęd różnicowy 2WD sterowany sygnałem PWM, system bezpieczeństwa Failsafe (500 ms), sekwencja otwierania serwa (5 s) oraz dekoder audio MP3 (I2S + karta SD).

    [Dokumentacja modułu](robot.md) | [Repozytorium kodu](https://github.com/Kolo-naukowe-Informatyki-Wspolczesnej/A.R.N.I-Body)

-   **Kontroler (Nadajnik)**

    ---

    Bezprzewodowy nadajnik na ESP32 z dwuosiowym joystickiem analogowym (12-bit ADC, martwa strefa, skalowanie procentowe) komunikujący się przez ESP-NOW.

    [Dokumentacja modułu](controller.md) | [Repozytorium kodu](https://github.com/Kolo-naukowe-Informatyki-Wspolczesnej/A.R.N.I-Controller)

-   **Skorupa i mechanika (CAD / STL) — Alpha**

    ---

    Autorska obudowa (wczesna wersja testowa Alpha) zaprojektowana pod druk 3D (`body.stl`, `head.stl`, `controller.stl`), uwzględniająca montaż napędu, głośnika oraz dostęp serwisowy do elektroniki. Linki do reszty plików znajdują się w `Dokumentacji montażu`

    [Dokumentacja montażu](shell.md) | [Pliki CAD / STL](https://github.com/Kolo-naukowe-Informatyki-Wspolczesnej/A.R.N.I-Shell)

</div>

---

## Najważniejsze parametry

| Element                       | Rozwiązanie techniczne                                                |
| ----------------------------- | --------------------------------------------------------------------- |
| **Mikrokontroler**            | ESP32 (odbiornik) oraz ESP32-C3 SuperMini (nadajnik)                  |
| **Komunikacja bezprzewodowa** | ESP-NOW, interwał pętli sterowania 20 ms (50 Hz)                      |
| **Bezpieczeństwo**            | Automatyczny stop silników po utracie sygnału powyżej 500 ms          |
| **Napęd**                     | 2 silniki DC TT (sterowanie różnicowe PWM 1 kHz, 8-bit, mostek L298N) |
| **Mechanizm dodatkowy**       | Serwomechanizm SG90 wyzwalany zboczem przycisku (cykl 5 s)            |
| **System audio**              | Wzmacniacz MAX98357A (I2S) + karta microSD (SPI), pliki MP3           |

