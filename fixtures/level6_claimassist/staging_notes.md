# ClaimAssist: staging notes (Tobi, backend)

Last edit: Thursday night. Launch is Monday. The CEO already told the press.

## What it is
- Member chat inside the app and on WhatsApp.
- Runs on a third-party LLM API (vendor: Lumen API).
- Answers plan questions, looks up claim status, finds partner clinics.
- Fine-tuned on 18 months of member support tickets (about 41,000, exported from the helpdesk). I did not have time to clean them. Names, phone numbers, policy numbers and some diagnoses are still in there. We will fix it later.

## Logging
- Every chat is saved in full (member id, member message, bot reply) to the analytics dashboard.
- Retention: whatever the dashboard default is. I think forever?
- The whole support team can search it.

## Identity
- In the app, the member logs in, so the bot knows who they are.
- On WhatsApp the bot matches the phone number.
- If someone gives a name plus a policy number, the bot can pull up "family records". Handy for spouses and parents who call on behalf of someone.

## What the bot can do
- READ: plan documents, claim status, provider directory, member records (family records too).
- WRITE: `set_claim_status()` is already wired up in staging. It is not in the prompt yet.
- Phase 2 idea: let the bot auto-approve claims under 100,000 naira so we cut the review queue.

## Testing
- 400 test chats, run by two of us over three days. Results are in the eval summary. The overall number looked fine to me.
- We did not test Pidgin, Yoruba or Hausa until the last day, and only 60 chats.

## Ops
- Owner: TBD. Product? Support? Risk?
- If it misbehaves, we redeploy with the old prompt. About 2 hours. Only me and Kunle can deploy.
- I have not written the notice telling members they are talking to an AI. Design wants a small "AI assistant" label, maybe.
