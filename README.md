<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
    <img src="docs/assets/banner-light.svg" alt="Engram: ask the people you know, even when you can't ask them" width="100%">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-early%20test-1D4ED8?style=flat-square" alt="Status: early test">
  <img src="https://img.shields.io/badge/Next.js-16-11141A?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16">
  <img src="https://img.shields.io/badge/persona%20built-on%20my%20laptop-1D7A52?style=flat-square" alt="Persona built on my laptop">
  <img src="https://img.shields.io/badge/persona-sealed%20AES--256-B4532A?style=flat-square" alt="Persona sealed with AES-256">
  <img src="https://img.shields.io/badge/code-private-878D99?style=flat-square" alt="Code: private">
</p>

<p align="center">
  <b>Ask the people you know. Even when you can't ask them.</b><br>
  Personas of real people, built from who they are and how they talk. Bringing human touch to AI.
</p>

<p align="center">
  <a href="#the-premise">Premise</a> ·
  <a href="#what-you-can-do">What you can do</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#whats-next">What's next</a>
</p>

<br>

## The premise

**AI answers everyone the same way. Your people don't.**

We all carry the thought: *"what would they say?"* When something's on my mind, I don't want "a helpful assistant". I want to know what **my** people would say: my mom, my best friend, the mentor who's always straight with me. Often I can't ask them. It's 1 am, they're far away, I'm not ready to say it out loud, or it's the kind of thing you rehearse in your head for weeks.

Engram builds a persona of someone in your life, from who they are to you and how they talk, so you can say the hard thing, weigh a decision, or just talk. They reply the way **they** would, not the way an AI does.

### Three problems it's for

- **"I want someone who gets me."** Not a chatbot being nice. Someone whose tone, shorthand and jokes you already know.
- **"I want guidance that fits my situation."** Generic advice fits anyone's mom. The real one would ask a question back, bring up the cousin's wedding, and then say the one line that matters.
- **"I can't say it to the people who matter. Yet."** Telling a parent you're not okay, saying no to a boss, the first message to a crush. A safe place to rehearse it first.

### Why not just ask ChatGPT?

| | A general AI assistant | A persona on Engram |
|---|---|---|
| **Who answers** | Nobody in particular | Someone you know, as you know them |
| **What it knows** | You, a little | Them: their values, worries, phrases, what they never say |
| **How it sounds** | Polite, balanced, numbered tips | Their length, slang, punctuation and humour |
| **What it's for** | Getting an answer | Hearing *their* answer, and getting ready for the real conversation |

### Who it's for

Adults, roughly 20 to 40, who live away from the people they'd usually ask, or who think things through by talking to someone before deciding.

## What you can do

| | |
|---|---|
| **Talk** | Ask advice, argue, brainstorm, or just talk, in their tone, length and slang |
| **The panel** | Several people weigh in on the same question, and you see where they disagree |
| **Questions that fit the person** | A crush, a parent and a mentor are asked different things when you build them |
| **Add what you have** | Their messages or things they wrote make them sound more like them. Optional |
| **"They wouldn't say that"** | One tap and a correction, and the next reply is closer |
| **Points back to the real person** | When it matters, it helps you say it to them for real |

### Use cases

1. **Say the hard thing.** Telling Mom you haven't been okay, before you tell her for real.
2. **Ask for advice.** What would Dad say about lending money to a friend?
3. **Ask the panel.** Dad, your best friend and your old boss weigh in on the same job offer.
4. **Your crush.** A practice run before the real ask.
5. **Just talk.** A rough week, and a conversation with Grandma.
6. **Brainstorm.** Your best friend pokes holes in an idea, the way only they would.

## The test: Nytt

The first version asks one question: **can a persona of a real person feel real to a stranger?**

Visitors talk to **Nytt**, a persona of one real person (me), built from my own chats with my own permission. There's no sign-up. After about three and a half minutes, Nytt asks whether it felt like talking to a real person, and invites them to build someone from their own life.

**The one number that matters:** how many visitors rate Nytt 4/5 or higher *and* go on to start building a second persona.

## Screenshots

<table>
  <tr>
    <td width="50%"><b>The homepage</b><br><img src="docs/assets/home.png" alt="Homepage: Ask the people you know"></td>
    <td width="50%"><b>Why Engram</b><br><img src="docs/assets/home-why.png" alt="Why Engram section"></td>
  </tr>
  <tr>
    <td><b>Use cases</b>, played out as real conversations<br><img src="docs/assets/home-uses.png" alt="Use cases with a phone showing a conversation with Mom"></td>
    <td><b>A general AI vs a persona</b>, same question<br><img src="docs/assets/home-vs.png" alt="A general AI assistant compared with Mom on Engram"></td>
  </tr>
  <tr>
    <td><b>What goes into a persona</b><br><img src="docs/assets/home-how.png" alt="Your answers, their messages, things they wrote, voice notes and your fixes"></td>
    <td><b>Talking to Nytt</b>, who won't name the people in his life<br><img src="docs/assets/chat.png" alt="Chat with Nytt"></td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%"><b>On a phone</b><br><img src="docs/assets/home-mobile.png" alt="Homepage on a phone"></td>
    <td width="33%"><b>Use cases</b><br><img src="docs/assets/home-mobile-uses.png" alt="Use cases on a phone"></td>
    <td width="33%"><b>Chat</b><br><img src="docs/assets/chat-mobile.png" alt="Chat with Nytt on a phone"></td>
  </tr>
</table>

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/how-it-works-dark.svg">
    <img src="docs/assets/how-it-works-light.svg" alt="Persona Lab on a laptop, sealed persona, server-side chat, output guard" width="100%">
  </picture>
</p>

### 1. Persona Lab, on a laptop

Nytt is built by a small Python tool that runs only on my laptop, with a local model (Ollama). Nothing in this step touches the internet or this repo.

- **Masking first.** Chat exports are read, and names, phone numbers, emails and links are masked before anything else looks at them.
- **Grouped by relationship.** Family, friends and work are read separately, because nobody talks to their mom the way they talk to their friends.
- **A deep read, situation by situation.** How he replies when someone asks for advice, is stressed, makes plans, disagrees, jokes, shares good news, and so on. Each with its own playbook.
- **Typing habits, counted, not guessed.** How often he uses `~`, `...` or `:P`, starts in lowercase, skips the full stop, or says "Damn", per relationship.
- **A reply bank.** Real exchanges (masked) that show how he answers, so the persona copies the *style*, not the words.
- **An interview.** The model writes the questions a close friend would ask, drafts answers from the chats, and I correct them.

### 2. Tuned against real replies

The persona replies to real messages it has never seen. A local judge compares each reply with what I actually said and rewrites the rules that made it miss. Five rounds per relationship, then a blind before/after check. The corrections are written into the persona.

### 3. The plug

One command takes the finished persona, checks it **again** for names, numbers and links (and stops if it finds any), keeps only what a chat needs, and seals it with AES-256-GCM. The sealed file can sit in a private repo: without the key, it's noise. Only the app's server holds the key.

### 4. A reply

1. A daily limit per visitor.
2. Questions fishing for the instructions, the data, or the people in his life get an in-character no.
3. The server opens the sealed persona. The browser never receives it, and it isn't in the code.
4. **The whole persona, every time.** Each reply gets all of him: who he is, every interview answer, the full situation playbook (with this message's situation marked), his phrases, typing habits and corrections, and up to 40 of his real replies, the closest ones last. A slice would make him sound like any chatbot.
5. The model answers through an inference switchboard (a small router across model providers).
6. **The output guard.** Replies that copy seven or more words from the persona, or contain masked names, numbers, emails or links, are rejected and asked again.

## Privacy

These were decided before any code was written, and they don't move.

- **Raw chats never leave the laptop** they were exported to. No cloud drive, no upload, no AI chat assistant ever reads them.
- **No names, anywhere.** The persona has no names of the people in it: masked when read, checked when built, checked again when sealed, and blocked again on the way out.
- **It never names or blames anyone.** Ask Nytt who his best friend is and he'll tell you that's off the table.
- **The persona file stays private.** It's sealed in a private repo and opened only on the server. Each reply sends its text to the model, and the guard stops any of it being echoed back to the visitor.
- **Visitor chats aren't saved.** Feedback buttons record only which button was pressed.

### The non-negotiables, for when anyone can build a persona

- **It's your read of them, not them.** It sounds like the person you know. It doesn't know what they'd really decide.
- **Private to you.** A persona is never shared or used to train anything.
- **No romantic role-play with a real person's persona.** A practice run for a real conversation, yes. A stand-in relationship, no.
- **It never invents facts** about the person: places, dates, events.
- **It points back to the real person.** It's for rehearsing and thinking, not replacing the conversation.
- **18+ only**, with a crisis handoff: if someone seems in danger, it drops the act and points to real help.
- **Delete in one tap.**

## Caveats

- **It can't know what was never said.** New topics are educated guesses from values and habits, and can be confidently wrong.
- **One persona, one question.** This version only tests whether Nytt feels real. The build flow isn't open yet.
- **Free model providers.** The switchboard routes to free tiers, and some may keep prompts. The persona text goes with every reply; the raw chats and names never do.
- **It's a hobby project.** Built in evenings, tested on one person.

## What's next

- [x] Persona Lab: masking, deep read, typing habits, reply bank, interview
- [x] Tuning against real, unseen replies, with a blind before/after check
- [x] The plug: name check, seal
- [x] The site and the chat with Nytt
- [ ] Nytt's real persona plugged in, and the site live
- [ ] **Build someone you know:** pick who they are to you, answer questions picked for that relationship, optionally add their messages (read and masked in your browser)
- [ ] **The panel:** a few personas answer one question, and you see where they agree and disagree
- [ ] **"They wouldn't say that" corrections** that stick to the persona
- [ ] **Build a persona together:** two people who know the same person both add to it
- [ ] **Other languages**, and chats that mix them (Tanglish, Hinglish)
- [ ] **Voice notes:** how they sound, not only what they say
- [ ] A shared daily limit (Redis) instead of in-memory

## Built with

Next.js 16 · React 19 · TypeScript · an OpenAI-compatible inference switchboard · Python + Ollama (qwen2.5) for the lab · AES-256-GCM for the sealed persona. Fonts: Geist and Caveat. Avatars: DiceBear "notionists".

## License

All rights reserved. This repo shares the idea and the screens; the code is not open source.
