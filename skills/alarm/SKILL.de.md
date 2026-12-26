---
name: alarm
description: Stellt Wecker über deine Uhr-App. Versteht Uhrzeiten („stell einen Wecker auf 7 Uhr“), Beschriftungen („Fitness-Wecker um halb sechs“) und Wiederholungen („weck mich werktags um 6:30“). Öffnet die Uhr-App zum Ändern oder Anzeigen von Weckern.
license: MIT
metadata:
  ari:
    id: dev.heyari.alarm
    version: "0.1.5"
    display_name: "Wecker"
    starter: "welche wecker habe ich"
    author: Ari core team
    homepage: https://github.com/ari-digital-assistant/ari-skills
    engine: ">=0.3"
    capabilities: [alarm]
    languages: [en, it, de]
    specificity: high
    matching:
      patterns:
        - regex: "\\b(stell|stelle|setz|setze|erstell|erstelle|füg|füge)\\b.*\\bwecker\\b"
          weight: 0.95
        - regex: "\\bweck(e)? mich\\b.*\\b(um|auf)\\b"
          weight: 0.9
        - regex: "\\bwecker\\b.*\\b(auf|für|um)\\b"
          weight: 0.85
        - regex: "\\b(lösch|lösche|entfern|entferne|schalt|schalte|stopp|stoppe|deaktivier|deaktiviere|abschalten)\\b.*\\bwecker\\b"
          weight: 0.9
        - regex: "\\bwelche wecker\\b|\\bmeine wecker\\b|\\bwecker anzeigen\\b"
          weight: 0.9
      custom_score: false
    suggest:
      - "stell einen wecker"
      - "stell einen wecker auf {time}"
      - "stell einen wecker für morgen auf {time}"
      - "weck mich um {time}"
      - "weck mich morgen um {time}"
    examples:
      - text: "stell einen wecker auf {time}"
        weight: 0.95
      - text: "stell einen wecker für {time}"
        weight: 0.95
      - text: "stell einen wecker auf {time} werktags"
        weight: 0.95
      - text: "stell einen wecker auf {time} am samstag"
        weight: 0.95
      - text: "stell einen wecker auf {time} am wochenende"
        weight: 0.95
      - text: "mach einen wecker für {time}"
        weight: 0.9
      - text: "erstelle einen wecker um {time}"
        weight: 0.95
      - text: "stell einen {label} wecker auf {time}"
        weight: 0.95
      - text: "{label} wecker um {time}"
        weight: 0.95
      - text: "weck mich um {time}"
        weight: 0.95
      - text: "weck mich morgen um {time}"
        weight: 0.95
      - text: "kannst du mich um {time} wecken"
        weight: 0.95
      - text: "weck mich jeden tag um {time}"
        weight: 0.9
      - text: "stell einen täglichen wecker auf {time}"
        weight: 0.95
      - text: "wecker um {time} bitte"
        weight: 0.95
      - text: "schalt meinen wecker aus"
        weight: 0.95
      - text: "lösch den wecker für {time}"
        weight: 0.95
      - text: "welche wecker habe ich"
        weight: 0.95
      - text: "zeig meine wecker"
        weight: 0.95
      - text: "stell einen wecker auf 7 uhr"
        weight: 0.85
      - text: "stell einen wecker auf 6:30 jeden werktag"
        weight: 0.95
      - text: "weck mich um halb sieben"
        weight: 0.95
      - text: "fitness wecker um 5:45"
        weight: 0.85
      - text: "lösch meinen wecker"
        weight: 0.95
    wasm:
      module: skill.wasm
      memory_limit_mb: 4
---

# Wecker

Stellt Gerätewecker, indem die Uhr-App des Systems aufgerufen wird. Die Uhr-App
kümmert sich um Zeitplanung, Neustarts, Schlummerfunktion und Klingeln.

## Unterstützte Befehle

- `stell einen Wecker auf 7 Uhr` — einmaliger Wecker
- `stell einen Wecker auf 6:30 jeden Werktag` — wiederkehrend
- `weck mich um halb sieben` — natürliche Zeitangabe
- `Fitness-Wecker um 5:45` — benannter Wecker
- `lösch meinen Wecker` / `welche Wecker habe ich` — öffnet die Uhr-App (die
  System-API kann Wecker nicht direkt auflisten oder löschen)

## Hinweise

Die Aktion `alarm` ist plattformneutral: Der Skill gibt *was* zu tun ist aus,
jedes Frontend entscheidet *wie*. Auf Android wird dies auf `AlarmClock`-Intents
mit `EXTRA_SKIP_UI` abgebildet, sodass der Wecker erstellt wird, ohne Ari zu
verlassen.
