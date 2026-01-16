# Pipecat Grok Voice Agent

A minimal voice agent using [Pipecat](https://github.com/pipecat-ai/pipecat) and xAI's Grok native voice-to-voice model.

## Setup

1. Install dependencies:
```bash
uv sync
```

2. Copy the environment file and add your API key:
```bash
cp .env.example .env
```

Get your API key from [xAI Console](https://console.x.ai/).

3. Run the agent:
```bash
uv run python bot.py
```

4. Open http://localhost:7860/ in your browser and click Connect.

## Tips

Use a good quality microphone and speak clearly. In testing, the model doesn't handle low volume or mumbled speech well.

## Customization

Edit `system_prompt.txt` to change the agent's personality and behavior.
