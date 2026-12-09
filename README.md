# Make AI writing sound like you wrote it

From the [@iqan.io](https://www.instagram.com/iqan.io/) reel *"Your AI writing is easy to spot."*
Three things: the list Wikipedia's editors use to spot AI text, an open-source skill that rewrites those tells
for Claude, and a set of rules you paste into ChatGPT once.
Facts and links checked on **9 December 2026**.

| # | What | Cost | Where |
| --- | --- | --- | --- |
| 1 | Wikipedia's *Signs of AI writing* | free to read | [en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) |
| 2 | Humanizer (agent skill) | open source, MIT licence | [github.com/blader/humanizer](https://github.com/blader/humanizer) |
| 3 | ChatGPT custom instructions | available on every ChatGPT plan, Free included | [OpenAI help article](https://help.openai.com/en/articles/8096356-custom-instructions-for-chatgpt) |

**Honest notes before you start**
- None of this promises to beat AI detectors. Humanizer's own README says it edits for human readers, not
  detectors, and that "detectors still flag most of its output". Wikipedia's page also says not to rely on detectors
  alone: they have "non-trivial error rates".
- Wikipedia's list is a field guide of *observations*, written to catch undisclosed AI text on Wikipedia. Its editors
  say plainly that not all text with these signs is AI-written, and some signs only matter on Wikipedia.
- Claude Code needs a paid Claude plan. Humanizer itself costs nothing.
- Read what the AI wrote before you post it. Rules change the style; they don't check the facts.

---

## 1. Wikipedia's "Signs of AI writing"

A page kept by WikiProject AI Cleanup, the volunteers who find and fix AI-generated text on Wikipedia. It lists the
habits chatbots like ChatGPT fall into, with real examples taken from Wikipedia drafts and articles.

What it covers (section names from the page):
- **Content:** undue emphasis on significance and legacy, vague "experts say" attributions, superficial analysis,
  outline-like conclusions about "challenges and future prospects".
- **Language and grammar:** a high density of "AI vocabulary" words (delve, tapestry, testament, underscore,
  vibrant, pivotal, landscape...), avoiding plain "is"/"are", negative parallelisms ("not just X, but Y"), the
  rule of three.
- **Style:** title case in headings, too much bold, em dashes, emoji.
- **Communication meant for the user:** "I hope this helps", "Would you like...", knowledge-cutoff disclaimers.

How to use it: skim the page once. You'll start seeing these patterns everywhere, including in your own drafts.

Source: [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (text CC BY-SA 4.0).

## 2. Humanizer: the skill that rewrites the tells (Claude Code, Codex and other agents)

An open-source agent skill (MIT, about 78,600 GitHub stars on 2026-12-09) built on Wikipedia's list. It checks
for 26 patterns and rewrites them without changing what the text says. Its five strongest tells:
"not X but Y", one-line closers ("Let that sink in."), sayings that sound deep, a staged run-up
("Here's the thing."), and arguing with no one.

**Claude Code** (version 2.1.142 or newer). Inside Claude Code, run:
1. `/plugin marketplace add blader/humanizer`
2. `/plugin install humanizer@humanizer`
3. Use it: type `/humanizer`, then paste your text. Or ask "Please humanize this text: ..."

Older Claude Code: `npx skills add blader/humanizer --global --agent claude-code`

**Codex:** `npx skills add blader/humanizer --global --agent codex`

**Claude.ai or Claude Desktop:** on the GitHub page click **Code → Download ZIP**, then upload it as a skill in
Settings.

**Sound like you, not just "less AI":** after `/humanizer`, paste 2-3 paragraphs of your own writing as a voice
sample, then the text to rewrite.

Source: [github.com/blader/humanizer](https://github.com/blader/humanizer) README.

## 3. ChatGPT: paste the rules once

Custom instructions apply to your chats, so you set them once.

1. In ChatGPT, open **Settings → Personalization**.
2. Under **Custom instructions**, select **ChatGPT** (if asked, turn on *Enable custom instructions*).
3. Paste the rules below into **ChatGPT instructions**, then **Save**.
4. Start a new chat and try it.

Free and Go plans can save up to 1,500 characters; Plus, Pro and business plans up to 5,000. The rules below are
under 1,500 characters, so they fit every plan.

```text
Write like a careful person, not a chatbot. Keep my meaning and my facts; never add claims.
1. State the plain fact. Don't call things pivotal, crucial, a testament or part of a broader trend.
2. No "not just X, but Y", no "it's not X, it's Y".
3. Don't list things in threes by habit. Give as many as there really are.
4. Avoid: delve, tapestry, testament, underscore, showcase, foster, intricate, vibrant, landscape, pivotal, seamless.
5. Say "is" and "has". Not "serves as", "stands as" or "boasts".
6. No one-line closers ("Let that sink in.") and no run-ups ("Here's the thing.").
7. Few em dashes. Use a comma, a full stop or brackets.
8. No bold inside sentences, no emoji, no title-case headings unless I ask.
9. No vague sources ("experts say"). Name the source or leave it out.
10. Don't end with "challenges and future prospects", a summary, or an offer to help more.
11. Mix short and long sentences. Plain words beat fancy ones.
```

These rules are our own wording, based on the patterns in Wikipedia's page and Humanizer's README.

Source: [Custom instructions for ChatGPT](https://help.openai.com/en/articles/8096356-custom-instructions-for-chatgpt) (OpenAI Help Center).

---

Not affiliated with any of these projects. Follow [@iqan.io](https://www.instagram.com/iqan.io/) for one AI tool like this, every day.
