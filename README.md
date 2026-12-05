# Poranna Gazeta

Codzienna, interaktywna gazeta w stylu „centrum dowodzenia” (ciemny motyw). Codziennie rano zbiera:
newsy z Bielska-Białej i okolic, z Polski i ze świata, z gospodarki, technologii, nauki i Hacker News,
do tego pogodę dla Bystrej/Bielska i utrudnienia na drogach (z mapką alertów).

## Pliki

| Plik | Co to jest | Kto zmienia |
|---|---|---|
| `index.html` | Szablon strony: wygląd, mapka, wykres pogody, filtry. Wszystko w jednym pliku. | Tylko przy zmianach wyglądu |
| `news.json` | Dane dzisiejszego wydania | Codzienne zadanie zaplanowane, co rano od nowa |
| `README.md` | Ten opis | – |
| `MIGRACJA-GITHUB.md` | Instrukcja przeniesienia na GitHub Pages | – |

Strona przy starcie wczytuje `news.json` z tego samego folderu. Szablon i dane są rozdzielone, więc
codzienna aktualizacja to podmiana jednego małego pliku.

## Codzienne zadanie

- Nazwa w Claude: **Poranna Gazeta**, codziennie o **6:46** (wydanie gotowe około 7:00), model Sonnet 5.5.
- Kroki: zbiera dane (WebSearch + WebFetch), zapisuje `news.json`, publikuje i wysyła krótkie podsumowanie z linkiem.
- Źródła:
  - pogoda: Open-Meteo API (Bystra 49.77 / 19.07, Skrzyczne 49.68 / 19.03), ostrzeżenia z IMGW
  - lokalne: bielsko.info, bielsko.biala.pl/aktualnosci, kronikabeskidzka.pl, bielskiedrogi.pl
  - kraj, świat i gospodarka: PAP, TVN24, money.pl
  - Hacker News: `hn.algolia.com/api/v1/search?tags=front_page`
- **Stan na 5.12.2026: zadanie jest WYŁĄCZONE.** Darmowy plan Netlify (300 kredytów miesięcznie, 15 kredytów za
  publikację) wyczerpał się w połowie listopada. Gazeta przenosi się na GitHub Pages, gdzie publikacje są darmowe
  (patrz `MIGRACJA-GITHUB.md`).

## Struktura `news.json`

```jsonc
{
  "edition": "RRRR-MM-DD",
  "generated": "2026-11-08T07:00:00+01:00",
  "demo": false,
  "summary": ["3–5 zdań podsumowania dnia"],
  "weather": {
    "place": "Bystra / Bielsko-Biała",
    "now": { "temp": 4, "feels": 1, "desc": "Zachmurzenie duże", "icon": "sun|partly|cloud|rain|snow|storm|fog" },
    "max": 9, "min": 2, "wind": "SW 15 km/h", "precip": "20%",
    "hourly": [ { "h": "06", "t": 2, "p": 0 } ],        // co 2 h, 06–22, p = opad w mm
    "mountains": "Skrzyczne: …",
    "warnings": [ { "level": 1, "text": "…" } ],
    "tip": "Jedna praktyczna rada na dziś"
  },
  "roads": {
    "status": "ok|uwaga|utrudnienia",
    "summary": "Zaczyna się od trasy Bystra → Bielsko (DW942)",
    "alerts": [ { "place": "KLUCZ", "road": "S1", "severity": "high|mid|low",
                  "title": "…", "detail": "…", "source": "…", "url": "" } ]
  },
  "sections": [
    { "id": "bielsko", "name": "Bielsko-Biała i okolice", "items": [
      { "title": "…", "lead": "1–2 zdania", "body": "2–4 zdania", "why": "Dla Ciebie: …",
        "important": true, "meta": "▲ 512 · 230 komentarzy (tylko HN)",
        "sources": [ { "name": "…", "url": "…" } ] }
    ] }
    // kolejne sekcje: polska, swiat, gospodarka, technologia, nauka, hackernews
  ]
}
```

**Klucze `place` (pinezki na mapce):** bielsko, centrum, czechowice, skoczow, kety, bystra, buczkowice, szczyrk,
lodygowice, zywiec, wilkowice, jaworze, s1-north, s1-mikuszowice, s1-south, s52-west, dk52-east, dw942.
Alert z innym kluczem (albo z `""`) pojawi się tylko na liście, bez pinezki.

## Zmiany wyglądu

Edytuj tylko `index.html`. Kolory są w zmiennych CSS na początku pliku (`--cyan`, `--amber`, `--red`…),
a współrzędne miejscowości mapki w obiekcie `P` w skrypcie (viewBox 400×300).
Lokalny podgląd: `python -m http.server` w folderze projektu, potem `http://localhost:8000`.
Otwarcie pliku bezpośrednio (`file://`) nie wczyta `news.json`.
