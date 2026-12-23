# Skulpt fickeditor

Patcheditor för Modal Skulpt i mobilen, med ljudpreview. Fungerar offline och kan skicka patchar till synthen via USB i Chrome på Android. Fristående projekt utan koppling till Modal Electronics.

## Lägga ut sidan

Settings → Pages → Deploy from a branch → `main`, `/ (root)` → Save.

## Patchformatet

Härlett ur en enda fil och synthens CC-lista, inte bekräftat mot hårdvara.

| Byte | Innehåll |
|---|---|
| 0–6 | `F0 00 21 07 78 02 00` |
| 7–9 | Okänt |
| 10–55 | Parametrar, byte = CC-nummer − 2 (36, 39 och 40 okända) |
| 56–64 | Osäkert, troligen arpeggio med mera |
| 65–88 | Åtta modplatser: källa, mål, djup (tom = 127 127 63) |
| 89 | `F7` |

CC-listan kommer från [pencilresearch/midi](https://github.com/pencilresearch/midi) (CC BY-SA 4.0).
