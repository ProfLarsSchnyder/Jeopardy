# Jeopardy Creator

Ein schlichter Jeopardy Creator für den Unterricht. Keine Installation und keine KI-API erforderlich.

## GitHub Pages aktivieren

1. Im Repository **Settings → Pages** öffnen.
2. Unter Build and deployment **Deploy from a branch** wählen.
3. Branch **main**, Ordner **/(root)**, dann **Save**.
4. Sobald GitHub Pages bereit ist: https://proflarsschnyder.github.io/Jeopardy/

## Bedienung

- **Lehrermodus:** Spiele erstellen, importieren, bearbeiten und verwalten. Spielfarbe und optionale Regeln werden pro Spiel gespeichert.
- **Spielmodus:** Direkt bedienbares Spielfeld für den Beamer im selben Fenster. Lösungen erscheinen erst nach Klick auf Lösung anzeigen. Punkte, Timer, Rückgängig und Rückkehr zum Lehrermodus sind integriert.
- **Spielstart:** Nur Teamanzahl, Teamnamen und Standardantwortzeit einstellen.
- **Spezialfelder:** Alle-Team-Challenges und doppelte Punkte werden im Creator fest auf bestimmten Feldern definiert und erst beim Öffnen sichtbar. Bei Challenges bleibt das ursprünglich auswählende Team am Zug.
- **Medien:** Optionale direkte Bild-, Audio- oder Video-URLs; YouTube-Links werden unterstützt. Medien müssen erreichbar sein und die Einbettung erlauben.
- **Speicherung:** Spiele und Spielstand werden lokal im Browser gespeichert. JSON-Export dient als Backup. Supabase ist noch nicht angeschlossen.

## Import aus ChatGPT

Im Creator unter Importieren → Format / ChatGPT-Prompt den Prompt kopieren und mit dem gewünschten Thema ergänzen. Die Antwort als JSON in das Importfeld einfügen. JSON-Codeblöcke werden ebenfalls erkannt.

```json
{
  "title": "Wirtschaft und Recht",
  "categories": [
    {
      "name": "BWL",
      "questions": [
        {
          "points": 100,
          "question": "Was bedeutet USP?",
          "answer": "Unique Selling Proposition",
          "type": "normal"
        },
        {
          "points": 200,
          "question": "Nennt in 30 Sekunden möglichst viele Marken.",
          "answer": "Das Team mit den meisten gültigen Marken gewinnt.",
          "type": "challenge",
          "seconds": 30
        }
      ]
    }
  ],
  "challenges": [],
  "settings": {
    "teams": 3,
    "timer": 0,
    "theme": "blue",
    "negative": false,
    "turn": "rotate",
    "final": false
  }
}
```

- Erforderlich: Titel, Kategorien, Fragen und Antworten; Punktwerte werden bei Bedarf ergänzt.
- Optional: `type` (normal, challenge, double), `seconds`, `media` (Objekt mit type: image/audio/video und url), `final` (Frage und Antwort), `settings.theme` (blue, purple, green, red, teal, gold).
- 1 bis 10 Kategorien, 1 bis 10 Fragen pro Kategorie, 2 bis 8 Teams.
- Spezialfelder direkt in den Fragen definieren. Keine zufälligen Ersatzfragen beim Spielstart.
- Lehrermodus und Spielmodus sind zwei Bereiche derselben Website, ohne separates Beamerfenster.

## Status

Erster Prototyp. JavaScript-Syntax und zentrale Spiellogik wurden geprüft. Ein vollständiger Browser-/Beamer-Test und die Supabase-Konfiguration stehen noch aus.
