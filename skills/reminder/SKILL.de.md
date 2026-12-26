---
name: reminder
description: Setzt zeitgesteuerte Erinnerungen und Listeneinträge ohne Zeit. Speichert sie in deiner Aufgaben-App (Standard), im Kalender oder in beiden — inklusive benannter Listen wie „setz Milch auf meine Einkaufsliste“.
license: MIT
metadata:
  ari:
    id: dev.heyari.reminder
    version: "0.5.4"
    display_name: "Erinnerungen"
    starter: "erinnere mich in einer stunde daran wasser zu trinken"
    author: Ari core team
    homepage: https://github.com/ari-digital-assistant/ari-skills
    engine: ">=0.5"
    capabilities: [calendar, tasks]
    languages: [en, it, de]
    specificity: high
    matching:
      patterns:
        - regex: "\\b(erinner|erinnere|erinnre) mich\\b"
          weight: 0.95
        - regex: "\\b(stell|stelle|setz|setze|erstell|erstelle) (mir )?(eine )?erinnerung\\b"
          weight: 0.95
        - regex: "\\b(setz|setze|schreib|schreibe|pack|packe|füg|füge) .+ (auf|in|zu) (meine|die|unsere) (einkaufs|todo|to-do|aufgaben|erinnerungs)liste\\b"
          weight: 0.95
        - regex: "\\b(setz|setze|schreib|schreibe|pack|packe|füg|füge) .+ (auf|in|zu) (meine|die|unsere) [\\w-]+ liste\\b"
          weight: 0.9
        - regex: "\\bwas ist (meine|die) nächste erinnerung\\b"
          weight: 0.95
        - regex: "\\bwelche erinnerungen habe ich\\b"
          weight: 0.9
        - regex: "\\bhabe ich (noch )?(irgendwelche )?erinnerungen\\b"
          weight: 0.9
        - regex: "\\bwas steht (heute|morgen) an\\b"
          weight: 0.85
        - regex: "^aricancelreminder\\b"
          weight: 1.0
        - regex: "^ariconfirmreminder\\b"
          weight: 1.0
      custom_score: false
    suggest:
      - "erinnere mich"
      - "erinnere mich daran {text}"
      - "erinnere mich {when} daran {text}"
      - "setz eine erinnerung"
      - "setz eine erinnerung für {text}"
      - "erstelle eine erinnerung"
      - "setz {item} auf meine einkaufsliste"
      - "setz {item} auf die einkaufsliste"
      - "welche erinnerungen habe ich"
    examples:
      - text: "erinnere mich {when} daran {title}"
        weight: 0.95
        args:
          title: "{title}"
          when: "{when}"
      - text: "erinnere mich daran {title} {when}"
        weight: 0.95
        args:
          title: "{title}"
          when: "{when}"
      - text: "erinnere mich daran {title}"
        weight: 0.95
        args:
          title: "{title}"
      - text: "erstelle eine erinnerung {when} für {title}"
        weight: 0.95
        args:
          title: "{title}"
          when: "{when}"
      - text: "setz eine erinnerung für {title} {when}"
        weight: 0.95
        args:
          title: "{title}"
          when: "{when}"
      - text: "setz {item} auf meine {list} liste"
        weight: 0.8
        args:
          title: "{item}"
          list_hint: "{list}"
      - text: "schreib {item} auf die {list} liste"
        weight: 0.8
        args:
          title: "{item}"
          list_hint: "{list}"
      - text: "setz {item} auf meine {list:tasks.lists}"
        weight: 0.9
        args:
          title: "{item}"
          list_hint: "{list}"
      - text: "pack {item} auf die {list:tasks.lists}"
        weight: 0.9
        args:
          title: "{item}"
          list_hint: "{list}"
      - text: "welche erinnerungen habe ich heute"
        weight: 0.95
        args: {}
      - text: "was ist meine nächste erinnerung"
        weight: 0.95
        args: {}
      - text: "erinnere mich in einer stunde daran wasser zu trinken"
        weight: 0.95
    settings:
      - key: destination
        label: Erinnerungen speichern in
        type: select
        default: tasks
        options:
          - value: tasks
            label: Aufgaben
          - value: calendar
            label: Kalender
          - value: both
            label: Beide
      - key: default_calendar
        label: Standardkalender
        type: device_calendar
        show_when:
          key: destination
          equals: [calendar, both]
      - key: default_task_list
        label: Standard-Aufgabenliste
        type: device_task_list
        show_when:
          key: destination
          equals: [tasks, both]
    wasm:
      module: skill.wasm
      memory_limit_mb: 4
---

# Erinnerungen

Setzt zeitgesteuerte Erinnerungen und Listeneinträge ohne Zeit in deiner
Aufgaben-App, deinem Kalender oder in beiden.

## Unterstützte Befehle

- `erinnere mich um 17 Uhr daran mit dem Hund zu gehen`
- `erinnere mich in 30 Minuten an den Ofen`
- `erinnere mich daran Milch zu kaufen`
- `setz Milch auf meine Einkaufsliste`
- `welche Erinnerungen habe ich heute` / `was ist meine nächste Erinnerung`
