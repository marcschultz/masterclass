# Changelog

## 2.0.16

- Explainer sketches: all text (canvas and code) in Menlo 16 px. Canvas text is now drawn with the template's label() helper, which sets the font directly on the canvas – text() with textFont() still fell back to Times in Safari. text() and textFont() are no longer used in explainers.

## 2.0.15

- Explainer sketches: fix – the canvas text now really uses Menlo. textFont() takes only one font name (a list like "Menlo, monospace" fell back to a serif font); the template checks whether Menlo is installed and otherwise uses the system's monospace font.

## 2.0.14

- Explainer sketches: fixed style – full-window black canvas, visual explanation in the center, 1 px white lines (important red, unimportant grey), 6 px dots, all text in Menlo 13 px (same as the code) in white or red. The code underneath shows only the one function to understand, in Menlo with syntax colors, directly on the black background. Explainer sketches are always animated, so the user sees how the values behave; holding the mouse can take over a value. Template rewritten (angle and radius example).
- Explaining a p5.js function (build and challenge mode): a short description plus a code panel with the syntax, parameters (type, meaning, range) and return value, for the project's p5.js version – then the explanation in context.

## 2.0.13

- Explainer sketches: the relevant p5.js code is always shown underneath the canvas, read from the running function itself (new template `skills/build/references/explainer-template.html`).

## 2.0.12

- Build mode: the plan and code checkpoints are always separate replies again. The code checkpoint shows the actual code with a short explanation of the important lines before asking "Ready to implement?"; checkpoint questions are never combined in one panel (panels are only for design details).

## 2.0.11

- Build mode, beginners: concepts with a spatial or time structure are explained with a small text diagram; the understanding check also offers **Show it to me as a sketch** – a small, separate explainer sketch in `.masterclass/explain/` that shows the concept in motion.
- Build mode, design decisions: ideas stay open questions; design details are now asked as button questions with neutral options only (the user's own values, a neutral number scale, the p5.js default, either/or from the user's own words), collected in one panel per step (up to 4 questions, then a second panel) instead of one question after another.
- Value ranges: the first time a function or concept with a typical range appears (e.g. noise() 0.0–1.0, lerp() amount 0.0–1.0, alpha 0–255, HSB hue 0–360), the AI states the range and unit – in explanations, plans, quizzes and design questions – and adds it to the notes.
- Course libraries: for physics (matter.js), typography / fonts (opentype.js), advanced Bézier operations (paper.js), sound (p5.sound.js), speech recognition (p5.speech.js) and machine learning (ml5.js), build mode offers exactly these libraries – still only with a concrete reason, a p5.js version check and the user's consent. Also added to the AGENTS.md template.

## 2.0.10

- Build mode: after the first setup (and when choosing "Something new"), a very short explanation of the four steps (Idea, Plan, Code, Explain), ending with the question "What should we build together?".
- Build mode, after an implementation: the explanation matches the experience level, the AI says what it added to the notes, and checks understanding – beginners get a quiz question per new concept (with "Skip quiz"), intermediate users are asked whether each concept is clear (with an optional quiz question), advanced users get one short check. "Explain differently" is always offered. Replaces the old optional quick checks.

## 2.0.9

- Challenge mode: after a solved challenge with missing comments or formatting issues, "What next?" offers **Tidy up** – the AI adds the comments and fixes the formatting in the user's files, without changing what the code does, and lists what it changed.

## 2.0.8

- Challenge mode: completion depends on functionality only. Missing comments, formatting or style points are mentioned as tips but never block a solved challenge; "Done when" criteria never ask for comments or style.

## 2.0.7

- Challenge mode, "help me": from the second hint on, a hint may include one short, generic syntax example (how a function or construct is written) – never the solution or a part of it that can be pasted in.

## 2.0.6

- `new-project`: the p5.js version question now lists 1.x first, then 2.x.
- README: shorter wording for the Claude Code install scope.

## 2.0.5

- `new-project`: if the open folder is empty (hidden files ignored), asks whether to use that folder – no name question, the folder name becomes the title – or to create a new project folder inside it (asks for the name as before).
- Claude Code: the recommended install scope is now **Install for you** (user scope), so masterclass is available in all projects – the same as in Codex and Copilot. README and the new-project finish message updated.

## 2.0.4

- Challenge mode: the final review now ends with a short, motivating sentence and one emoji (from a fixed set), matched to what the user achieved.

## 2.0.3

- Setup questions: options now run from the most guidance to the least, like Experience Level – Checkpoints: Frequent → Normal → Light; Design Decisions: Always ask → Fill small details → Neutral placeholders. The recommended options stay in the middle.

## 2.0.2

- `new-project` now also creates an empty `assets/` folder.

## 2.0.1

- Design placeholders setup question: options now run from fewest to most questions (Neutral placeholders → Fill small details → Always ask), with the recommended Fill small details in the middle – the same pattern as Checkpoints.
- Profile settings renamed to **Experience Level**, **Checkpoints** and **Design Decisions** (formerly "Level" and "Design placeholders"). Older profiles are updated automatically on the next start; values stay the same.

## 2.0.0

- **Renamed commands:** `learn` is now **`build`** (build mode – the AI codes with you) and `coding` is now **`challenge`** (challenge mode – you write the code yourself).
  - Claude Code: `/masterclass:build`, `/masterclass:challenge`
  - Codex: `$masterclass:build`, `$masterclass:challenge`
  - Copilot Chat: `/masterclass build`, `/masterclass challenge`
- Renamed phrases: "pause learning" → "pause build", "stop coding" → "stop challenge".
- Your profile, learning notes and challenge protocols in `.masterclass/` keep working unchanged.

## 1.4.1

- Coding mode goes straight to the challenge choice: no summary of the project before the three options.

## 1.4.0

- Coding mode writes no files during a challenge: protocol, overview and notes are written once, when the challenge ends (solved, skipped or paused) – fewer permission prompts.
- Coding mode no longer talks about note taking or protocols in the chat.
- No more `challenge-start/` copy: the start state of the code is kept in the conversation.

## 1.3.3

- Challenge protocols use running numbers instead of dates and times, so no terminal command (and no permission prompt) is needed.

## 1.3.2

- When you solve a coding challenge, you first get a review in the chat: what you did, what's good, what could be better, alternative solutions and the concepts practiced. Only then you're asked whether to do a new challenge or stop.

## 1.3.1

- Coding mode offers three equally difficult challenges matched to your profile level (no more warm-up / stretch tiers).
- Clearer assignments: one goal each, with file, function and the observable result, in plain words.

## 1.3.0

- New **coding mode** (`/masterclass:coding`): you write the code yourself. The AI reads your project, suggests three challenges, and supports you with "check code", "help me" (hints, never code) and "solve it" (solution in the chat only). It never edits your project files.
- Every challenge gets a protocol in `.masterclass/challenges/` (task, checks, hints, solution, timestamps) with a short review at the end; `challenges.md` lists all challenges. Unfinished challenges can be continued in a new chat.
- In an empty project, coding mode asks you to open an example project first.
- The AGENTS.md template mentions coding mode in its "Learning Mode" section.

## 1.2.1

- Quiz and review questions vary the position of the correct answer and use plausible wrong answers, so there's no pattern to spot.

## 1.2.0

- The marketplace is now called `schultzschultz`, so the plugin shows up as `masterclass@schultzschultz`.
- **Reinstall required:** remove the plugin and the old `masterclass` marketplace once, then add `marcschultz/masterclass` again and install `masterclass@schultzschultz`. Your learning notes are not affected.

## 1.1.3

- New description for the "Intermediate" level in the setup: "I’m comfortable modifying code and have used p5.js occasionally."

## 1.1.2

- Open questions use a plain text field where the tool offers one (Copilot Chat); in Claude Code they are asked as plain chat text.

## 1.1.1

- Open questions (e.g. the project name in `new-project`) are asked as plain chat text instead of a button dialog with placeholder options.

## 1.1.0

- Learning notes are organized by topic (16 fixed topics, e.g. Drawing & color, Transformations, Typography).
- Older notes without topics are sorted into topics automatically, without losing any line.
- Review can focus on one topic.

## 1.0.0

First public release.

- Learning mode with checkpoints (idea, design, code, explain), started on purpose with `learn`.
- Creative ownership: all design decisions stay with you; design placeholders as a profile setting.
- p5.js first: HTML/CSS UI panel decoupled from the canvas; browser APIs and new libraries only with a reason.
- p5.js 1.x and 2.x support with version detection and migration notes.
- Course code style and explanation depth by level.
- Commands: `learn`, `reset`, `new-project`.
- Works with Claude Code, Codex and VS Code Copilot Chat.
