---
name: home-assistant
description: Steuert dein Home-Assistant-Smart-Home — Geräte ein- und ausschalten, Helligkeit oder Temperatur einstellen, Szenen starten, Status prüfen und fragen, wo Personen sind. Für alle Smart-Home-Befehle.
license: MIT
metadata:
  ari:
    id: dev.heyari.homeassistant
    version: "0.3.9"
    display_name: "Home Assistant"
    starter: "ist jemand zu hause"
    author: Ari core team
    homepage: https://github.com/ari-digital-assistant/ari-skills
    engine: ">=0.4"
    capabilities: [http, authorize, storage_kv]
    languages: [en, it, de]
    specificity: medium
    matching:
      patterns:
        - regex: "^(hey |ok |okay )?(ari )?(bitte )?((kannst|könntest|würdest) du (bitte )?)?(mach|mache|schalt|schalte|stell|stelle) (.+ )?(licht|lichter|lampe|lampen|beleuchtung|spot|spots|led|led-streifen|heizung|thermostat|temperatur|klimaanlage|klima|ventilator|fernseher|tv|ofen|herd|wasserkocher|spülmaschine|waschmaschine|trockner|bügeleisen|kaffeemaschine|rasensprenger|steckdose|steckdosen|staubsauger|luftreiniger|luftbefeuchter|luftentfeuchter|projektor|beamer|weihnachtsbaum|pumpe)( .+)? (an|ein|aus)\\b"
          weight: 0.9
        - regex: "^(hey |ok |okay )?(ari )?(bitte )?((kannst|könntest|würdest) du (bitte )?)?(dimm|dimme|dunkle|verdunkel)( (.+ )?(licht|lichter|lampe|lampen|beleuchtung|es|alles))\\b"
          weight: 0.9
        - regex: "^(hey |ok |okay )?(ari )?(bitte )?((kannst|könntest|würdest) du (bitte )?)?(stell|stelle|setz|setze|änder|ändere) (.+ )?(licht|lichter|lampe|lampen|heizung|thermostat|temperatur|klimaanlage|ventilator|rollladen|rollläden|jalousie|jalousien|vorhang|vorhänge|markise|dachfenster|küche|schlafzimmer|wohnzimmer|büro|flur|bad|badezimmer|keller|garage|dachboden|helligkeit|farbe)( .+)? auf\\b"
          weight: 0.9
        - regex: "^(hey |ok |okay )?(ari )?(bitte )?((kannst|könntest|würdest) du (bitte )?)?(öffne|schließ|schließe|mach|fahre|fahr|sperr|sperre|entsperr|entsperre|verriegel|verriegle|entriegel|entriegle) (.+ )?(tür|türen|haustür|garagentor|garage|tor|fenster|rollladen|rollläden|jalousie|jalousien|vorhang|vorhänge|markise|dachfenster|schloss|schlösser)\\b"
          weight: 0.95
        - regex: "^(hey |ok |okay )?(ari )?(bitte )?((kannst|könntest|würdest) du (bitte )?)?(aktiviere|aktivier|starte|start|führ|führe) (.+ )?szene\\b"
          weight: 0.95
        - regex: "^(hey |ok |okay )?(ari )?(bitte )?((kannst|könntest|würdest) du (bitte )?)?(mach|mache) (es|den raum|das zimmer|hier) (.+ )?(wärmer|kälter|kühler|heller|dunkler)\\b"
          weight: 0.9
        - regex: "^(ist|sind) (.+ )?(licht|lichter|lampe|lampen|tür|türen|garagentor|garage|tor|fenster|rollladen|rollläden|heizung|ofen|herd|fernseher|tv|steckdose|schloss)( .+)? (noch )?(an|ein|aus|offen|zu|geschlossen|abgeschlossen|verriegelt|entriegelt)\\b"
          weight: 0.9
        - regex: "^(ist (jemand|wer|irgendjemand|alle)|wer ist) zu ?hause\\b"
          weight: 0.9
        - regex: "\\b(temperatur|luftfeuchtigkeit|wie (warm|kalt|heiß|feucht) ist es) (im|in der|in) (.+ )?(raum|zimmer|küche|schlafzimmer|wohnzimmer|büro|flur|bad|badezimmer|keller|garage|dachboden|haus|wohnung)\\b"
          weight: 0.9
    suggest:
      - "mach das licht an"
      - "mach das licht aus"
      - "schalte das licht im {room} ein"
      - "schalte das licht im {room} aus"
      - "dimme das licht im {room}"
      - "öffne das garagentor"
      - "schließe das garagentor"
      - "starte die szene {scene}"
    examples:
      - text: "mach das licht im {room} an"
        weight: 0.95
      - text: "mach das licht im {room} aus"
        weight: 0.95
      - text: "schalt {entity} ein"
        weight: 0.9
      - text: "schalt {entity} aus"
        weight: 0.9
      - text: "dimme das licht im {room} auf {percent} prozent"
        weight: 0.95
      - text: "stell das {room} auf {temperature} grad"
        weight: 0.95
      - text: "stell das thermostat auf {temperature} grad"
        weight: 0.95
      - text: "dreh die heizung auf {temperature} grad"
        weight: 0.95
      - text: "öffne das garagentor"
        weight: 0.95
      - text: "schließe das garagentor"
        weight: 0.95
      - text: "sperr die haustür ab"
        weight: 0.95
      - text: "starte die szene {scene}"
        weight: 0.95
      - text: "ist jemand zu hause"
        weight: 0.95
      - text: "wo ist {person}"
        weight: 0.95
      - text: "mach alle lichter aus"
        weight: 0.85
      - text: "mach das licht in der küche an"
        weight: 0.95
      - text: "mach die lampe im schlafzimmer aus"
        weight: 0.85
      - text: "stell das wohnzimmer auf 21 grad"
        weight: 0.75
    settings:
      - key: base_url
        label: "Home-Assistant-URL"
        type: text
        required: true
        keyboard: url
      - key: sign_in
        label: "Mit Home Assistant anmelden"
        type: action
        depends_on: [base_url]
      - key: agent_id
        label: "Konversations-Agent"
        type: dynamic_select
        required: false
        depends_on: [base_url]
        help_text: "Der Home-Assistant-Agent, der antwortet. Ohne Auswahl wird der Standard-Agent verwendet."
      - key: token
        label: "Langlebiges Zugriffstoken"
        type: secret
        required: false
        validate: true
        depends_on: [base_url, token]
        collapsed_group: "Stattdessen Token-Authentifizierung verwenden"
        help_text: "Erstelle ein langlebiges Zugriffstoken in deinem Home-Assistant-Profil (ganz unten auf der Seite) und füge es hier ein."
    wasm:
      module: skill.wasm
      memory_limit_mb: 2
---

# Home Assistant

Verbindet Ari mit deinem Home-Assistant-Server. Steuerungsbefehle („mach das
Licht in der Küche an“, „stell das Schlafzimmer auf 21 Grad“) werden an die
`conversation/process`-API weitergeleitet, die in deiner Sprache antwortet.
„Wo ist <Person>?“ liest direkt den Status der passenden `person.*`-Entität.

**Einrichtung:** Gib deine Server-URL (z. B. `http://homeassistant.local:8123`
oder deine Nabu-Casa-URL) und ein langlebiges Zugriffstoken ein (oder melde dich
direkt an).
