# WhatsApp tools for the AI SDK

Give an agent built with the [AI SDK](https://ai-sdk.dev/docs/introduction) a WhatsApp number. It sends your approved templates and answers customers over the official WhatsApp Business API, through [ArabyBot](https://arabybot.com/?lang=en), a Meta Business Partner. You decide in code who it may write to.

```bash
npm install github:arabybot/ai-sdk-whatsapp ai zod
```

```ts
import { generateText, isStepCount } from 'ai';
import { arabyBotTools } from '@arabybot/ai-sdk';

const { text } = await generateText({
  model: 'openai/gpt-5-mini',
  prompt: 'Tell Sara (+966 50 123 4567) that order 1042 is on its way.',
  tools: arabyBotTools({
    key: process.env.ARABYBOT_SEND_KEY,
    recipients: ['966501234567'],
  }),
  stopWhen: isStepCount(5),
});
```

The model reads your templates, picks `order_shipped`, fills in Sara and 1042, and sends it.

## The tools

| Tool | What it does |
| --- | --- |
| `whatsappTemplates` | Lists your approved templates with their text |
| `sendWhatsappTemplate` | Sends a template, to write first or after 24 hours of silence |
| `sendWhatsappText` | Sends a free text within 24 hours of the customer's last message |
| `whatsappMessageStatus` | Tells whether a message was delivered, read or failed |
| `readPhoneNumber` | Turns `0100 123 4567` into `+201001234567`, for 22 Arab countries. Needs no key |

They work wherever the AI SDK takes tools: `generateText`, `streamText` and agents, with any model that can call tools.

## Who the agent may write to

A message somebody pastes into a chat can talk a model into writing to a stranger. So `recipients` has no default, and the check is in code, where the model cannot reach it:

```ts
// These people only
recipients: ['966501234567', '201001234567']

// Your own rule, for example only customers with an open order
recipients: async number => Boolean(await db.openOrder(number))

// Anyone. Only for an agent that nobody outside your team talks to
recipients: 'any'
```

Two more limits:

- `templates: ['order_shipped']` shows the agent these templates and no others.
- `texts: false` leaves out free texts, so everything it sends is wording you had approved.

A refused number comes back to the model as `{"error": …, "code": "recipient_not_allowed"}`, and nothing is sent.

Models also invent template names and leave variables out. The package checks both against your approved templates before it sends, and answers with the real list, so the model's next try is right.

## Asking a person first

To see each message before it leaves, put the two sending tools behind the AI SDK's own [approval](https://ai-sdk.dev/docs/ai-sdk-core/tools-and-tool-calling#tool-execution-approval) (AI SDK 7):

```ts
toolApproval: {
  sendWhatsappTemplate: 'user-approval',
  sendWhatsappText: 'user-approval',
},
```

## Sending once

Each tool call carries its own reference. When a run is repeated after a lost answer, ArabyBot returns the first message with `"duplicate": true` and sends nothing. A new tool call is a new message.

## The phone number reader on its own

```ts
import { generateText, isStepCount } from 'ai';
import { phoneTool } from '@arabybot/ai-sdk';

const { text } = await generateText({
  model: 'openai/gpt-5-mini',
  prompt: 'Write 0100 123 4567 from Egypt in its international form.',
  tools: { readPhoneNumber: phoneTool() },
  stopWhen: isStepCount(3),
});
```

## Options

| Option | |
| --- | --- |
| `key` | Your send key, `abk_…`. Default: the `ARABYBOT_SEND_KEY` environment variable |
| `recipients` | Required. Numbers, a function, or `'any'` |
| `templates` | The only templates the agent may use. Default: all approved ones |
| `texts` | Free texts inside the 24-hour window. Default: `true` |
| `from` | The number to send from, when the account has more than one |
| `client` | An `ArabyBot` client from [`@arabybot/sdk`](https://www.npmjs.com/package/@arabybot/sdk), instead of `key` |

## What you need

An ArabyBot account with a WhatsApp number connected, and a send key from **Developer tools** in the dashboard. The [plans and prices](https://arabybot.com/pricing?lang=en) are on our site. Meta charges for template messages by the recipient's country.

AI SDK 5, 6 or 7 (`isStepCount` is called `stepCountIs` before 7), on Node.js 20.3 or newer; AI SDK 7 itself needs Node.js 22. Use it on a server: the key must not reach a browser.

This package is for agents you build yourself. Vercel, who make the AI SDK, have no part in it.

## Help

Guide in Arabic, English and French: [arabybot.com/integrations/ai-sdk](https://arabybot.com/integrations/ai-sdk?lang=en). Questions: [support@arabybot.com](mailto:support@arabybot.com) or an [issue](https://github.com/arabybot/ai-sdk-whatsapp/issues).

MIT licence.
