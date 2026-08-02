# Blidt eller Brutalt?

En designfokuseret, blank og tilpasningsbar brætspilsmotor for voksne. Appen indeholder ingen færdige lege eller voksent indhold; brugerne opretter selv kort, kategorier, felter og regler.

## Funktioner
- Brætspil med 16–64 felter, terning, spillerbrikker og turstyring
- Felttyper: spin, kort, boks, handling, timeglas, kategori, niveau og bonus
- Kortværksted med tekst, billede-URL, kategori og korttype
- Fælles Action Board
- Spilbibliotek med flere egne spil
- Tema-editor, spilleropsætning og felt-editor
- Import/eksport af alle data som JSON
- Lokal lagring i browseren
- PWA: kan installeres på Android og Windows via browseren
- Offline-cache via service worker

## Kør lokalt
Åbn `docs/index.html` direkte, eller kør en lokal server:

```bash
python -m http.server 8080 --directory docs
```

Gå derefter til `http://localhost:8080`.

## GitHub Pages
1. Upload projektet til et GitHub-repository.
2. Gå til **Settings → Pages**.
3. Vælg **Deploy from a branch**.
4. Vælg `main` og mappen `/docs`.

## Windows og Android
Appen er en PWA. Åbn den publicerede GitHub Pages-adresse i Chrome eller Edge og vælg **Installér app** / **Føj til startskærm**.

## Privatliv
Alle data gemmes lokalt i browserens `localStorage`. Der sendes ingen data til en server.
