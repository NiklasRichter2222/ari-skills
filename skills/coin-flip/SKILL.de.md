---
name: coin-flip
description: Wirft eine virtuelle Münze und gibt Kopf oder Zahl zurück. Nutze diesen Skill, wenn du eine Münze werfen oder eine zufällige Ja/Nein-Entscheidung treffen möchtest.
license: MIT
metadata:
  ari:
    id: dev.heyari.coinflip
    version: "0.1.3"
    display_name: "Münzwurf"
    starter: "wirf eine münze"
    author: Ari core team
    homepage: https://github.com/ari-digital-assistant/ari-skills
    engine: ">=0.1"
    capabilities: []
    languages: [en, it, de]
    specificity: high
    matching:
      patterns:
        - keywords: [wirf, münze]
          weight: 0.95
        - keywords: [münze, werfen]
          weight: 0.95
        - keywords: [kopf, zahl]
          weight: 0.95
        - keywords: [münzwurf]
          weight: 0.95
    suggest:
      - "wirf eine münze"
      - "wirf eine münze für mich"
      - "münzwurf"
      - "kopf oder zahl"
    examples:
      - text: "wirf eine münze"
        weight: 0.95
      - text: "wirf eine münze für mich"
        weight: 0.95
      - text: "kannst du eine münze werfen"
        weight: 0.95
      - text: "lass uns eine münze werfen"
        weight: 0.95
      - text: "kopf oder zahl"
        weight: 0.95
      - text: "kopf oder zahl bitte"
        weight: 0.95
      - text: "münzwurf"
        weight: 0.95
      - text: "mach einen münzwurf"
        weight: 0.95
      - text: "eine münze werfen bitte"
        weight: 0.95
      - text: "wirf nochmal eine münze"
        weight: 0.95
      - text: "lass die münze entscheiden"
        weight: 0.95
      - text: "lass den zufall entscheiden"
        weight: 0.9
      - text: "wirf eine münze zum entscheiden"
        weight: 0.95
      - text: "ich kann mich nicht entscheiden wirf eine münze"
        weight: 0.95
    declarative:
      response_pick: ["coinflip.heads", "coinflip.tails"]
---

# Münzwurf

Wirft eine virtuelle Münze. Gibt zufällig „Kopf.“ oder „Zahl.“ zurück.
