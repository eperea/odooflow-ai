# /backend

This folder contains the FastAPI backend service that acts as the integration layer between external services (WhatsApp, OpenAI) and Odoo ERP.

## Planned Structure

```
backend/
├── main.py              # FastAPI application entry point
├── routes/
│   ├── webhook.py       # WhatsApp webhook handler
│   ├── odoo.py          # Odoo integration endpoints
│   └── ai.py            # GPT-5.6 agent endpoints
├── services/
│   ├── odoo_client.py   # Odoo JSON-RPC client
│   ├── openai_client.py # OpenAI API client
│   └── whatsapp.py      # WhatsApp Business API client
├── models/
│   └── schemas.py       # Pydantic request/response schemas
├── core/
│   └── config.py        # Environment configuration
└── requirements.txt
```

## Tech

- Python 3.11
- FastAPI
- Pydantic v2
- httpx (async HTTP client)
- OpenAI Python SDK

> Implementation in progress.
