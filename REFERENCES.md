# References and evidence

Checked on 22 December 2026.

## The target hackathon

[Twilio Voice AI Hackathon](https://twilio.devpost.com/) ([rules](https://twilio.devpost.com/rules)): 6,428 registered, $30,000 in prizes, submissions close 25 January 2027 at 5:00 pm PT.

Projects must be original and newly created, or significantly changed after 1 December 2026. Open source may be used if its licence is followed. A past winner can inspire an idea here, but its code, text and design can't be passed off as new work.

## Same topic: helping people with unclear speech

| Project | Result | What it does | What it leaves open |
|---|---|---|---|
| [Second Voice](https://devpost.com/software/second-voice-uk1peq) | First in Apps for Your Life, [OpenAI Build Week](https://developers.openai.com/blog/build-week-winners) (nearly 47,000 builders, more than 8,000 projects) | Suggests two or three likely sentences from unclear speech. The user picks one before it is spoken | Its page doesn't mention phone calls |
| [Ember](https://devpost.com/software/ember-touidc) | Second in the ElevenLabs Challenge, [AI Partner Catalyst](https://ai-partner-catalyst.devpost.com/) (6,912 participants) | Interprets impaired speech, confirms it, then controls the home or calls a caregiver | Twilio is listed for emergency calls only |
| [One Moment](https://github.com/usv240/one-moment) | Entered in the AssemblyAI Voice Agent Hackathon, September 2026. No result found | Holds the line for people with aphasia and asks before relaying a doubtful sentence | **Closest prior work.** Its other party is a computer voice and it has no live number. See "What has to be new" in the README |

No licence file was found at the usual location in Second Voice's repo, so treat its code as not reusable. One Moment is MIT licensed.

## Existing products

| Product | What it does | Limit that matters here |
|---|---|---|
| [Whispp](https://techguide.parkinsons.org.uk/catalogue/Whispp/review) | Clears up whispered or impaired voices on calls | An app, free to download, with paid plans for calls. Shows an unfamiliar number and can't take ordinary incoming calls |
| [Project Relate](https://sites.research.google/relate/) | Google's app for non-standard speech | Android only, 500 recorded phrases, [closed to new sign-ups](https://sites.research.google/relate/help/) |
| [Voiceitt](https://www.voiceitt.com/) | Speech recognition for non-standard speech | [At least 50 recorded phrases](https://www.thebabelgroup.com/clinicians-guide/) first, by subscription. The guide we read doesn't mention phone calls |

## Winners that support the runners-up

| Project | Result | What it does |
|---|---|---|
| [Dealwise](https://elevenlabs-worldwide-hackathon.devpost.com/submissions/621762-dealwise) | First in San Francisco, [ElevenLabs Worldwide Hackathon](https://elevenlabs.io/blog/announcing-the-winners-of-the-elevenlabs-worldwide-hackathon) (more than 300 submissions) | Calls local businesses for quotes and availability |
| [Procuro](https://devpost.com/software/procuro) | Second in New York, same event | Calls suppliers about delayed parts, using Twilio |
| [Call My Parts](https://geminiliveagentchallenge.devpost.com/submissions/945801-call-my-parts) | Honorable mention, [Gemini Live Agent Challenge](https://cloud.google.com/blog/topics/developers-practitioners/winners-and-highlights-of-the-gemini-live-agent-challenge) (11,878 participants, 1,536 projects) | Finds used car parts by calling suppliers |
| [Sankofa](https://devpost.com/software/sankofa-y47f9p) | Best Creative Storyteller, same event | Turns family history into narrated stories |

The ElevenLabs event had fewer entrants than Twilio's. It is here because it was a voice-agent contest judged on similar work.

## Winners considered and set aside

| Project | Result | Why not |
|---|---|---|
| [Dispatch AI](https://devpost.com/software/dispatch-ai) | Grand Prize, UC Berkeley AI Hackathon 2024 | Uses Twilio and fits Track 1, but dispatch is one of this field's most crowded ideas |
| [ORION](https://devpost.com/software/orion-operating-room-intelligent-orchestration-node) | Grand Prize, Gemini Live Agent Challenge | Voice help during robotic surgery, which depends on seeing a screen |
| [Medkit](https://claude.com/resources/articles/meet-the-winners-of-built-with-opus-4-7-claude-code-hackathon) | First, Built with Opus 4.7 | Practice with simulated patients. Phone practice is already crowded here |
| [GibberLink](https://elevenlabs-worldwide-hackathon.devpost.com/submissions/622017-gibber-link) | Global winner, ElevenLabs Worldwide Hackathon | Two AIs talking to each other. Famous enough that a copy would be obvious |

## The current field

A GitHub search for Twilio voice, Conversation Relay and hackathon terms returned 409 repos created since mid-November 2026. These counts come from keywords in names and descriptions. Groups overlap, and a few repos are not entries.

| Theme | Repos |
|---|---|
| Receptionists, booking and clinics | 62 |
| Dispatch, triage and on-call | 56 |
| Shops and ordering | 30 |
| Mysteries and interrogations | 25 |
| Practice, training and interviews | 19 |
| Scam protection | 13 |
| Lighthouse keepers | 7 |
| Speech or turn-taking difficulty | 2 |

The two are [Take Your Time](https://github.com/chainwright/take-your-time), a practice line for people who stammer, and [My Turn](https://github.com/openai-lover/my-turn), which lets a caller signal when they have finished speaking.

**Blind spot:** entries that are private, not on GitHub, or poorly described don't appear here. The hackathon's own project gallery is not published yet, so check it once it opens.

## Evidence for the problem

- **Recognition fails when it matters most.** A [benchmark on the TORGO recordings](https://arxiv.org/pdf/2512.17474) found error rates of 49% to 65% for severe dysarthria across eight systems, against 4% to 9% for mild. It covered eight speakers, so the exact figures are uncertain.
- **The human service is barely used.** US phone relay for people with speech disabilities runs at under 400,000 minutes a year. The regulator calls that ["flat and low in comparison to the number of people with speech disabilities"](https://www.govinfo.gov/content/pkg/FR-2026-01-02/html/2025-24210.htm).
- **Calling businesses goes badly.** In a [2025 STAMMA survey](https://www.mynewsdesk.com/uk/stamma/pressreleases/uk-businesses-failing-in-their-duty-to-people-who-stammer-3410860) of 356 people who stammer, 14% had been hung up on in their last call and 24% got stuck on a voice recognition system. Stammering is a different condition, so this shows how phone lines treat unusual speech, not how common dysarthria is.

## Technical sources

- [Conversation Relay settings](https://www.twilio.com/docs/voice/conversationrelay/conversationrelay-noun.md): word hints, keypad input, interruption and silence settings
- [Media Streams](https://www.twilio.com/docs/voice/media-streams): live call audio in both directions, one two-way stream per call
- [TORGO](https://www.cs.toronto.edu/~complingweb/data/TORGO/torgo.html): recordings of dysarthric speech and their terms of use
