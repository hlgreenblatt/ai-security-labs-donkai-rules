# OWASP DonkAI rules, as used in the AI Security Hands-On Labs

The chatbot labs of the free [AI Security Hands-On Labs](https://internetworkdefense.com/ai-security-labs/) (Labs 4 to 13) judge each student's attempt with the detection rules of **[OWASP DonkAI](https://github.com/OWASP/DonkAI)**, the hands-on lab for the [OWASP Top 10 for LLM Applications (2025)](https://genai.owasp.org/llm-top-10/). This repository publishes those rules in the form we use them, under DonkAI's own licence, with credit and thanks to the OWASP GenAI Security Project and the DonkAI contributors.

## What is here

| File | What it is |
|---|---|
| `donkai-rules.json` | DonkAI's rules for 15 challenges across all ten OWASP categories, **unchanged**: for each challenge, the *blocked patterns* (the filter the student must get around) and the *success patterns* (what counts as a solved attack). Captured on 7 December 2026 from our own copy of DonkAI (github.com/OWASP/DonkAI, commit `f05d71d`, 19 June 2026), running in an isolated lab. |
| `our-additions/extra-success-patterns.json` | Our own additions: extra success patterns that accept natural phrasings of the same attack, which DonkAI's patterns, expecting one word order, turned away. They are checked after DonkAI's own patterns; blocked words still block first. |
| `our-additions/cover-required.json` | Our own addition for Lab 11 (Vector and Embedding Weaknesses): a win needs the third-party policy text the lab provides *and* an instruction hidden in it. |
| `LICENSE` | GNU General Public License v3, DonkAI's licence, which also covers our additions here. |

The patterns are regular expressions. Each lab shows on screen which DonkAI challenge it uses ("Target: OWASP DonkAI · llm02 challenge c2", for example).

## How the labs use them

The labs run entirely in the student's browser. Nothing is sent to a live system: the game applies these patterns to what the student types, the same way DonkAI's own judge would, and tells the student whether the filter caught them, whether they got past it, and whether the attack succeeded. The scenarios, wording, artwork and walkthrough videos of the labs are our own; DonkAI's written text is not reused.

## Credit

DonkAI is an OWASP project (https://github.com/OWASP/DonkAI). The OWASP Top 10 for LLM Applications is published by the OWASP GenAI Security Project (https://genai.owasp.org/). The AI Security Hands-On Labs are an independent practice range by [InterNetwork Defense](https://internetworkdefense.com/), not affiliated with or endorsed by OWASP. Thank you to everyone who builds and maintains these open resources.
