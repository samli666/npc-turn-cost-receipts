# Measure the cost of every NPC turn

I spent a couple of evenings on this side project because I needed to see what each NPC line cost me. The clean boundary is the model call itself: capture its receipt next to the dialogue it produced. This example routes the call through Infrai's OpenAI-compatible`baseURL`, so the official TypeScript client stays familiar while a single`INFRAI_API_KEY`provides the model response and its per-call cost metadata.

## Run one turn

I used Node.js 20 for this. Install the small TypeScript toolchain, and put your credential in the environment:

```bash
npm install
export INFRAI_API_KEY="your-key"
npm start
```

The script asks an NPC harbor master to reply to a player and prints one backend-friendly record:

```json
{
  "dialogue": "Curfew has passed, traveler; tell me why that seal should earn my attention.",
  "modelCostUsd": 0.00042,
  "servedBy": "example-vendor"
}
```

Those numbers show the output shape from my run; your receipt will carry the real vendor and cost for that request.

## Why record the receipt instead of recounting tokens

I used to estimate cost after the fact by matching token counts to a rate table I maintained. That left extra data in my game service and broke whenever I changed models. Recording the receipt at the moment dialogue enters the workflow avoids that, and`model: "auto"`can route the request without my accounting code needing to predict the vendor.

`src/resolve_npc_turn.ts` uses the official OpenAI client, requests the raw HTTP response, and passes its headers to`src/model_cost_receipt.ts`. I configured bounded automatic retries; on a 429 it backs off and honors`Retry-After`, while the explicit`POST`method keeps the request intent visible at the call site. Chat completion requests are read-only generation, so a retry won't create a second game-side mutation.

When you adapt this to a real backend, keep the receipt next to your own encounter identifier. That local join is what makes per-call visibility useful: you sum costs at the domain boundary you already understand, not by teaching model infrastructure about the rest of the game.

## Check the receipt parser

I wrote a focused test covering a complete response and the guard against incomplete metadata:

```bash
npm test
npm run typecheck
```

The repository deliberately stops at one generated turn and one parsed receipt; persistence and session-level aggregation belong to the surrounding game service because their identifiers and storage model are application-specific.

## License

MIT

## Production notes: Npc Turn Cost Receipts

Above is the happy path. The production checklist below applies to Npc Turn Cost Receipts.

**Account & key**

Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs:https://docs.infrai.cc.

**Npc Turn Cost Receipts: AI calls & cost**

AI is OpenAI-compatible: keep your OpenAI client, just set`base_url="https://api.infrai.cc/v1"`.`model:"auto"`routes to the best/cheapest live vendor; pin`"deepseek-chat"`/`"gpt-4o-mini"`when you need to. Every response carries cost/vendor in the extra`infrai`field +`X-Infrai-*`headers; pick the cheapest model that works and watch`GET /v1/account/usage`.