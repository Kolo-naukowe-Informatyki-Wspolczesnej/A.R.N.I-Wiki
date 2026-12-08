# Lista części i materiałów (BOM)

Poniższe zestawienie przedstawia komplet komponentów wykorzystanych w prototypie robota **A.R.N.I** oraz jego kontrolera.

!!! info "Elastyczność doboru komponentów"
    Podane modele modułów i zasilania są sprawdzoną w praktyce konfiguracją bazową, **nie są jednak sztywno narzucone**. Poszczególne elementy można zastąpić odpowiednikami o zbliżonych parametrach (np. inne warianty płytek ESP32, zamienne przetwornice step-down o odpowiedniej wydajności prądowej czy pakiety Li-Ion 2S/3S zamiast baterii AA).

!!! warning "Wymagania warsztatowe — dużo lutowania"
    Złożenie całego układu wymaga **sporej ilości lutowania** (przewody do silników TT, włączniki kołyskowe na liniach zasilania, szeregowe połączenie koszyków baterii, dolutowanie przewodów do przetwornic Mini360 / MP1584EN oraz listew goldpin). Niezbędna będzie lutownica, cyna z topnikiem oraz koszulki termokurczliwe do izolacji połączeń.

---

## Robot (Odbiornik)

| Komponent | Ilość | Uwagi / rola w układzie |
| :--- | :---: | :--- |
| Moduł **ESP32** (np. NodeMCU-32 / uPesy Wroom) | 1 | Jednostka sterująca robota i odbiornik ESP-NOW |
| Sterownik silników **L298N** | 1 | Podwójny mostek H do napędu silników |
| Silnik DC z przekładnią (typu TT) + koło | 2 | Napęd różnicowy 2WD |
| Przetwornica step-down **MP1584EN** | 1 | Obniża ~12 V na stabilne **5,0–5,1 V** dla elektroniki |
| Serwomechanizm **SG90** | 1 | Napęd mechanizmu otwieranego na 5 s |
| Czytnik kart **microSD (SPI)** | 1 | Odczyt plików audio |
| Karta **microSD** (sformatowana w FAT32) | 1 | Zalecana pojemność do 32 GB (plik `/song.mp3`) |
| Wzmacniacz audio I2S **MAX98357A** | 1 | Cyfrowy wzmacniacz klasy D |
| Głośnik (np. 3 W, 4 Ω lub 8 Ω) | 1 | Podłączany do złącza śrubowego MAX98357A |
| Koszyk baterii **6xAA** + koszyk **2xAA** *(lub gotowy 8xAA)* | 1 kpl. | Połączone szeregowo w celu uzyskania ~12 V |
| Baterie lub akumulatorki **AA** | 8 | Główne źródło zasilania robota |
| Włącznik kołyskowy | 1 | Główny wyłącznik zasilania robota |

---

## Kontroler (Nadajnik)

| Komponent | Ilość | Uwagi / rola w układzie |
| :--- | :---: | :--- |
| Moduł **ESP32-C3 Super Mini** | 1 | Mikrokontroler nadajnika ESP-NOW |
| Joystick analogowy z przyciskiem (np. KY-023) | 1 | Dwie osie analogowe (`VRX`, `VRY`) + przycisk (`SW`) |
| Przetwornica step-down **Mini360** | 1 | Obniża napięcie baterii 9 V do **5,0 V** |
| Klips / złącze baterii 9 V (z przewodami) | 1 | Wyprowadzenie zasilania z baterii |
| Bateria **9 V** (6F22 / 6LR61) | 1 | Zasilanie kontrolera |
| Włącznik kołyskowy | 1 | Wyłącznik zasilania kontrolera |

---

## Przewody, złączki i materiały montażowe

| Materiał | Ilość | Zastosowanie |
| :--- | :---: | :--- |
| Przewody linkowe **AWG 20 – AWG 26** | zapas | Grubsze (`AWG 20–22`) do linii zasilania i silników, cieńsze (`AWG 24–26`) do sygnałów GPIO |
| Złączki instalacyjne **WAGO** (np. 3- i 5-torowe) | dużo (kilkanaście szt.) | Szybkie i bezlutowe rozprowadzenie szyn `+12V`, `+5V` oraz wspólnej masy `GND` |
| Przewody połączeniowe DuPont (żeńsko-żeńskie / żeńsko-męskie) | komplet | Wpinanie modułów z listwami goldpin |
| **Kondensatory ceramiczne 100 nF** | 2 | Przylutowane bezpośrednio między blaszki silników TT w celu tłumienia zakłóceń (EMI) |
| **Kondensator elektrolityczny 470–1000 µF / 25 V** | 1 *(opcjonalnie)* | Wpięty na szynę `+5V` / `GND` jako bufor przeciwko nagłym spadkom napięcia przy starcie silników lub audio |
| **Mocna taśma dwustronna (piankowa / akrylowa)** | 1 rolka | Pewne mocowanie modułów (ESP32, L298N, przetwornice, WAGO, głośnik) wewnątrz obudowy na wypadek luzów lub drgań |
| Cyna, kalafonia/topnik, koszulki termokurczliwe | zapas | Lutowanie włączników, przetwornic, silników i zabezpieczenie styków |

---

## Rozwiązania zastosowane przy zasilaniu (wskazówki montażowe)

* **Zasilanie robota (~12 V z dwóch koszyków):** Ze względu na trudną dostępność pojedynczego koszyka `8xAA`, połączono szeregowo koszyk **`6xAA`** oraz **`2xAA`**. Bezpośrednio w szereg między oba koszyki wlutowano **włącznik kołyskowy**, co pozwala wygodnie odcinać całe zasilanie jednym przełącznikiem na obudowie.
* **Zasilanie kontrolera (9 V → Mini360):** Klips zasilający baterii 9 V został przylutowany bezpośrednio do wejścia przetwornicy **Mini360**, a na przewodzie dodatnim pomiędzy klipsem a przetwornicą wlutowano **włącznik kołyskowy**.
* **Szyny WAGO:** Zastosowanie złączek WAGO zamiast skręcania czy lutowania wszystkich mas i linii `5 V` „na sztywno” znacznie ułatwia serwisowanie i wymianę pojedynczego modułu w razie awarii.
* * **Odkłócanie i stabilizacja zasilania:** Na zaciskach obu silników TT dolutowano kondensatory ceramiczne `100 nF` (tłumienie iskrzenia szczotek), a na szynie `+5V` można dodatkowo wpiąć kondensator elektrolityczny `25 V`, aby wyeliminować resety ESP32 podczas jednoczesnego ruchu i odtwarzania dźwięku.
