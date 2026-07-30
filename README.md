# 🎛️ Soundboard

Eine einzelne, in sich geschlossene Webseite (`index.html`), die als Soundboard
dient. Modernes, simples UI mit vier Sounds:

| # | Sound | Typ | Datei |
|---|-------|-----|-------|
| 1 | **Quizfrage** (Wer wird Millionär – Spannung) | Loop | `sounds/quiz-tension.mp3` |
| 2 | **Fahrstuhlmusik** (Elevator Jazz) | Loop | `sounds/elevator.mp3` |
| 3 | **Wrong Buzzer** (falsche Antwort) | One-Shot | `sounds/wrong-buzzer.mp3` |
| 4 | **Success Buzzer** (richtige Antwort) | One-Shot | `sounds/success.mp3` |

## Nutzung

- **Direkt öffnen:** `index.html` per Doppelklick im Browser öffnen.
- **Oder lokal servieren** (empfohlen):

  ```bash
  python3 -m http.server 8000
  # dann http://localhost:8000 öffnen
  ```

### Bedienung
- **Loop-Sounds** (Quizfrage, Fahrstuhlmusik): Klick startet/stoppt (Toggle),
  aktive Karte leuchtet und zeigt eine Equalizer-Animation.
- **One-Shot-Sounds** (Buzzer): Klick spielt den Sound einmal ab.
- **Tasten 1–4** lösen die vier Karten aus, **Esc** oder **⏹ Stopp** beendet
  alle Loops.
- **Lautstärkeregler** und **Hell/Dunkel-Umschalter** oben rechts.

## Sounds / Lizenz

Alle Audiodateien stammen von **[Mixkit](https://mixkit.co/)** und stehen unter
der kostenlosen [Mixkit-Lizenz](https://mixkit.co/license/) (frei nutzbar, keine
Attributionspflicht):

- Quizfrage – *„Epic Games"* (Mixkit Free Stock Music, Mood: Tension/Dramatic).
  Ein Spannungs-Track im Stil einer Quiz-Sendung – **nicht** die
  urheberrechtlich geschützte Originalmusik von *Wer wird Millionär*.
- Fahrstuhlmusik – *„Fun Jazz"* (Mixkit Free Stock Music, Lounge).
- Wrong Buzzer – *„Game show wrong answer buzz"* (Mixkit Free Sound Effects).
- Success Buzzer – *„Correct answer reward"* (Mixkit Free Sound Effects).

## Eigene Sounds verwenden

Einfach die entsprechende Datei im Ordner `sounds/` durch eine eigene ersetzen
(gleicher Dateiname) – oder in `index.html` im Array `SOUNDS` den Wert `file`
anpassen. Fällt eine Datei aus (z. B. nicht gefunden), erzeugt die Seite als
Fallback automatisch einen passenden Ton per Web Audio API.
