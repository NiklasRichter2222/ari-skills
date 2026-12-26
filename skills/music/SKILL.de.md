---
name: music
description: Spielt Musik nach Namen in einer Musik-App ab, auf Wunsch über einen bestimmten Dienst.
license: MIT
metadata:
  ari:
    id: dev.heyari.music
    version: "0.3.4"
    display_name: "Musik"
    starter: "spiel etwas entspanntes"
    author: Ari core team
    engine: ">=0.6"
    capabilities: [media_control, media_services, storage_kv, http, authorize]
    languages: [en, it, de]
    specificity: medium
    matching:
      patterns:
        - regex: "\\b(spiel|spiele|abspielen|hör|höre)\\b"
          weight: 0.9
        - regex: "\\bmach\\b.*\\b(musik|lied|song|album|playlist|radio)\\b.*\\ban\\b"
          weight: 0.9
        - regex: "^weiter$"
          weight: 0.9
        - regex: "\\b(pause|pausieren|fortsetzen|überspringen|nächster|nächstes|vorheriger|vorheriges|zurück|stopp|stop|stumm|stummschalten|lauter|leiser|lautstärke)\\b"
          weight: 0.9
    suggest:
      - "spiel musik"
      - "spiel etwas musik"
      - "mach musik an"
      - "spiel etwas von {artist}"
      - "spiel {song} von {artist}"
      - "spiel {song} auf {service}"
      - "spiel das lied {song}"
      - "spiel das album {album}"
    examples:
      - text: "spiel {song}"
        weight: 0.95
        args:
          query: "{song}"
      - text: "spiel {song} auf {service}"
        weight: 0.95
        args:
          query: "{song}"
          service: "{service}"
      - text: "spiel etwas von {artist}"
        weight: 0.95
        args:
          query: "{artist}"
      - text: "spiel {artist} auf {service}"
        weight: 0.95
        args:
          query: "{artist}"
          service: "{service}"
      - text: "spiel {genre} musik"
        weight: 0.95
        args:
          query: "{genre}"
      - text: "spiel etwas entspanntes"
        weight: 0.95
        args:
          query: "relaxing music"
      - text: "pause"
        weight: 0.95
        args:
          action: "pause"
      - text: "musik pausieren"
        weight: 0.95
        args:
          action: "pause"
      - text: "weiter"
        weight: 0.95
        args:
          action: "resume"
      - text: "musik fortsetzen"
        weight: 0.95
        args:
          action: "resume"
      - text: "nächster song"
        weight: 0.95
        args:
          action: "next"
      - text: "überspringen"
        weight: 0.95
        args:
          action: "next"
      - text: "vorheriger song"
        weight: 0.95
        args:
          action: "previous"
      - text: "musik stoppen"
        weight: 0.95
        args:
          action: "stop"
      - text: "lauter"
        weight: 0.95
        args:
          action: "volume_up"
      - text: "leiser"
        weight: 0.95
        args:
          action: "volume_down"
      - text: "musik stummschalten"
        weight: 0.95
        args:
          action: "mute"
      - text: "stell die lautstärke auf {level} prozent"
        weight: 0.95
        args:
          action: "volume_set"
          level: "{level}"
    settings:
      - key: default_service
        label: Standard-Musikdienst
        type: dynamic_select
        default: last_used
        help_text: "Welcher Dienst genutzt wird, wenn du keinen nennst. ‚Zuletzt verwendet‘ merkt sich deine letzte Wahl. (App) öffnet die App auf dem Gerät, (Web) den Dienst im Browser."
      - key: spotify_client_id
        label: Spotify-Client-ID
        type: text
        media_service: spotify
        help_text: "Wird zum Abspielen auf Spotify benötigt. Erstelle eine App unter developer.spotify.com/dashboard mit der Redirect-URI https://heyari.dev/oauth/callback und aktiviertem Web API, füge die Client-ID hier ein und melde dich an."
      - key: spotify_sign_in
        label: "Mit Spotify anmelden"
        type: action
        media_service: spotify
        depends_on: [spotify_client_id]
    wasm:
      module: skill.wasm
      memory_limit_mb: 2
---

# Musik

Spielt Musik nach Namen über deinen gewählten Musikdienst ab.
