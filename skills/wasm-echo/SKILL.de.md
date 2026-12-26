---
name: wasm-echo
description: Winziger WASM-Funktionstest. Gibt eine feste Begrüßung aus dem Sandbox-Modul zurück. Nur zum Testen des WASM-Loaders gedacht.
license: MIT
metadata:
  ari:
    id: dev.heyari.wasmecho
    version: "0.1.2"
    display_name: "WASM Echo"
    starter: "teste das wasm echo"
    author: Ari core team
    engine: ">=0.1"
    capabilities: []
    languages: [en, it, de]
    specificity: high
    matching:
      patterns:
        - keywords: [wasm, echo]
          weight: 0.95
    examples:
      - text: "wasm echo"
        weight: 0.95
      - text: "teste das wasm echo"
        weight: 0.95
      - text: "wasm echo test"
        weight: 0.95
      - text: "starte den wasm echo test"
        weight: 0.95
      - text: "prüfe das wasm echo modul"
        weight: 0.95
    wasm:
      module: skill.wasm
      memory_limit_mb: 1
---

# WASM Echo

Referenz-Skill, der zeigt, dass der WASM-Loader Ende-zu-Ende funktioniert.
Gibt den Schlüssel `greeting` aus `strings/{locale}.json` über `ari::t()` zurück
(„wasm hello“ auf Englisch, „ciao da wasm“ auf Italienisch, „hallo aus wasm“ auf
Deutsch).
