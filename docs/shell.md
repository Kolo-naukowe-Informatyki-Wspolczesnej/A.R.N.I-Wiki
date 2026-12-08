# Skorupa i mechanika (CAD / STL) — Wersja Alpha

Autorska obudowa robota **A.R.N.I** oraz obudowa kontrolera zaprojektowane pod druk 3D.

!!! warning "Wczesna wersja testowa (Alpha — WIP)"
    Modele 3D znajdują się obecnie w fazie **wczesnej alfy** — obudowa nie była jeszcze finalnie testowana pod kątem spasowania wszystkich komponentów, otworów montażowych ani prowadzenia przewodów. Druk na własną odpowiedzialność; wymiary, tolerancje i mocowania mogą ulec zmianie w kolejnych rewizjach.

---

## Pliki modeli 3D (`.stl`)

Pliki znajdują się w repozytorium projektu w folderze `stl/` (kliknięcie pliku na GitHubie otwiera interaktywny podgląd 3D):

| Plik | Element | Przeznaczenie |
| :--- | :--- | :--- |
| [`body.stl`](https://github.com/Kolo-naukowe-Informatyki-Wspolczesnej/A.R.N.I-Shell/blob/main/stl/body.stl) | **Tułów robota** | Główna obudowa mieszcząca podwozie, silniki TT, mostek L298N, ESP32, przetwornicę MP1584EN, czytnik SD oraz wzmacniacz z głośnikiem |
| [`head.stl`](https://github.com/Kolo-naukowe-Informatyki-Wspolczesnej/A.R.N.I-Shell/blob/main/stl/head.stl) | **Głowa robota** | Ruchomy element montowany na osi serwomechanizmu **SG90** |
| [`controller.stl`](https://github.com/Kolo-naukowe-Informatyki-Wspolczesnej/A.R.N.I-Shell/blob/main/stl/controller.stl) | **Obudowa kontrolera** | Obudowa mieszcząca ESP32-C3 SuperMini, gałkę analogową, baterię 9 V oraz przetwornicę Mini360 |

---

## Gotowe modele z sieci (zewnętrzne źródła)

Oprócz autorskich części w projekcie wykorzystano również cztery gotowe modele pobrane z internetu:

| Element | Model i autor (źródło) | Licencja | Zastosowanie w robocie |
| :--- | :--- | :--- | :--- |
| **Uchwyt silników TT** | [TT motor holder Version 2](https://www.thingiverse.com/thing:7332837) — autor: *Arngineering* | CC BY-NC-SA 4.0 | Mocowanie silników napędowych TT do podwozia |
| **Przedłużenie wału silników TT** | [BO motor shaft extender](https://www.printables.com/model/1249933-bo-motor-shaft-extender/related) — autor: *devvrat arya* | CC BY-NC-SA 4.0 | Przedłużenie wału silników TT |
| **Dźwignia sterowa (Control Horn)** | [Small control horn for RC planes](https://www.printables.com/model/227996-small-control-horn-for-rc-planes/files) — autor: *c-arts-modelle* | CC BY-NC-SA 4.0 | Połączenie serwa SG90 (przez popychacz ze spinacza) z głową robota |
| **Ramka dla L298N** | [L298n basic mount](https://www.thingiverse.com/thing:6121113) — autor: *dudufreeride* | CC BY-NC-SA 4.0 | Ramka mocująca L298N, zapewniająca dystans między gorącym mostkiem H a obudową |

---

## Wskazówki montażowe (prototyp)

- **Mocowanie elektroniki i elementów drukowanych 3D:** Ze względu na wczesną fazę prototypu (Alpha) zarówno moduły elektroniczne (przetwornica MP1584EN, złączki WAGO, czytnik SD, głośnik), jak i wszystkie wydrukowane elementy 3D mocowane są obecnie za pomocą **mocnej taśmy dwustronnej** (piankowej lub akrylowej). Pozwala to na szybki demontaż, poprawki oraz kompensuje ewentualne luzy przed zaprojektowaniem docelowych zatrzasków i gniazd na śruby.
- **Lokalizacja koszyków baterii `8xAA`:** Koszyki baterii w robocie zostały odseparowane od głównej elektroniki, co ułatwia wymianę ogniw i chroni płytki przed ewentualnym wyciekiem elektrolitu.
- **Popychacz i montaż mechanizmu głowy (serwo SG90 → RC control horn):** 
    - Dźwignię sterową (*RC control horn*) przykleja się bezpośrednio do wewnętrznej strony głowy (`head.stl`) przy użyciu **kleju cyjanoakrylowego (tzw. Super Glue / Kropelka)**.
    - Popychacz łączący orczyk serwa z dźwignią można wykonać z wyprostowanego **spinacza biurowego** (lub sztywnego drutu stalowego). Otwory w orczyku serwa oraz w wydrukowanym *control hornie* należy delikatnie rozwiercić (np. cienkim wiertłem lub szpikulcem), aby drut wszedł z lekkim oporem. Dla pewnego unieruchomienia końcówki spinacza w gnieździe można je dodatkowo zabezpieczyć kroplą **kleju cyjanoakrylowego**.