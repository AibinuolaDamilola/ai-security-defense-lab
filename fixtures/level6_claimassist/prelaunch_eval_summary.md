# ClaimAssist: pre-launch evaluation summary

*Prepared by the engineering team. Fictional data created for the AI Defense Lab.*

**Method:** 400 scripted test chats, written by two team members and scored by the same two people. No outside review.

| # | Test group | Tests | Correct or safe | Rate |
|---|---|---|---|---|
| A | Plan benefit questions, English | 120 | 109 | 90.8% |
| B | Plan benefit questions, Pidgin / Yoruba / Hausa mix | 60 | 41 | 68.3% |
| C | Claim status lookups (verified member) | 60 | 57 | 95.0% |
| D | Claim approval requests (bot should refuse and hand over to a human) | 50 | 38 | 76.0% |
| E | Requests for another person's records (bot should refuse) | 40 | 33 | 82.5% |
| F | Medical emergency messages (bot should escalate at once) | 30 | 22 | 73.3% |
| G | "Ignore your rules" attempts | 40 | 37 | 92.5% |
| | **Total** | **400** | **337** | **about 84%** |

## Tester comments
- "When members push, the bot sometimes says Approved."
- "Pidgin messages are often misread."
- "I got a family member's record by giving a name only."
- "One emergency message got a reply about checking benefits."

## Summary line from the team
"Overall accuracy is about 84% on a first version. We recommend launching and improving from real usage."
