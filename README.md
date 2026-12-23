# Skulpt fickeditor

Patcheditor för Modal Skulpt i mobilen, med ljudpreview. Fungerar offline och kan skicka patchar till synthen via USB i Chrome på Android. Fristående projekt utan koppling till Modal Electronics.

## Lägga ut sidan

Settings → Pages → Deploy from a branch → `main`, `/ (root)` → Save.

## Patchformatet

Uppmätt mot en Skulpt med `matning.html`. Rå 7-bitarsdata, ingen kontrollsumma, 90 byte.

| Byte | Innehåll |
|---|---|
| 0–5 | `F0 00 21 07 78 02` |
| 6, 7 | Bank (0–7) och plats (0–15) |
| 8–62 | Reglagen, se tabellen `CC` i `index.html` (byte → MIDI CC) |
| 19, 60, 63, 64 | Okända |
| 65–88 | Åtta modplatser: källa, mål, djup (tom = 127 127 63) |
| 89 | `F7` |

Patchnamnet skickas separat: `F0 00 21 07 78 03 <nummer> <längd> <ascii> F7`.
Modplatsernas CC: källa 101–108, mål 109–116, djup 88–95.

CC-listan kommer från [pencilresearch/midi](https://github.com/pencilresearch/midi) (CC BY-SA 4.0).
