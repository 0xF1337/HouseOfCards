# Spanisch-Deck

Jede Quelldatei wird ein eigener Tab (Liste `DECKS` in `gen_spanish.py`):

| Quelle | Ausgabe | Tab |
|---|---|---|
| `es-vocab.txt` | `spanish-deck.json` | Español (PE–L3) |
| `es-l4.txt` | `spanish-l4-deck.json` | Lección 4 |

Für einen weiteren Tab: Datei anlegen, in `DECKS` in `gen_spanish.py` eintragen
und die Ausgabe mit neuem, festem Schlüssel in `DECKS` in `build.py`.

```
spanisch | deutsch | hinweis
```

Neue Seiten unten an die passende Datei bzw. `# L<n>`-Sektion anhängen, dann:

```bash
python3 vocab/gen_spanish.py   # schreibt spanish-deck.json
mkdir -p public && python3 build.py && cp public/app.js .
```

Nur `app.js` aus `public/` übernehmen; `app.css` und `index.html` im Root sind
von Hand angepasst. Danach in `index.html` die Version an `app.js?v=` hochzählen.

Jede Vokabel wird zu zwei Karteikarten (DE→ES, ES→DE), Tag `L1 · DE→ES` usw.
IDs sind ein Hash aus Lektion + Spanisch + Deutsch: Einfügen verschiebt nichts,
Korrigieren erzeugt eine neue Karte.

Beim nächsten Laden ergänzt die App neue Karten im bestehenden Tab, ohne den
Fortschritt anzufassen. Karten, die aus einer Quelle verschwinden, fliegen raus;
wandert eine Karte in ein anderes Deck, nimmt sie ihren Fortschritt mit. Ein
gelöschter Tab oder eine gelöschte Karte kommt nicht zurück.
