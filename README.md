# Arturs Bidins

I build voice agents that answer real phone lines, and the automation behind them.
Based in Latvia, working remotely.

Most of that work runs on client phone numbers and cannot be put in a public
repository. So here is the part that can be opened and checked.

## Things you can open

**[voice-agent-evals](https://github.com/artursbidins/voice-agent-evals)**
A regression suite for production voice agents. It scores tool calls, turn
taking, per stage latency, word error rate and AI disclosure, and exits non zero
when one of them gets worse, so it belongs in a build rather than on a dashboard
nobody opens. 54 tests, runs offline with no credentials.

**[liepa-dental.lovable.app](https://liepa-dental.lovable.app)**
A dental clinic site with the booking flow working end to end. Liepa is a
fictional clinic, built as a demo.

**[barrto.com](https://barrto.com)**
My own site, and the clearest demo I have: the voice agent that answers
questions about the work is running on the page itself, in English or Latvian.
Hand built, 56 KB across the homepage.

## What I work on

| area | what that means in practice |
| --- | --- |
| **Voice agents** | inbound reception lines and outbound calling, Latvian, Russian and English with the language switching mid call, live calendar availability and booking |
| **Automation** | n8n pipelines with the error path built first, deduplication, CRM writes, self hosted on a VPS when it has to be |
| **Data** | scraping and enrichment where every row is checked against the client's live pipeline before anyone calls the same company twice |
| **Evals** | the thing above, because a voice agent that sounds fine and books the wrong slot is worse than one that sounds clumsy and books the right one |

Three specifics, because they are the parts that were actually hard:

- Latvian has under two million speakers and most speech engines mangle it. For
  a clinic line in Riga I benchmarked three transcription stacks and built a
  real time bridge. Response time came down from 5.2s to 3.2s.
- A daily security briefing for a team in Nairobi: it collects from news and
  government advisories, discards what it has seen, classifies incidents with a
  small model, writes nine sections with a larger one, renders a PDF and emails
  it. A recent run: 67 items, 9 incidents, and nobody pressed anything.
- An outbound agent that cold calls in English and switches to Swahili when the
  prospect does. The voices labelled Kenyan English did not sound Kenyan to the
  people being called, so finding one that did meant auditioning every speech
  provider on the market.

## Tools

Vapi, Twilio, n8n, Claude API, Python, Postgres, Docker, Cal.com.

Honest about the gaps: my observability is still logs and transcripts rather
than a tracing tool, which is the next thing going in.

## Reach me

[barrto.com](https://barrto.com)
