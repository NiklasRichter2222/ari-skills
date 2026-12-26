---
name: navigation
description: Startet die Navigation zu einem Ziel über deine Karten-App. Versteht Ziele („bring mich zu McDonald's“, „navigiere zu Rewe“, „wie komme ich zum Bahnhof“) und „bring mich nach Hause“. Eine Einstellung wählt zwischen Standard-Karten-App und Turn-by-Turn-Navigation.
license: MIT
metadata:
  ari:
    id: dev.heyari.navigation
    version: "0.2.2"
    display_name: "Navigation"
    starter: "bring mich nach hause"
    author: Ari core team
    homepage: https://github.com/ari-digital-assistant/ari-skills
    engine: ">=0.3"
    capabilities: [navigation]
    languages: [en, it, de]
    specificity: high
    matching:
      patterns:
        - regex: "\\b(navigiere|navigier|navigation|route|wegbeschreibung) (zu|zum|zur|nach)\\b"
          weight: 0.95
        - regex: "\\b(bring|bringe|fahr|fahre|führ|führe) mich (zu|zum|zur|nach)\\b"
          weight: 0.9
        - regex: "\\bwie komme ich (zu|zum|zur|nach)\\b"
          weight: 0.9
        - regex: "\\bzeig mir den weg (zu|zum|zur|nach)\\b"
          weight: 0.85
        - regex: "\\b(bring|fahr|navigiere|navigier)( mich)? nach hause\\b"
          weight: 0.9
        - regex: "\\b(starte|start) (die )?navigation\\b"
          weight: 0.9
      custom_score: false
    suggest:
      - "bring mich nach hause"
      - "navigiere nach hause"
      - "navigiere zu {destination}"
      - "navigiere nach {destination}"
      - "bring mich zu {destination}"
      - "bring mich nach {destination}"
      - "route zu {destination}"
      - "starte die navigation zu {destination}"
    examples:
      - text: "starte die navigation zu {destination}"
        weight: 0.95
        args:
          destination: "{destination}"
      - text: "bring mich nach hause"
        weight: 0.95
        args:
          destination: "home"
      - text: "navigiere nach hause"
        weight: 0.95
        args:
          destination: "home"
      - text: "fahr mich nach hause"
        weight: 0.95
        args:
          destination: "home"
      - text: "bring mich zu {destination}"
        weight: 0.75
        args:
          destination: "{destination}"
      - text: "bring mich zum {destination}"
        weight: 0.75
        args:
          destination: "{destination}"
      - text: "bring mich zur {destination}"
        weight: 0.75
        args:
          destination: "{destination}"
      - text: "bring mich nach {destination}"
        weight: 0.75
        args:
          destination: "{destination}"
      - text: "navigiere zu {destination}"
        weight: 0.95
        args:
          destination: "{destination}"
      - text: "navigiere nach {destination}"
        weight: 0.95
        args:
          destination: "{destination}"
      - text: "route nach {destination}"
        weight: 0.95
        args:
          destination: "{destination}"
      - text: "route zu {destination}"
        weight: 0.95
        args:
          destination: "{destination}"
      - text: "wie komme ich zu {destination}"
        weight: 0.7
        args:
          destination: "{destination}"
      - text: "wie komme ich zum {destination}"
        weight: 0.7
        args:
          destination: "{destination}"
      - text: "wie komme ich zur {destination}"
        weight: 0.7
        args:
          destination: "{destination}"
      - text: "wie komme ich nach {destination}"
        weight: 0.7
        args:
          destination: "{destination}"
      - text: "zeig mir den weg zu {destination}"
        weight: 0.85
        args:
          destination: "{destination}"
      - text: "bring mich zur arbeit"
        weight: 0.8
        args:
          destination: "work"
      - text: "navigiere ins büro"
        weight: 0.95
        args:
          destination: "office"
    settings:
      - key: navigation_mode
        label: Navigationsart
        type: select
        default: turn_by_turn
        help_text: "Turn-by-Turn plant eine Route von deinem Standort aus (auf Android in Google Maps). Die Standard-Karten-App zeigt den Ort in deiner gewählten App an."
        options:
          - value: default_app
            label: In meiner Standard-Karten-App öffnen
          - value: turn_by_turn
            label: Turn-by-Turn-Navigation starten
      - key: home_address
        label: Privatadresse
        type: text
        help_text: "Wohin „bring mich nach Hause“ führt. Wenn leer, nutzt Turn-by-Turn auf Android die in Google Maps gespeicherte Adresse."
    wasm:
      module: skill.wasm
      memory_limit_mb: 2
---

# Navigation

Startet die Navigation zu einem Ziel über deine Karten-App. Die Karten-App
übernimmt Routenplanung, Karte und Live-Verkehrsdaten.

## Unterstützte Befehle

- `bring mich zu McDonald's` / `navigiere nach Berlin` — zu einem Ort navigieren
- `wie komme ich zum Bahnhof` / `zeig mir den Weg zum Museum`
- `bring mich nach Hause` — navigiert zu deiner hinterlegten **Privatadresse**
