# Przeniesienie Porannej Gazety na GitHub Pages

**Cel:** gazeta pod adresem **https://arfader4.github.io/poranna-gazeta/**, z darmowymi codziennymi
aktualizacjami. Na Netlify każda publikacja kosztowała 15 z 300 miesięcznych kredytów.

Szacowany czas: około 10 minut.

---

## 1. Utwórz repozytorium

1. Wejdź na **https://github.com/new** (konto **Arfader4**).
2. **Repository name:** `poranna-gazeta`
3. **Public.** Darmowe GitHub Pages działają tylko z publicznymi repo. W gazecie są wyłącznie publiczne newsy.
4. **Nie** zaznaczaj README, .gitignore ani licencji.
5. **Create repository**.

## 2. Wrzuć pliki

Wybierz jedną z dwóch opcji.

### Opcja A – przez przeglądarkę (najprościej)

1. Na stronie nowego repo kliknij link **„uploading an existing file”**.
2. Przeciągnij 4 pliki: `index.html`, `news.json`, `README.md`, `MIGRACJA-GITHUB.md`.
3. Na dole wpisz opis zmian, np. `Pierwsza wersja gazety`, i kliknij **Commit changes**.

### Opcja B – przez git w terminalu

W folderze z plikami:

```bash
git init
git add index.html news.json README.md MIGRACJA-GITHUB.md
git commit -m "Pierwsza wersja gazety"
git branch -M main
git remote add origin https://github.com/Arfader4/poranna-gazeta.git
git push -u origin main
```

## 3. Włącz GitHub Pages

1. W repo wejdź w **Settings**, potem w lewym menu **Pages**.
2. **Source:** `Deploy from a branch`
3. **Branch:** `main`, folder `/ (root)`, potem **Save**.
4. Odczekaj 1–2 minuty i odśwież stronę. Na górze pojawi się *„Your site is live at
   https://arfader4.github.io/poranna-gazeta/”*.
5. Otwórz link. Powinna się pokazać gazeta z ostatnim wydaniem z listopada.

## 4. Daj Claude'owi dostęp do repo

Codzienne zadanie będzie co rano zapisywać nowy `news.json` w tym repo (commit i push).
Repo musi być więc widoczne dla Claude:

- jeśli GitHub App Claude ma dostęp do **wybranych** repozytoriów, dodaj tam `poranna-gazeta`
  (GitHub: **Settings → Applications → Installed GitHub Apps → Claude → Configure → Repository access**);
- jeśli ma dostęp do **wszystkich** repozytoriów, nic nie musisz robić.

## 5. Napisz Claude'owi „gotowe”

Claude wtedy:

- sprawdzi, czy strona działa i czy może pushować do repo,
- przepisze zadanie **Poranna Gazeta**: publikacja przez commit `news.json` zamiast przez Netlify, link na GitHub Pages,
- zrobi jedno próbne wydanie.

Potem **włączysz zadanie z powrotem** przełącznikiem **Active** na stronie zadania.

## 6. Sprzątanie (po udanej przeprowadzce)

- Netlify: **app.netlify.com → projekt `poranna-gazeta` → Project configuration → Delete project**.
  Twoje pozostałe strony (shiftonme, winmeup) zostają nietknięte.
- Stary artefakt „Poranna Gazeta” w Claude można usunąć, bo nie jest już aktualizowany.

---

### Dobrze wiedzieć

- GitHub Pages przebudowuje stronę po każdym pushu, zwykle w 1–2 minuty. Jedna aktualizacja dziennie to
  daleko od limitów (miękki limit to około 10 przebudów na godzinę).
- Historia wydań zostaje w historii commitów repo, więc każde stare wydanie da się podejrzeć.
- Zmiana wyglądu to edycja `index.html` i push. Zadanie nie rusza tego pliku.
