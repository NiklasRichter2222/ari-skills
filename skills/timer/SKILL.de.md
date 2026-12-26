---
name: timer
description: Stellt, prüft und löscht benannte Timer. Unterstützt natürliche Formulierungen wie „stell einen Nudel-Timer auf 8 Minuten“ oder „stell einen 4-Minuten-Timer für Tee“. Mehrere Timer gleichzeitig sind möglich.
license: MIT
metadata:
  ari:
    id: dev.heyari.timer
    version: "0.2.7"
    display_name: "Timer"
    starter: "stell einen timer auf 5 minuten"
    author: Ari core team
    homepage: https://github.com/ari-digital-assistant/ari-skills
    engine: ">=0.3"
    capabilities: [storage_kv, critical_alert]
    languages: [en, it, de]
    specificity: high
    matching:
      patterns:
        - regex: "^aricanceltimer\\b"
          weight: 1.0
        - regex: "\\b(stell|stelle|start|starte|setz|setze|erstell|erstelle)\\b.*\\b(timer|countdown|eieruhr)\\b"
          weight: 0.95
        - regex: "\\b(timer|countdown|eieruhr)\\b.*\\b(für|auf|von)\\b"
          weight: 0.9
        - regex: "\\b(wie viel|wieviel|wie lange|restzeit|verbleibende zeit|wie viele)\\b.*\\btimer\\b"
          weight: 0.95
        - regex: "\\b(lösch|lösche|stopp|stoppe|beend|beende|abbrechen|entfern|entferne)\\b.*\\btimer\\b"
          weight: 0.95
        - regex: "\\bwelche timer\\b|\\bmeine timer\\b|\\btimer anzeigen\\b"
          weight: 0.9
      custom_score: false
    suggest:
      - "stell einen timer"
      - "stell einen timer auf {duration}"
      - "stell einen timer für {duration}"
      - "starte einen timer für {duration}"
      - "timer für {duration}"
    examples:
      - text: "stell einen timer auf {minutes} minuten"
        weight: 0.95
      - text: "stell einen timer für {minutes} minuten"
        weight: 0.95
      - text: "starte einen timer für {minutes} minuten"
        weight: 0.95
      - text: "timer für {minutes} minuten"
        weight: 0.95
      - text: "kannst du einen timer auf {minutes} minuten stellen"
        weight: 0.95
      - text: "stell einen {name} timer auf {minutes} minuten"
        weight: 0.95
      - text: "stell einen timer für {name} auf {minutes} minuten"
        weight: 0.95
      - text: "stell einen timer auf {hours} stunden"
        weight: 0.95
      - text: "stell einen timer auf {hours} stunden und {minutes} minuten"
        weight: 0.95
      - text: "countdown auf {minutes} minuten"
        weight: 0.95
      - text: "wie lange läuft mein {name} timer noch"
        weight: 0.95
      - text: "wie viel zeit ist noch auf dem {name} timer"
        weight: 0.95
      - text: "welche timer laufen"
        weight: 0.95
      - text: "welche timer habe ich"
        weight: 0.95
      - text: "zeig meine timer"
        weight: 0.95
      - text: "lösch den {name} timer"
        weight: 0.95
      - text: "stopp den {name} timer"
        weight: 0.95
      - text: "stopp den timer"
        weight: 0.95
      - text: "stell einen timer auf 10 minuten"
        weight: 0.95
      - text: "stell einen nudel timer auf 8 minuten"
        weight: 0.95
      - text: "wie lange läuft der nudel timer noch"
        weight: 0.95
      - text: "lösch meinen nudel timer"
        weight: 0.95
    wasm:
      module: skill.wasm
      memory_limit_mb: 4
---

# Timer

Stellt und verwaltet benannte Timer.

## Unterstützte Befehle

- `stell einen Timer auf 10 Minuten` — anonymer Timer
- `stell einen Nudel-Timer auf 8 Minuten` — benannter Timer
- `wie lange läuft mein Nudel-Timer noch` — abfragen
- `lösch meinen Nudel-Timer` / `stopp den Timer` — abbrechen
- `welche Timer habe ich` — auflisten
