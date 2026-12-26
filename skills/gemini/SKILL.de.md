---
name: gemini
license: MIT
description: >
  Nutze Gemini von Google für allgemeine Fragen.
  Erfordert einen API-Schlüssel von aistudio.google.com.
  Deine Fragen werden an die Server von Google gesendet.
metadata:
  ari:
    id: dev.heyari.assistant.gemini
    version: "0.6.2"
    display_name: "Gemini"
    type: assistant
    author: Ari Project
    homepage: https://github.com/ari-digital-assistant/ari
    engine: ">=0.1"
    languages: [en, it, de]
    examples:
      - text: "frag gemini warum der himmel blau ist"
      - text: "frag gemini was die hauptstadt von frankreich ist"
      - text: "sag gemini es soll ein gedicht schreiben"
      - text: "nutze gemini um das zusammenzufassen"
      - text: "frag google wie photosynthese funktioniert"
      - text: "gemini wie ist das wetter auf dem mars"
      - text: "hey frag gemini etwas für mich"
      - text: "kannst du gemini fragen wie quantencomputer funktionieren"
      - text: "frag gemini nach einem witz"
      - text: "nutze google ai um eine e-mail zu entwerfen"
      - text: "frag gemini wie spät es in tokio ist"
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
      aliases: [gemini, google ai]
      api:
        endpoint: https://generativelanguage.googleapis.com/v1beta/openai/chat/completions
        auth: bearer
        auth_config_key: api_key
        model_provider: google
        tier_config_key: tier
        default_models:
          fast: gemini-3.5-flash-lite
          balanced: gemini-3.6-flash
          smartest: gemini-3.1-pro-preview
        default_model: gemini-3.6-flash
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
        response_path: "choices[0].message.content"
        max_tokens: 2048
        web_search:
          endpoint: "https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent"
          request_format: gemini
          auth: header
          auth_header: x-goog-api-key
          response_path: "candidates[0].content.parts[0].text"
          tool:
            google_search: {}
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
Nutzt die Gemini-API von Google zur Beantwortung allgemeiner Wissensfragen.

Du brauchst einen API-Schlüssel — du bekommst ihn unter https://aistudio.google.com/apikey.
Anfragen werden an die Server von Google gesendet; Details findest du in deren Datenschutzerklärung.
