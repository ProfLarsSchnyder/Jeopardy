# Jeopardy Creator

Ein schlichter Jeopardy Creator für den Unterricht. Keine Installation und keine KI-API erforderlich.

## GitHub Pages aktivieren

1. Im Repository **Settings → Pages** öffnen.
2. Unter Build and deployment **Deploy from a branch** wählen.
3. Branch **main**, Ordner **/(root)**, dann **Save**.
4. Sobald GitHub Pages bereit ist: https://proflarsschnyder.github.io/Jeopardy/

## Bedienung

- **Meine Spiele:** Beispielspiel verwenden oder ein Spiel erstellen/importieren.
- **Lehrermodus:** Spielfeld bedienen, Lösungen sehen, Punkte vergeben, Timer und Teamwechsel steuern.
- **Spielansicht öffnen:** Separates Browserfenster für den Beamer. Das Fenster auf den erweiterten Bildschirm ziehen. Beide Fenster müssen im gleichen Browserprofil und auf derselben Website geöffnet sein.
- **Einfaches Spiel:** Spezialfelder, Finale und Timer können ausgeschaltet bleiben.
- **Challenges:** Fest definierte Alle-Team-Felder oder zufällige Felder aus dem Challenge-Pool. Bei einer Challenge bleibt das ursprünglich auswählende Team am Zug.
- **Medien:** Optionale direkte Bild-, Audio- oder Video-URLs; YouTube-Links werden unterstützt. Wiedergabe bei Bedarf direkt im Spiel- oder Lehrermodus starten. Medien müssen erreichbar sein und die Einbettung erlauben.
- **Speicherung:** Spiele und aktueller Spielstand werden lokal im Browser gespeichert. JSON-Export ist als Backup verfügbar. Supabase ist in diesem Prototyp noch nicht angeschlossen; geräteübergreifende Synchronisierung und Login folgen erst mit einem konfigurierten Projekt.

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
    "randomChallenges": 0,
    "negative": false,
    "turn": "rotate",
    "final": false
  }
}
```

- Erforderlich: Titel, Kategorien, Fragen und Antworten; Punktwerte werden bei Bedarf ergänzt.
- Optional: `type` (normal, challenge, double), `seconds`, `media` (Objekt mit type: image/audio/video und url), `challenges` und `final` (Frage und Antwort).
- 1 bis 10 Kategorien, 1 bis 10 Fragen pro Kategorie, 2 bis 8 Teams.
- Bei Zufalls-Challenges wird die ursprüngliche Frage des ausgewählten Feldes für diese Partie ersetzt; der Punktwert des Feldes bleibt erhalten.
- Lehrermodus und Spielansicht verwenden lokale Browser-Synchronisierung, keine Smartphone-Räume. Die Beameransicht blendet Lösungen bis zur Freigabe aus, bietet aber keine Zugriffssicherheit gegen Nutzer mit Zugriff auf den Lehrerbrowser.

## Status

Erster Prototyp. JavaScript-Syntax und zentrale Spiellogik wurden geprüft. Ein vollständiger Browser-/Beamer-Test und die Supabase-Konfiguration stehen noch aus.
