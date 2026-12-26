---
name: github-zen
description: Holt eine einzeilige Zen-Weisheit von der GitHub-API. Dient zum End-to-End-Testen des WASM-Imports `http_fetch`. Erfordert eine Internetverbindung.
license: MIT
metadata:
  ari:
    id: dev.heyari.githubzen
    version: "0.1.4"
    display_name: "GitHub Zen"
    starter: "gib mir etwas github zen"
    author: Ari core team
    homepage: https://github.com/ari-digital-assistant/ari-skills
    engine: ">=0.1"
    capabilities: [http]
    languages: [en, it, de]
    specificity: high
    matching:
      patterns:
        - keywords: [zen]
          weight: 0.9
        - keywords: [weisheit]
          weight: 0.9
        - keywords: [github, zen]
          weight: 0.95
    examples:
      - text: "github zen bitte"
        weight: 0.95
      - text: "gib mir etwas github zen"
        weight: 0.95
      - text: "gib mir eine weisheit"
        weight: 0.95
      - text: "sag mir eine weisheit"
        weight: 0.95
      - text: "ich brauche eine weisheit"
        weight: 0.95
      - text: "weisheit des tages"
        weight: 0.95
      - text: "ein bisschen zen bitte"
        weight: 0.95
      - text: "github zen"
        weight: 0.95
      - text: "sag etwas weises"
        weight: 0.85
      - text: "gib mir ein zen zitat"
        weight: 0.95
    wasm:
      module: skill.wasm
      memory_limit_mb: 1
---

# GitHub Zen

Liest einen der „Zen of GitHub“-Einzeiler live von `https://api.github.com/zen`
vor (auf Englisch, wie von der GitHub-API geliefert).

## Warum es diesen Skill gibt

Er ist der einfachste End-to-End-Test für den WASM-Import `http_fetch`. Erfordert
die Berechtigung `http` und eine aktive Internetverbindung.
