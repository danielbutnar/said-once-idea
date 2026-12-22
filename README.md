# Distinct

**A phone line that helps people with unclear speech be understood the first time.**

This repo holds an idea and the research behind it. Distinct was first called Said Once, which is why the repo has that name. It has no code, and it is not a hackathon submission.
The reference projects and the evidence are in [REFERENCES.md](REFERENCES.md).

## The idea

Stroke, Parkinson's, ALS and cerebral palsy can leave someone knowing exactly what they want to say while strangers can't make it out. This is called dysarthria. A phone call is a hard place to have it, because nobody can see your face or your hands.

Distinct sits in the middle of the call:

1. You dial it from any phone, including a landline, and tell it who to call.
2. You speak. It works out what you most likely said from your speech, your own phrasebook and what the other person just said.
3. It reads one sentence to you privately. Press 1 for yes or 2 for no. If you press 2, you hear the next suggestion. If none fits, you say it again.
4. Only the sentence you said yes to is spoken to the other person, in a clear voice.
5. You hear the other person directly, in their own voice.
6. Your choice is remembered, so the right sentence should come up sooner the more you use it.

People can also ring your Distinct number and reach you through the same line.

**The rule that never bends:** it never speaks for you unless you press 1 for yes, for every sentence, however well it knows you. The other person may hear a few fixed lines, such as "one moment", spoken as the line itself.

## A call

> **You:** *(unclear)* "...fill... am... pine..."
> **Distinct, only to you:** "I need to feel fine. Press 1 for yes, 2 for no."
> **You:** *press 2*
> **Distinct, only to you:** "I need a refill of amlodipine."
> **You:** *press 1*
> **Distinct, to the pharmacy:** "I need a refill of amlodipine."
> **Pharmacy:** "Sure, what's your date of birth?"

## Why this idea

- **The core has already won against a bigger field.** Second Voice took first place in its category at OpenAI Build Week, which drew nearly 47,000 builders and more than 8,000 projects. Ember, on the same theme, placed second in the ElevenLabs Challenge of a 6,912-person hackathon. Second Voice's page doesn't mention phone calls. Ember's lists Twilio only for emergency calls.
- **It belongs on a phone.** The keypad, the private prompt and the second call leg are what make it work.
- **The hackathon field is mostly elsewhere.** In about 400 related GitHub repos, two describe themselves as being for people with a speech or turn-taking difficulty. Neither relays a real call to someone else.
- **Speech recognition alone doesn't solve it.** In one 2025 benchmark, every system tested got at least 49% of words wrong on severe dysarthria. The best were at about 4% to 5% for mild cases.

## Fit with the Twilio Voice AI Hackathon

Track 1, The Voice AI Agent: "an AI agent or automated phone hotline that does real work."

| Criterion (equal weight) | How the idea answers it |
|---|---|
| Technological implementation | Two live call legs, private prompts to one side, keypad input, interruption handling |
| Design | One simple choice at a time, no app and no screen |
| Potential impact | A specific group of people, and a task that often goes wrong for them |
| Innovation | The agent speaks for a person, with their approval, instead of answering for a business |
| Presentation | The same call twice, without the line and then with it |

## What has to be new

**[One Moment](https://github.com/usv240/one-moment) is the closest project.** It was built for the AssemblyAI Voice Agent Hackathon in September 2026, and it also asks before it speaks. We read its code and its own list of limits:

| | One Moment | Distinct would need |
|---|---|---|
| Who it is for | People with aphasia, who pause to find a word. It points people with unclear speech to other apps | People whose speech is unclear |
| The person being called | A computer voice | A real person on a second phone line |
| Phone number | Phone audio tested, "not yet connected to a number" | Live, for outgoing and incoming calls |
| How the caller chooses | On a screen | By ear and keypad |
| Learning from past choices | None found in its code | The right sentence comes up sooner |

**Learning someone's speech is not new in general.** Voiceitt asks for [at least 50 recorded phrases](https://www.thebabelgroup.com/clinicians-guide/) before you can start. Google's Project Relate asked for 500 and [no longer takes new sign-ups](https://sites.research.google/relate/help/). The claim to make is narrower: no recording session, any ordinary phone, and it learns from the calls themselves.

**Whispp shows the gap.** It is an app that clears up impaired voices on calls. [Parkinson's UK's review](https://techguide.parkinsons.org.uk/catalogue/Whispp) says people receive calls from an unfamiliar number, and that it can't answer incoming calls unless they are made through the app.

## Can it take first place?

It can compete for it, but only if it passes these tests. The first two should come before any polish.

| Test | Pass | If it fails |
|---|---|---|
| Is the right sentence one of the first two suggestions? | At least 8 times in 10, on recordings of unclear speech | Narrow it to set tasks such as pharmacy and doctor calls, then test again |
| Do two joined calls keep the private parts private? | On two real phones, the other person hears neither the prompts nor your own unclear speech | Put the other person on hold while the caller chooses |
| Does it learn? | The right sentence is one of the first two suggestions clearly more often on the tenth call than the first | Drop the claim, and with it the main difference |
| Will a person with unclear speech use it and be filmed? | One person, with consent | The pitch loses its strongest evidence. Reconsider the idea |

The pass marks are our own targets, not published standards.

## Risks, hardest first

1. **No real user yet.** The idea needs at least one person with dysarthria to try it and agree to be recorded. Without that, the impact claim is only a claim.
2. **Slow turns.** Listening, choosing and speaking may feel too long, and every "no" adds another suggestion to hear. The other person needs to hear a short "one moment" while the caller chooses.
3. **Wrong suggestions.** With severe dysarthria, none may be right. Saying it again and spelling by keypad have to work well.
4. **Judges can't easily test it.** Most of them will speak clearly. The line needs sample callers, recorded with consent, and a practice pharmacy that answers.
5. **Untested Twilio wiring.** The design is two separate phone calls, each with its own Twilio Media Stream, joined by a server that decides what each person hears. Twilio's documentation supports the parts, but nobody has tried it on a real call yet.
6. **Test data.** The TORGO recordings are free for academic, non-profit use only, so they may not suit a contest with cash prizes.

## Runners-up

Neither has a better chance of first place.

| Idea | Hackathon winners behind it | Why it is weaker here |
|---|---|---|
| **Call many places at once** and report back | Dealwise, Procuro, Call My Parts | Two strong rivals already do it. [Searchlight](https://github.com/SujayShettyK/searchlight) calls shops around a missing person, with a live demo and a finished video. [Covered](https://github.com/duongnq2798/covered) calls three replacement carers at once |
| **A family-history line** that interviews a grandparent by phone | Sankofa | [Storyworth and Storii](https://welcome.storyworth.com/blog/telephone-memoir-services-seniors) already sell story recording by phone, landlines included |

## Ideas to avoid

They are good ideas, but this field is full of them: receptionists and booking lines, emergency and on-call dispatchers, shop ordering lines, phone murder mysteries, scam-call practice, and lighthouse keepers (at least seven).
