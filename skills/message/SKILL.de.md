---
name: message
description: >
  Sendet jemandem eine Nachricht über SMS, WhatsApp, Telegram, Signal,
  Messenger, Slack, Matrix oder E-Mail. Sag einfach wem und was — Ari sendet
  sie oder öffnet die passende App mit dem fertigen Entwurf.
metadata:
  ari:
    id: dev.heyari.message
    version: "0.2.9"
    display_name: "Nachrichten"
    starter: "schreib mama eine nachricht"
    type: skill
    author: Ari Project
    homepage: https://github.com/ari-digital-assistant/ari-skills
    license: MIT
    engine: ">=0.3"
    languages: [en, it, de]
    capabilities: [send_message, contacts, http, reply]
    specificity: high
    matching:
      custom_score: true
      patterns:
        - regex: "\\b(schick|schicke|send|sende|schreib|schreibe|nachricht|sms|whatsapp|telegram|signal|slack|mail|e-mail)\\b"
          weight: 0.9
        - regex: "\\bsag \\w+ bescheid\\b"
          weight: 0.9
    settings:
      - key: confirm_before_sending
        label: Vor dem Senden
        type: select
        default: always
        options:
          - value: always
            label: Vorlesen und nachfragen
          - value: never
            label: Sofort senden
      - key: matrix_homeserver
        label: Matrix-Server
        type: text
        keyboard: url
      - key: matrix_token
        label: Matrix-Zugriffstoken
        type: secret
      - key: default_service
        label: Nachrichten senden mit
        type: select
        default: sms
        options:
          - value: sms
            label: Nachrichten (SMS)
          - value: whatsapp
            label: WhatsApp
          - value: telegram
            label: Telegram
          - value: signal
            label: Signal
          - value: messenger
            label: Messenger
          - value: slack
            label: Slack
          - value: matrix
            label: Matrix
          - value: email
            label: E-Mail
    suggest:
      - "schick eine nachricht"
      - "schick eine nachricht an {recipient}"
      - "schick eine nachricht an {recipient} {body}"
      - "schreib {recipient} eine nachricht"
      - "schick {recipient} eine sms"
      - "schick {recipient} eine whatsapp"
    examples:
      - text: "schick {recipient} eine nachricht mit {body}"
        weight: 0.95
        args:
          recipient: "{recipient}"
          body: "{body}"
      - text: "schreib {recipient} {body}"
        weight: 0.95
        args:
          recipient: "{recipient}"
          body: "{body}"
      - text: "schreib {recipient} eine sms mit {body}"
        weight: 0.95
        args:
          recipient: "{recipient}"
          body: "{body}"
          service: "sms"
      - text: "schreib {recipient} auf whatsapp {body}"
        weight: 0.95
        args:
          recipient: "{recipient}"
          body: "{body}"
          service: "whatsapp"
      - text: "schick {recipient} eine telegram nachricht mit {body}"
        weight: 0.95
        args:
          recipient: "{recipient}"
          body: "{body}"
          service: "telegram"
      - text: "schick {recipient} eine signal nachricht mit {body}"
        weight: 0.95
        args:
          recipient: "{recipient}"
          body: "{body}"
          service: "signal"
      - text: "schreib {recipient} eine e-mail mit {body}"
        weight: 0.95
        args:
          recipient: "{recipient}"
          body: "{body}"
          service: "email"
      - text: "schick {recipient} eine nachricht über {service} mit {body}"
        weight: 0.95
        args:
          recipient: "{recipient}"
          body: "{body}"
          service: "{service}"
      - text: "sag {recipient} bescheid dass {body}"
        weight: 0.6
        args:
          recipient: "{recipient}"
          body: "{body}"
      - text: "schick eine nachricht an {recipient}"
        weight: 0.95
        args:
          recipient: "{recipient}"
      - text: "schreib mama ich bin gleich zu hause"
        weight: 0.95
      - text: "schick anna eine whatsapp alles gute zum geburtstag"
        weight: 0.85
    wasm:
      module: skill.wasm
      memory_limit_mb: 4
---

# Nachrichten

Sendet jemandem eine Nachricht oder bereitet sie in der passenden App vor.

## Unterstützte Befehle

```
schreib mama ich bin gleich zu hause
schick anna eine nachricht ich komme später
schreib max eine sms wir sehen uns um 8
schick anna eine whatsapp alles gute
schreib lukas auf telegram ich bin draußen
schreib lisa eine e-mail denk an die milch
```

**Wenn Ari selbst sendet** (z. B. über Matrix), liest es die Nachricht vorher
noch einmal vor und wartet auf dein Ja. **Wenn Ari die App öffnet**, schickst
du die Nachricht selbst durch Tippen ab.

Verschlüsselte Matrix-Räume und Discord werden derzeit nicht unterstützt.
