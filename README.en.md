<div align="center">
  <img src="icons/personal-polish-icon.png" alt="personal-polish" width="220">

  <p><strong>Turn your writing habits into cards a model can follow.</strong></p>
  <p>Extract scenario-specific style cards from your own texts, then write and polish in that voice without the AI tone.</p>

  <p>
    <a href="README.md">简体中文</a> ·
    <a href="SKILL.md">SKILL.md</a> ·
    <a href="docs/blog-zh.md">Design notes (Chinese)</a> ·
    <a href="https://www.manueld.me/index.php/archives/739/">Original post (Chinese)</a>
  </p>

  <p>
    <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-2f7d4f?style=flat-square">
    <img alt="Format: Markdown" src="https://img.shields.io/badge/format-Markdown-1f2328?style=flat-square">
    <img alt="Model agnostic" src="https://img.shields.io/badge/model-agnostic-4c6ef5?style=flat-square">
    <img alt="Language: Chinese" src="https://img.shields.io/badge/lang-zh--CN-d9483b?style=flat-square">
  </p>
</div>

`personal-polish` is a Markdown-only Agent Skill. It has no plugin, SDK, or model-specific dependency. It learns reusable scenario style cards from your past writing, then writes or polishes strictly against the selected card while removing the defensive hedging and baseless grandiosity that models tend to add.

## What it fixes

Models writing Chinese run into two recurring problems.

GPT-style models hedge. A simple judgment arrives with half a sentence of disclaimer: "It is worth noting that this is not absolute", "to some extent", "results vary from person to person". The sentence looks thorough, but it commits to nothing.

Gemini-style models overcorrect in the other direction. A routine improvement becomes a "milestone" or a "fundamental shift"; one observation becomes "not merely an exploration, but a profound reflection on the future". The facts stay the same; the tone takes off first.

Neither problem is grammatical. Both are failures of force: hedging where a call should be made, inflating where the sentence should stop. Editing these lines one by one often costs more than rewriting them.

`personal-polish` turns the problem into three checkable layers — word, syntax, and structure — and teaches the model how you actually write before it touches the page.

## What it does

| Capability | What happens |
| --- | --- |
| Learn incrementally | Reads the corpus piece by piece and extracts six observable traits: sentence length and rhythm, transition habits, stance, preferred and avoided words, hard bans versus flexible exceptions, punctuation and layout. Results merge into an existing card or create a new scenario card |
| Write from a card | Picks the scenario card first, then follows its person, sentence length, transitions, and banned moves. Facts, numbers, and quotes stay untouched |
| Remove AI tone | Clears defensive filler, mechanical triads, grand openings, and empty uplift across the three layers |
| Run anywhere | Every rule is Markdown, so Codex, Claude Code, DeepSeek Harness, and plain chat models can all read it |

## How it works

![personal-polish workflow: personal writing samples become scenario style cards; the agent loads a card and the de-AI guidelines, then returns the polished text](assets/workflow.png)

The full loop:

1. Give the agent articles, notes, or links. It breaks each piece into observable traits.
2. After you approve the result, those traits are written into `profiles/<scene>.md` as a scenario style card.
3. On the next writing or polishing task, the agent lists the existing cards and asks you to pick one.
4. It loads the core style card plus `references/de-ai-guidelines.md`, then applies the conflict order below.
5. By default it returns only the final body text. Ask for the red-line audit table if you need a change log.

### Human-Agent Flow

```mermaid
flowchart TB
  subgraph USER["User · Actions"]
    U1["Provide samples: articles / notes / links"]
    U2["Decide placement: merge or create card"]
    U3["Send draft to polish or writing topic"]
    U4["Pick target scenario style card"]
    U5["Review final text (optional: request audit table)"]
  end

  subgraph AGENT["Agent · Workflow"]
    A1["Workflow A: close-read & extract 6 trait groups"]
    A2["Compare against profiles/, propose placement (wait)"]
    A3["Write or update profiles/&lt;scene&gt;.md"]
    A4["Workflow B: scan profiles/ and list cards"]
    A5["Load core card + de-ai-guidelines.md (+ excerpts if long)"]
    A6["Rewrite by conflict order & check 3-layer red lines"]
  end

  U1 -->|"writing samples"| A1 --> A2
  A2 -->|"trait summary + proposal"| U2
  U2 -->|"confirm write"| A3

  U3 -->|"draft / topic"| A4
  A4 -->|"card list"| U4
  U4 -->|"selected card"| A5 --> A6
  A6 -->|"final body text"| U5
```

## Repository layout

```text
personal-polish/
├─ SKILL.md                        # Entry point: pick a card, build a card, polish, export
├─ agents/
│  └─ openai.yaml                  # Skill metadata for Codex / OpenAI clients
├─ references/
│  ├─ de-ai-guidelines.md          # Anti-hedging, anti-exaggeration, de-AI rules
│  ├─ style-extraction.md          # Close-reading and six-trait extraction process
│  └─ style-card-template.md       # Scenario style-card template
├─ profiles/
│  └─ README.md                    # Put your own scenario cards here
├─ icons/                          # Skill icon
├─ assets/
│  └─ workflow.png                 # Workflow diagram
└─ docs/
   └─ blog-zh.md                   # Design notes (archived blog post)
```

## Design decisions

### Each style card has two halves

The top half of `profiles/<scene>.md` is a 200–450 character core card, loaded on every polishing task. The bottom half holds long-form reference excerpts, loaded only for texts over roughly 800 characters or when the user asks for them.

Short edits are not pulled off course by sample prose, while long pieces still get a real rhythm sample. The core card is deliberately self-contained: you can paste it into a chat model without the rest of the repository.

### Two points where the agent must stop and ask

- Before writing or polishing, it scans `profiles/` and asks which card to use.
- After reading new material, it compares the material against existing cards and recommends either updating a specific card or creating a new one. Nothing is written until the user decides.

Style is personal. The model should not decide on its own whether a paragraph sounds like you.

### Conflict order

Original facts and evidence strength > the user's stated purpose and selected card > de-AI rules > the original sentence order and wording.

Polishing may not change facts or causality for the sake of flow, and "possibly related" may not become "caused".

### Body text only by default

Process notes and audit tables dilute the result. Only when the user explicitly asks for a trace does the agent append the red-line audit table, recording each change as word / syntax / structure, paragraph number, and delete / rephrase / keep-with-reason.

## Quick start

### In an agent

Put the whole `personal-polish/` directory into your client's skills directory. For clients that support Agent Skills:

```bash
git clone https://github.com/AWildFunny/personal-polish.git
mkdir -p ~/.agents/skills
cp -r personal-polish ~/.agents/skills/
```

Keep the directory name `personal-polish`; the relative links in `SKILL.md` resolve against that level. For project-level use, put it in the project's skills directory or point the agent at the repository's `SKILL.md`.

### With a chat model

No installation needed. Upload or paste three pieces:

- `SKILL.md`
- `references/de-ai-guidelines.md`
- the `profiles/<scene>.md` card you want to use

If you have no card yet, start with the first two and let the model polish against the general rules. For long texts, also include the "long-form reference excerpts" section from the card.

### Things you can say

- Build a card: `Read these articles, learn my style, and create a scenario card.`
- Polish: `Polish this paragraph in my style. Body text only.`
- Long text: `Rewrite this tutorial with the blog-tech card. Keep every command and error message.`
- Export: `Turn the blog-essay core card and the de-AI rules into one prompt I can paste into a chat model.`

## Before and after

The three rows below are illustrative, not fixed templates.

| Layer | Typical AI phrasing | After this skill |
| --- | --- | --- |
| Word | In the current context, we need to empower the business loop through multi-dimensional levers | Which steps are stuck right now? Fix the most expensive one first |
| Syntax | This is not merely a tool upgrade, but a reshaping of how the team collaborates | Switching tools mainly cut the time we spent passing files around |
| Structure | First… second… last…, three symmetrical points and an uplifting closing line | State the conclusion and the cost, skip the padding, skip the outlook |

## Field test: 100 blog posts

The workflow was first run end to end on 100 posts from [manueld.me](https://www.manueld.me). The full write-up is in the [design notes](docs/blog-zh.md).

Two rounds of noise filtering came first:

- One research post was drafted by a large model, and the post says so. It was removed as a whole so the model's symmetrical parallelism would not be learned as a personal habit.
- 16 of the 100 posts were econometrics, operations research, or party-class review notes. Eleven of them were full of Obsidian shorthand — `=>`, `==highlight==`, `is/of` — and textbook definitions, with almost no natural sentence structure. They were left out of the regular writing cards.

The remaining hand-written material was read in batches and split into three non-overlapping cards:

| Card | Scenario | Posts |
| --- | --- | --- |
| `blog-essay.md` | Personal essays and cultural commentary | 42 |
| `blog-analysis.md` | Deep analysis, field research, reading notes | 17 |
| `blog-tech.md` | Technical practice and troubleshooting tutorials | 24 |

The author's personal cards are not published; `profiles/` contains only the README. The process is independent of whose corpus it runs on.

## Limitations

1. **Dirty corpus, dirty card.** Unmarked AI drafts or large copied passages distort the extracted "personal habit". Filter the corpus by hand or by rule before building a card.
2. **Small models miss items.** When a smaller model has to satisfy both the core card and the three red-line layers, it occasionally drops an avoided word or falls back into a symmetrical three-point summary. Asking for the audit table catches this, at the cost of a slower response and a longer context.
3. **Multi-card fusion is not implemented.** For a piece that mixes technical breakdown with personal commentary, you still have to name one primary card and add local instructions. The model will not weight several cards automatically.
4. **Chinese-first.** The rules, examples, and word lists were assembled for Chinese writing. English and Traditional Chinese usage have not been tested separately.

## FAQ

**Does it need dependencies?**

No. The skill is Markdown files and a directory convention. There are no scripts, API calls, or third-party packages.

**Does it upload my writing?**

The skill itself does not touch the network; it only reads and writes local files. Whether your text leaves your machine depends on the model client you use and its privacy settings.

**Why not just write one system prompt?**

A single prompt can remove some AI tone, but style needs to be split by scenario, updated as new material arrives, and portable to a chat model. Cards handle reuse and versioning; a prompt does not.

**Can I use it with an empty `profiles/`?**

Yes. Load `SKILL.md` and `references/de-ai-guidelines.md`, and it will polish against the general rules without pretending to know your personal style.

**Can I combine several cards?**

You can combine a primary card with local instructions, but automatic weighting is not implemented. For mixed genres, tell the agent which card leads.

## Contributing

Issues and pull requests are welcome. Useful directions:

- More Chinese "AI tone" samples, especially the habits of different model families
- New scenario templates, such as work reports, academic writing, or external communication
- English and Traditional Chinese adaptations
- Ideas for multi-card weighting

Please make sure submissions contain no private text or unauthorized corpus. If you change the workflow in `SKILL.md`, update both READMEs.

## License

Repository content is released under the [MIT License](LICENSE). `docs/blog-zh.md` is an archived blog post and follows the [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) notice on the original page.

The workflow diagram and icons were made by the author. Fork it, rewrite it, use it commercially; keep the copyright notice.

---

Questions? Open an issue, or leave a comment on the [original post](https://www.manueld.me/index.php/archives/739/).
