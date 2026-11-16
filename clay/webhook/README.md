# n8n to Clay webhook smoke test

**Status:** Passed on 16 November 2026.

## Setup

1. In Clay, create a webhook source in the **Funding Programme Intake** workbook.
2. In n8n, open **Funding Programme Discovery** and connect **Manual Trigger** to **HTTP Request**.
3. Set **Method** to `POST` and use the Clay webhook URL. Turn on **Send Body**, select **JSON**, then select **Using JSON**.
4. Paste the test payload below and execute the HTTP Request step once.

```json
{
  "funder": "Test Foundation",
  "programme": "Webhook Connection Test",
  "official_url": "https://example.org"
}
```

## Verified result

- n8n returned `{"data":"OK"}`.
- Clay created one received-event row. Its **Cell details** panel contained all three fields with the values above.

The test confirmed delivery of one synthetic record. The next step is to map the three webhook fields into Clay columns before connecting OpenAI discovery.
