---
name: counter
description: Zählt mit, wie oft du ihn zum Zählen aufgefordert hast, und speichert den Stand dauerhaft. Einstelliger ASCII-Zähler, der nach 9 wieder bei 1 beginnt. Referenz-WASM-Skill für die `storage_kv`-Host-Imports.
license: MIT
metadata:
  ari:
    id: dev.heyari.counter
    version: "0.1.3"
    display_name: "Zähler"
    starter: "zählen"
    author: Ari core team
    homepage: https://github.com/ari-digital-assistant/ari-skills
    engine: ">=0.1"
    capabilities: [storage_kv]
    languages: [en, it, de]
    specificity: high
    matching:
      patterns:
        - regex: "^zählen( hoch)?$|^zähl hoch$|^hochzählen$"
          weight: 0.95
        - regex: "\\bzähler\\b"
          weight: 0.95
    examples:
      - text: "zählen"
        weight: 0.95
      - text: "zähl hoch"
        weight: 0.95
      - text: "hochzählen"
        weight: 0.95
      - text: "zähler erhöhen"
        weight: 0.95
      - text: "eins dazu zählen"
        weight: 0.95
      - text: "erhöhe den zähler"
        weight: 0.95
      - text: "erhöhe den zähler um {count}"
        weight: 0.95
      - text: "zähl {count} hoch"
        weight: 0.9
      - text: "zähl weiter"
        weight: 0.95
      - text: "noch einmal zählen"
        weight: 0.95
      - text: "addiere eins zum zähler"
        weight: 0.85
    wasm:
      module: skill.wasm
      memory_limit_mb: 1
---

# Zähler

Referenz-WASM-Skill für die Host-Imports `ari::storage_get` und
`ari::storage_set`. Jeder Aufruf erhöht eine einzelne ASCII-Ziffer unter dem
Schlüssel `counter`. Der Wert bleibt über Aufrufe hinweg gespeichert.
