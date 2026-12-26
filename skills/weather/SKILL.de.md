---
name: weather
description: Aktuelles Wetter, Vorhersagen und Werte wie Regenwahrscheinlichkeit, Wind, Luftfeuchtigkeit und UV-Index — für deinen aktuellen Standort oder jeden gewünschten Ort.
license: MIT
metadata:
  ari:
    id: dev.heyari.weather
    version: "0.2.5"
    display_name: "Wetter"
    starter: "wie ist das wetter"
    author: Ari core team
    homepage: https://github.com/ari-digital-assistant/ari-skills
    engine: ">=0.3"
    capabilities: [http, location, storage_kv]
    languages: [en, it, de]
    specificity: high
    matching:
      patterns:
        - regex: "\\bwetter\\b"
          weight: 0.95
        - regex: "\\b(wettervorhersage|vorhersage|prognose)\\b"
          weight: 0.9
        - regex: "\\b(wird es|soll es) regnen\\b|\\bregnet es\\b"
          weight: 0.9
        - regex: "\\b(wind|windig)\\b"
          weight: 0.75
        - regex: "\\buv([ -]?index)?\\b"
          weight: 0.8
        - regex: "\\b(luftfeuchtigkeit|schwül)\\b"
          weight: 0.8
      custom_score: false
    suggest:
      - "wie ist das wetter"
      - "wie ist das wetter in {location}"
      - "wie ist das wetter {when}"
      - "wetter in {location}"
      - "wettervorhersage"
      - "wettervorhersage für {when}"
      - "wird es regnen"
      - "wird es {when} regnen"
      - "regnet es {when}"
    examples:
      - text: "wie ist das wetter"
        weight: 0.95
        args:
          location: ""
          when: "now"
      - text: "wie ist das wetter in {location}"
        weight: 0.95
        args:
          location: "{location}"
          when: "now"
      - text: "wetter in {location} {when}"
        weight: 0.95
        args:
          location: "{location}"
          when: "{when}"
      - text: "wie wird das wetter heute in {location}"
        weight: 0.95
        args:
          location: "{location}"
          when: "today"
      - text: "wie wird das wetter morgen in {location}"
        weight: 0.95
        args:
          location: "{location}"
          when: "tomorrow"
      - text: "wie wird das wetter diese woche in {location}"
        weight: 0.95
        args:
          location: "{location}"
          when: "this week"
      - text: "wie ist die vorhersage {when}"
        weight: 0.95
        args:
          location: ""
          when: "{when}"
      - text: "wird es {when} regnen"
        weight: 0.95
        args:
          location: ""
          when: "{when}"
      - text: "ist es windig"
        weight: 0.95
        args:
          location: ""
          when: "now"
      - text: "wie hoch ist der uv index"
        weight: 0.95
        args:
          location: ""
          when: "now"
      - text: "wie hoch ist die luftfeuchtigkeit"
        weight: 0.95
        args:
          location: ""
          when: "now"
      - text: "brauche ich {when} einen regenschirm"
        weight: 0.95
        args:
          location: ""
          when: "{when}"
      - text: "wie warm ist es draußen"
        weight: 0.95
        args:
          location: ""
          when: "now"
      - text: "wird es in {location} {when} kalt"
        weight: 0.95
        args:
          location: "{location}"
          when: "{when}"
    settings:
      - key: units
        label: Einheiten
        type: select
        default: auto
        options:
          - value: auto
            label: Automatisch
          - value: metric
            label: Metrisch (°C, km/h)
          - value: imperial
            label: Imperial (°F, mph)
    wasm:
      module: skill.wasm
      memory_limit_mb: 4
---

# Wetter

Aktuelle Wetterlage und Vorhersagen inklusive Regenwahrscheinlichkeit, Wind,
Luftfeuchtigkeit und UV-Index. Frage nach dem Wetter an deinem aktuellen
Standort oder nenne einen beliebigen Ort („Wetter in Berlin“).

## Unterstützte Befehle

- `wie ist das Wetter` — aktuell, aktueller Standort
- `wie ist das Wetter in Berlin` — aktuell, genannter Ort
- `Wetter in München morgen` — nächster Tag
- `wie wird das Wetter diese Woche` — Wochenvorhersage
- `wird es heute regnen` / `ist es windig` / `wie hoch ist der UV-Index`
