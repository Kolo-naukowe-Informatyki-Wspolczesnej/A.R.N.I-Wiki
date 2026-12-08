# A.R.N.I — Dokumentacja projektu

Centralna dokumentacja oraz wizytówka projektu mobilnego robota 2WD **A.R.N.I** (ESP32 + ESP-NOW), realizowanego przez **Koło Naukowe Informatyki Współczesnej Collegium Witelona**.

**[Otwórz dokumentację online (GitHub Pages)](https://kolo-naukowe-informatyki-wspolczesnej.github.io/A.R.N.I-Wiki/)**

---

## Struktura repozytorium

```text
├── .github/workflows/docs.yml   # Automatyczne budowanie i publikacja na GitHub Pages
├── docs/                        # Treść dokumentacji w plikach Markdown (.md)
│   ├── assets/                  # Zdjęcia, schematy połączeń oraz logo koła
│   ├── index.md                 # Strona główna (wizytówka)
│   ├── how-it-works.md          # Opis działania, sterowanie i diagram sekwencji
│   ├── quickstart.md            # Instrukcja uruchomienia od zera
│   ├── bom.md                   # Lista części i materiałów
│   ├── robot.md                 # Dokumentacja robota A.R.N.I (odbiornika)
│   ├── controller.md            # Dokumentacja kontrolera (nadajnika)
│   └── shell.md                 # Dokumentacja obudowy i druku 3D (Alpha)
├── mkdocs.yml                   # Konfiguracja MkDocs Material, motywu i nawigacji
└── requirements.txt             # Zależności Pythona (mkdocs-material, mkdocs-glightbox)
```

---

## Jak edytować dokumentację?

1. **Szybkie poprawki tekstu:** Możesz edytować dowolny plik w folderze `docs/` bezpośrednio w przeglądarce na GitHubie (ikona ołówka) i zatwierdzić zmianę na branch `main`.
2. **Dodawanie nowej podstrony:** Utwórz nowy plik `.md` w folderze `docs/` oraz dopisz go w sekcji `nav:` w pliku `mkdocs.yml`.
3. **Dodawanie zdjęć i schematów:** Wgraj grafikę do `docs/assets/` (używaj małych liter bez spacji i polskich znaków, np. `schemat_robota.png`) i podlinkuj ją w Markdownie jako `![Opis](assets/nazwa_pliku.png)`.

### Automatyczna publikacja
Każdy `push` (lub zatwierdzony commit) na branch `main` automatycznie uruchamia workflow w **GitHub Actions**, który buduje stronę i publikuje ją na branchu `gh-pages`. Zmiany są widoczne online po ok. **1 minucie**.

---

## Podgląd lokalny (na własnym komputerze)

Przed wysłaniem większych zmian warto sprawdzić wygląd strony lokalnie z włączonym odświeżaniem na żywo:

1. Sklonuj repozytorium i wejdź do folderu:
   ```bash
   git clone [https://github.com/Kolo-naukowe-Informatyki-Wspolczesnej/A.R.N.I-Wiki.git](https://github.com/Kolo-naukowe-Informatyki-Wspolczesnej/A.R.N.I-Wiki.git)
   cd A.R.N.I-Wiki
   ```

2. Utwórz i aktywuj wirtualne środowisko Pythona:

   * **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .venv\Scripts\Activate.ps1
     ```
   * **Linux / macOS:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. Zainstaluj wymagane paczki z `requirements.txt`:
   ```bash
   pip install -r requirements.txt
   ```

4. Uruchom lokalny serwer podglądu:
   ```bash
   mkdocs serve
   ```
   Strona będzie dostępna w przeglądarce pod adresem **`http://127.0.0.1:8000`** i odświeży się automatycznie po każdym zapisaniu pliku.