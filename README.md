# Skulpt fickeditor

Patcheditor för Modal Skulpt i mobilen, med ljudpreview. Fungerar offline och kan skicka patchar till synthen via USB i Chrome på Android. Fristående projekt utan koppling till Modal Electronics.

## Få in patchar i synthen

Testat mot en riktig Skulpt från Chrome på dator.

1. Tryck på **Anslut synth** och spela en ton, så hittar appen MIDI-kanalen.
2. Välj en patch och tryck på **Skicka allt**.
3. Håll PRESET på synthen och håll ner tangenten för platsen tills den blinkar.

Synthen sparade inte hela patchar som skickades som SysEx. Därför skickas reglagen som CC, och sparandet görs på synthen.

## Flytta listan mellan enheter

**Patchar → Exportera hela listan** ger en `.syx` med alla patchar och deras namn. Läs in den med **Importera** på den andra enheten. Patchar som redan finns hoppas över, och inget skrivs över. Å, ä och ö i namn blir a och o.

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

Källor: 0 LFO 1, 1 LFO 2, 2 modenvelope, 3 ton, 4 velocity, 5 modhjul, 6 expression, 7 aftertouch.

Mål 0–36: wave 1, wave 2, osc mix, global tune, osc 2 tune, FM, LFO1 rate, LFO2 rate, LFO1 shape, LFO2 shape, LFO1 depth, LFO2 depth, cutoff, reso, morph, FEG depth, FEG A, D, S, R, AEG A, D, S, R, AEG depth, MEG A, D, S, R, distort, delay, (31 okänt), delay time, MEG depth, spread, glide, osc 1 tune. 37 = inget.

CC-listan kommer från [pencilresearch/midi](https://github.com/pencilresearch/midi) (CC BY-SA 4.0).
