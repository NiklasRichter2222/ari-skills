---
name: chatgpt
license: MIT
description: >
  Nutze ChatGPT von OpenAI für allgemeine Fragen.
  Erfordert einen API-Schlüssel von platform.openai.com.
  Deine Fragen werden an die Server von OpenAI gesendet.
metadata:
  ari:
    id: dev.heyari.assistant.chatgpt
    version: "0.6.2"
    display_name: "ChatGPT"
    type: assistant
    author: Ari Project
    homepage: https://github.com/ari-digital-assistant/ari
    engine: ">=0.1"
    languages: [en, it, de]
    examples:
      - text: "frag chatgpt warum der himmel blau ist"
      - text: "frag chat gpt was die hauptstadt von frankreich ist"
      - text: "sag chatgpt es soll ein gedicht schreiben"
      - text: "nutze chatgpt um das zusammenzufassen"
      - text: "frag openai wie photosynthese funktioniert"
      - text: "chatgpt wie ist das wetter auf dem mars"
      - text: "hey frag chatgpt etwas für mich"
      - text: "kannst du chatgpt fragen wie quantencomputer funktionieren"
      - text: "frag gpt welche zeitzone tokio hat"
      - text: "frag chat gpt nach einem witz"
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
      aliases: [chatgpt, chat gpt, gpt, openai]
      api:
        endpoint: https://api.openai.com/v1/chat/completions
        auth: bearer
        auth_config_key: api_key
        model_provider: openai
        tier_config_key: tier
        default_models:
          fast: gpt-5.6-luna
          balanced: gpt-5.6-terra
          smartest: gpt-5.6-sol
        default_model: gpt-4.1-mini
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
          endpoint: https://api.openai.com/v1/responses
          request_format: openai_responses
          response_path: output_text
          tool:
            type: web_search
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
Nutzt die ChatGPT-API von OpenAI zur Beantwortung allgemeiner Wissensfragen.

Du brauchst einen API-Schlüssel — du bekommst ihn unter https://platform.openai.com/api-keys.
Anfragen werden an die Server von OpenAI gesendet; Details findest du in deren Datenschutzerklärung.
