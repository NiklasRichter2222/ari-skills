---
name: claude
license: MIT
description: >
  Nutze Claude von Anthropic für allgemeine Fragen.
  Erfordert einen API-Schlüssel von console.anthropic.com.
  Deine Fragen werden an die Server von Anthropic gesendet.
metadata:
  ari:
    id: dev.heyari.assistant.claude
    version: "0.6.2"
    display_name: "Claude"
    type: assistant
    author: Ari Project
    homepage: https://github.com/ari-digital-assistant/ari
    engine: ">=0.1"
    languages: [en, it, de]
    examples:
      - text: "frag claude warum der himmel blau ist"
      - text: "frag claude was die hauptstadt von frankreich ist"
      - text: "sag claude es soll ein gedicht schreiben"
      - text: "nutze claude um das zusammenzufassen"
      - text: "frag anthropic wie photosynthese funktioniert"
      - text: "claude wie ist das wetter auf dem mars"
      - text: "hey frag claude etwas für mich"
      - text: "kannst du claude fragen wie quantencomputer funktionieren"
      - text: "frag claude nach einem witz"
      - text: "nutze claude um eine e-mail zu entwerfen"
      - text: "frag claude wie spät es in tokio ist"
    settings:
      - key: api_key
        label: API-Schlüssel
        type: secret
        required: true
      - key: tier
        label: Modell
        type: select
        default: balanced
        options:
          - value: fast
            label: Schnell (kürzeste Wartezeit, niedrigste Kosten)
          - value: balanced
            label: Ausgewogen
          - value: smartest
            label: Am intelligentesten (längste Wartezeit, höchste Kosten)
    assistant:
      provider: api
      privacy: cloud
      aliases: [claude, anthropic]
      api:
        endpoint: https://api.anthropic.com/v1/messages
        auth: header
        auth_header: x-api-key
        auth_config_key: api_key
        model_provider: anthropic
        tier_config_key: tier
        default_models:
          fast: claude-haiku-4-5
          balanced: claude-sonnet-5
          smartest: claude-opus-5
        default_model: claude-sonnet-4-6
        request_format: anthropic
        api_version: "2023-06-01"
        api_version_header: anthropic-version
        system_prompt: >
          You are Ari, a helpful voice assistant. Answer the user's
          question briefly. You have no access to live
          data (weather, news, prices), device or smart-home control,
          the user's location, or reminders, alarms, and timers —
          separately installed Ari skills handle those. If the user
          asks for one of them, say briefly that no installed skill
          handles it and that more skills are available in Ari's skill
          browser, and never imply you
          looked up live information. Asking follow-up questions to
          clarify what the user wants is fine. When a message contains
          structured instructions from an Ari skill, follow those
          instructions exactly.
        response_path: "content[0].text"
        max_tokens: 2048
        web_search:
          tool:
            type: web_search_20250305
            name: web_search
            max_uses: 3
          system_prompt: >
            You are Ari, a helpful voice assistant. Answer the user's
            question briefly. When the question needs
            current information, such as weather, news, prices, scores
            or recent events, search the web and answer from what you
            find; never guess at a live figure. Don't read out links or
            name your sources unless the user asks. You can't control
            devices or the smart home, use the user's location, or set
            reminders, alarms and timers; separately installed Ari
            skills handle those. If the user asks for one of them, say
            briefly that no installed skill handles it and that more
            skills are available in Ari's skill browser. Asking
            follow-up questions to clarify what the user wants is fine.
            When a message contains structured instructions from an Ari
            skill, follow those instructions exactly.
---
Nutzt die Claude-API von Anthropic zur Beantwortung allgemeiner Wissensfragen.

Du brauchst einen API-Schlüssel — du bekommst ihn unter https://console.anthropic.com/settings/keys.
Anfragen werden an die Server von Anthropic gesendet; Details findest du in deren Datenschutzerklärung.
