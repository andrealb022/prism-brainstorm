<p align="center">
  <img src="assets/icon-256.png" width="96" alt="Prism Brainstorm icon">
</p>

<h1 align="center">Prism Brainstorm</h1>

<p align="center">
  A brainstorming skill for AI agents: <b>generate lots of ideas</b>, or <b>turn a vague idea into an agreed plan</b> before anything gets built.
  <br>
  Works with Claude (claude.ai, Desktop, Claude Code) and any agent that supports the open Agent Skills format.
</p>

<p align="center">
  <a href="#english">English</a> · <a href="#italiano">Italiano</a>
</p>

<p align="center">
  <a href="https://github.com/andrealb022/prism-brainstorm/actions/workflows/ci.yml"><img src="https://github.com/andrealb022/prism-brainstorm/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license">
</p>

<p align="center">
  Part of <a href="https://github.com/andrealb022/skills"><b>andrealb022/skills</b></a>, a catalog of agent skills for everyday work and life.
</p>

---

## English

### Why "Prism"?

A prism splits one beam of light into many colours, and a lens brings them back
into focus. The skill works the same way: first it **opens up** an idea into
many options, then it **narrows them down** into one clear plan.

### Why

AI agents are eager builders. Ask for "a website for my gym" and you often get
a finished page built on guesses. Ask for "some ideas" and you get ten variations
of the same one. **Prism Brainstorm** gives the agent a facilitator's playbook:

| Mode | When | What you get |
|---|---|---|
| **Diverge** | "brainstorm names / ideas / ways to…" | 15–25 genuinely different ideas from several creative lenses, grouped into themes, plus a top-3 shortlist with risks and a cheap way to test each |
| **Converge** | "I want to build / launch / organise X" with unclear goals | Focused questions (one at a time, each with a reason), regular summaries, 2–3 approaches with a recommendation, then a short **brief** you approve before any work starts |
| **Skip** | The task is already clear | Nothing. The agent just does the work, without unnecessary questions |

**What makes it different:**

- **Two modes**: real idea generation *and* requirement shaping, not just one.
- **Works on its own**: no other skills, servers or tools required.
- **Respects your time**: a question budget, a "ready to propose?" check, and an
  opt-out ("just do it") that the agent honours.
- **Uses native tools when they exist**: multiple-choice question widgets,
  subagents for the brief review, and inline diagrams. Falls back to plain text
  everywhere else.
- **Not just for software**: works for events, businesses, content, a home
  renovation and more.
- **Speaks your language**: it replies in the language you write in.
- **Tested**: ships with test cases you can run with `claude plugin eval`.

### Installation

<details open>
<summary><b>Claude Code: plugin (recommended)</b></summary>

```text
/plugin marketplace add andrealb022/skills
/plugin install prism-brainstorm@andrealb022-skills
```

The first command adds the [whole catalog](https://github.com/andrealb022/skills),
so you can install the other skills from it later.

Run it with `/prism-brainstorm:prism-brainstorm`, or simply ask to brainstorm and Claude
will pick it up.
</details>

<details>
<summary><b>Claude Code: manual copy</b></summary>

```bash
git clone https://github.com/andrealb022/prism-brainstorm.git
mkdir -p ~/.claude/skills
cp -r prism-brainstorm/skills/prism-brainstorm ~/.claude/skills/
```

For a single project, copy it to `.claude/skills/` in that repository instead.
</details>

<details>
<summary><b>claude.ai and Claude Desktop</b></summary>

1. Download `prism-brainstorm.zip` from the [latest release](https://github.com/andrealb022/prism-brainstorm/releases/latest).
2. Make sure **Code execution and file creation** is enabled in *Settings → Capabilities*.
3. Go to *Customize → Skills*, click **+**, then **Create skill → Upload a skill**, and choose the zip.
4. Toggle the skill on.
</details>

<details>
<summary><b>Cursor, Codex, Gemini CLI, Copilot and other agents</b></summary>

Using the open [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add andrealb022/prism-brainstorm        # current project
npx skills add andrealb022/prism-brainstorm -g     # all projects
```
</details>

<details>
<summary><b>Agensi: one-click install</b></summary>

Prism Brainstorm is also on [Agensi](https://agensi.io), the skill marketplace for
Claude Code, Codex, Cursor and other agents. Install it from there and new
versions reach your agent automatically.
</details>

### Usage

Just talk normally. For example:

- *"Brainstorm names for a habit-tracking app for students."* → **Diverge**
- *"I run a climbing gym and weekday mornings are empty. Ideas?"* → **Diverge**
- *"I want to organise a charity football tournament."* → **Converge**
- *"Let's brainstorm a sharing feature for my Flask to-do app."* → **Converge**

You can say *"just do it"* at any point to skip the questions.

### How it works

```text
request ──► pick mode ─┬─► Diverge: frame → 15-25 ideas (3+ lenses) → themes → top 3 → you choose
                       │                                                   │
                       │                                   develop one ◄───┘
                       ▼
                    Converge: read context → 1 question at a time → playback
                              → readiness check → 2-3 approaches → brief
                              → builder review → ✅ your approval → hand-off
```

### Repository layout

```text
.claude-plugin/          plugin + marketplace manifests, icon
skills/prism-brainstorm/
├── SKILL.md             the skill
├── references/          idea lenses, brief template, review prompt, examples
└── evals/               test cases (not included in the zip)
scripts/
├── validate.py          checks name, description length, portability, links
└── package.sh           builds dist/prism-brainstorm.zip for claude.ai
```

### Development

```bash
python3 scripts/validate.py        # static checks (also run in CI)
./scripts/package.sh               # build dist/prism-brainstorm.zip
cd skills/prism-brainstorm && claude plugin eval .   # run the test cases (Claude Code)
```

To publish a release with the zip attached, push a tag: `git tag v1.0.0 && git push --tags`.

Contributions are welcome. Open an issue with a conversation where the skill
behaved badly. Those make the best new test cases.

### License

[MIT](LICENSE) © andrealb022

---

## Italiano

### Perché "Prism"?

Un prisma scompone un raggio di luce in tanti colori, e una lente li rimette a
fuoco. La skill fa lo stesso: prima **apre** un'idea in tante possibilità, poi
le **stringe** in un unico piano chiaro.

### Perché serve

Gli agenti AI hanno fretta di costruire. Chiedi "un sito per la mia palestra" e
spesso ottieni una pagina finita, basata su ipotesi. Chiedi "qualche idea" e ne
ricevi dieci che sono variazioni della stessa. **Prism Brainstorm** dà all'agente il
metodo di un facilitatore:

| Modalità | Quando | Cosa ottieni |
|---|---|---|
| **Diverge** | "fammi un brainstorming di nomi / idee / modi per…" | 15–25 idee davvero diverse, nate da più tecniche creative e raggruppate per temi, più le 3 migliori con i rischi e un modo economico per testarle |
| **Converge** | "voglio creare / lanciare / organizzare X" ma gli obiettivi non sono chiari | Domande mirate (una alla volta, ognuna con il suo perché), riepiloghi periodici, 2–3 approcci con una raccomandazione, poi un breve **documento di progetto** da approvare prima di iniziare |
| **Salta** | La richiesta è già chiara | Niente: l'agente esegue senza domande inutili |

**Cosa la rende diversa:**

- **Due modalità**: generazione di idee vera *e* definizione dei requisiti.
- **Autonoma**: non richiede altre skill, server o strumenti.
- **Rispetta il tuo tempo**: un budget di domande, un controllo "ne so
  abbastanza?", e se dici "fai tu" l'agente procede.
- **Usa gli strumenti nativi quando ci sono**: domande a scelta multipla,
  subagent per la revisione del documento e diagrammi inline. Altrimenti
  funziona in semplice testo.
- **Non solo software**: va bene anche per eventi, attività, contenuti,
  ristrutturazioni.
- **Parla la tua lingua**: risponde nella lingua in cui scrivi.
- **Testata**: include casi di test eseguibili con `claude plugin eval`.

### Installazione

<details open>
<summary><b>Claude Code: plugin (consigliato)</b></summary>

```text
/plugin marketplace add andrealb022/skills
/plugin install prism-brainstorm@andrealb022-skills
```

Il primo comando aggiunge l'[intero catalogo](https://github.com/andrealb022/skills),
così in seguito puoi installare da lì anche le altre skill.

Si avvia con `/prism-brainstorm:prism-brainstorm`, oppure basta chiedere un brainstorming e
Claude la usa da solo.
</details>

<details>
<summary><b>Claude Code: copia manuale</b></summary>

```bash
git clone https://github.com/andrealb022/prism-brainstorm.git
mkdir -p ~/.claude/skills
cp -r prism-brainstorm/skills/prism-brainstorm ~/.claude/skills/
```

Per un solo progetto, copiala invece in `.claude/skills/` dentro quel repository.
</details>

<details>
<summary><b>claude.ai e Claude Desktop</b></summary>

1. Scarica `prism-brainstorm.zip` dall'[ultima release](https://github.com/andrealb022/prism-brainstorm/releases/latest).
2. Controlla che **Esecuzione di codice e creazione di file** sia attiva in *Impostazioni → Funzionalità*.
3. Vai in *Personalizza → Skill*, clicca **+**, poi **Crea skill → Carica una skill** e scegli lo zip.
4. Attiva la skill.

(I nomi dei menu possono variare leggermente se l'interfaccia è in inglese:
*Settings → Capabilities*, *Customize → Skills*.)
</details>

<details>
<summary><b>Cursor, Codex, Gemini CLI, Copilot e altri agenti</b></summary>

Con la [skills CLI](https://github.com/vercel-labs/skills) open source:

```bash
npx skills add andrealb022/prism-brainstorm        # progetto corrente
npx skills add andrealb022/prism-brainstorm -g     # tutti i progetti
```
</details>

<details>
<summary><b>Agensi: installazione in un clic</b></summary>

Prism Brainstorm è anche su [Agensi](https://agensi.io), il marketplace di skill per
Claude Code, Codex, Cursor e altri agenti. Installala da lì e le nuove
versioni arrivano all'agente in automatico.
</details>

### Come si usa

Basta scrivere in modo naturale, per esempio:

- *"Fammi un brainstorming di nomi per un'app di abitudini per studenti."* → **Diverge**
- *"Ho una palestra di arrampicata e la mattina è vuota. Idee?"* → **Diverge**
- *"Vorrei organizzare un torneo di calcetto di beneficenza."* → **Converge**
- *"Ragioniamo su una funzione di condivisione per la mia app Flask."* → **Converge**

In qualsiasi momento puoi dire *"fai tu"* per saltare le domande.

### Sviluppo

```bash
python3 scripts/validate.py        # controlli statici (eseguiti anche in CI)
./scripts/package.sh               # crea dist/prism-brainstorm.zip
cd skills/prism-brainstorm && claude plugin eval .   # esegue i casi di test (Claude Code)
```

Per pubblicare una release con lo zip allegato basta creare un tag:
`git tag v1.0.0 && git push --tags`.

I contributi sono benvenuti. Apri una issue con una conversazione in cui la
skill si è comportata male: sono i migliori nuovi casi di test.

### Licenza

[MIT](LICENSE) © andrealb022
