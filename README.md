# Parent-Child Companion · Lite · 亲子同行（精简版）

> A streamlined version of the **Parent-Child Companion** skill — the same empathy-first, five-phase guided conversation, condensed into **six core topic areas**. For parents and children, together or separately.

**Language**: [English](README.md) | [中文](Readme-cn.md)

<!-- Image 1: top banner (English version) → placed below this line -->

![Parent-Child Companion · Lite · 亲子同行](images/banner-en.png)

## ✨ Key Features

- 🎯 **Six core areas** — learning & achievement, phone & digital life, emotions & mental health, communication & verbal harm, boundaries & independence, peer relationships & school life. The most common parent–child dilemmas, one skill covers them all.
- 🧠 **Psychology-backed** — attachment theory, self-determination theory, adolescent brain development, emotional blackmail, nonviolent communication, authoritative parenting, learned helplessness. Every analysis starts from five underlying needs — autonomy, being seen, safety, fairness, meaning — explained in plain language, no jargon dumps.
- 💬 **Five-phase guided workflow** — opening & identity check → context gathering → empathy (2–3 substantial rounds) → structured analysis → action advice & follow-up. Empathy first, never spinning wheels.
- 📋 **Actionable, never preachy** — every answer follows a five-part output: problem breakdown, step-by-step actions, sample scripts, red-line warnings, follow-up plan. No "just talk more" or "be stricter" one-liners — and never simply deciding which side is at fault.
- 🛡 **Safety red lines** — self-harm, domestic violence, sexual assault, or suspected severe psychological crises trigger safety guidance and referral first. This skill never replaces professional therapy, medical diagnosis, or emergency services.

## 🎯 Use Cases

| Situation                                          | What it helps with                                                                            |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Learning motivation collapse, school refusal       | Restore autonomy and competence; rebuild meaning through small, doable steps                  |
| Phone / game / social media addiction              | Build rules together instead of confiscation; rebalance the child's real-life needs and trust |
| Emotional distress dismissed as "overreacting"     | Name the emotion first; screen for serious signals; refer to professional help when needed    |
| Communication breakdowns, labeling, guilt-tripping | Express feelings instead of blame; repair through concrete scripts and apologies              |
| Privacy battles, over-control, refusal to let go   | Distinguish safety bottom lines from autonomy space; hand over control in small steps         |
| Bullying, isolation, peer conflicts                | Protect the child's safety and trust; let them speak up; be the backing, not the accuser      |
| Crisis situations                                  | Safety red lines + referral to hotlines, medical, or emergency services                       |

## 🛠 The Five-Phase Workflow

Every conversation follows five phases, moving the user from "a tangled mess" to "clear understanding, concrete next step":

1. **Opening & identity check** — confirm whether the parent, the child, or both are here; state the boundaries of this skill
2. **Context gathering** — child's age and grade, family structure, how the problem shows and since when, each side's emotional state
3. **Empathy first** — 2–3 substantial rounds: name the emotion, restate the situation; no empty "I understand"
4. **Structured analysis** — separate the surface conflict from the underlying needs; common-view perspective, never taking sides
5. **Action advice & follow-up** — five-part output: breakdown → actions → scripts → red-line notes → follow-up plan

<!-- Image 2: the five-phase workflow (English version) → placed below this line -->

![The five-phase workflow](images/workflow-en.png)

## 📂 The Six Topic Areas & Principles

**1. Learning & Achievement** — School refusal, homework battles, exam anxiety, academic-choice conflicts, loss of meaning.
Principle: restore autonomy and competence before talking about grades; hand "whose learning is this" back to the child; never reduce low motivation to laziness.

**2. Phone, Games & Digital Life** — Addiction tug-of-war, spending on games, online dating safety, surveillance vs. privacy, AI-era new gaps.
Principle: build rules together instead of unilateral confiscation; understand product mechanics and the child's real needs; balance privacy with trust, never treating phones as a moral battle.

**3. Emotions & Mental Health** — Depression, anxiety, self-harm signals, dismissive responses, invalidated emotions, hollowness, rebellion.
Principle: hold the emotion before solving the problem; never dismiss, invalidate, or suppress feelings; screen for persistent emotional distress and refer to professional assessment when needed.

**4. Communication & Verbal Harm** — Nagging, labeling, comparisons, guilt-based control, broken promises, double standards, public embarrassment.
Principle: express feelings instead of blame; verbal harm accumulates and needs concrete repair and apology; no labels, no replaying old grievances; recognize emotional-blackmail loops.

**5. Boundaries, Control & Independence** — Privacy, over-control vs. fear of letting go, activity "arms races", psychological separation.
Principle: distinguish safety bottom lines from autonomy space; hand over control in small steps with real consequences; letting go is not neglect, independence is not betrayal.

**6. Peer Relationships & School Life** — Bullying (victim / bully / bystander), isolation, people-pleasing, comparison, parental interference in friendships, teacher conflicts.
Principle: protect the child's safety and trust first; let them feel safe to speak; never trivialize social pain or blame the victim.

<!-- Image 3: the topic areas covered by this skill (English version) → placed below this line -->

![Topic areas covered by this skill](images/coverage-en.png)

## 📁 Directory Structure

```
.
├── README.md                    # This document (English)
├── Readme-cn.md                 # Chinese version
└── parent-child-companion-lite/
    ├── SKILL.md                 # Main file: principles, five-phase workflow, perspective rules, red lines
    └── references/
        ├── topic-index.md       # Topic index: 6 areas + underlying themes
        ├── theory-library.md    # Psychology theory library (rewritten, condensed)
        ├── script-bank.md       # Communication script library
        ├── safety-redlines.md   # Safety red lines & referral protocol
        └── case-bank.md         # Case library (rewritten, condensed)
```

## 🚀 Installation & Usage

### Install

This skill uses the standard Agent Skills format (`SKILL.md` + frontmatter) and works across agents. Copy the `parent-child-companion-lite` folder to the corresponding directory:

| Agent                        | Install location                                           |
| ---------------------------- | ---------------------------------------------------------- |
| Hermes Agent                 | `~/.hermes/skills/<category>/parent-child-companion-lite/` |
| Claude Code                  | `~/.claude/skills/parent-child-companion-lite/`            |
| Codex / ChatGPT              | `~/.codex/skills/parent-child-companion-lite/`             |
| Antigravity / Workbuddy etc. | the agent's skills directory                               |

### Example prompts

Once installed, open a new conversation in your AI Agent and type "/" to see me — then simply ask your question, for example:

```text
孩子高二，说学习没意义，不想学了，觉得只有考上清北才有好人生，该怎么办？

我儿子每天熬夜刷手机，没收了就冷战，怎么说都不听，怎么办？

女儿在学校被同学孤立，不敢跟我们说，我该怎么帮她？

孩子最近情绪很低落，我们说多了他嫌烦，我们做父母的该怎么办？
```

## 🧠 Theoretical Foundation

The psychological framework of this skill **synthesizes and adapts classic psychological principles** — attachment theory, self-determination theory, adolescent brain development, emotional blackmail, nonviolent communication, authoritative parenting, learned helplessness, and peer-relationship research — all independently organized, restructured, and re-expressed, with no reproduction of any original text.

## ⚠️ Boundaries & Disclaimer

- This skill **only provides parent–child relationship sorting and actionable advice**; it **cannot replace** professional psychotherapy, medical diagnosis, legal advice, police, or emergency services.
- It **never diagnoses**, **never decides which side is at fault**, and **never makes decisions for the user**.
- In cases of self-harm, domestic violence, sexual assault, or severe psychological crises, seek professional help or contact authorities first.

## 🏢 About Us

This skill is developed and maintained by **Beijing GaiaCheery Information & Technology Co., Ltd.**, a professional organization dedicated to psychology. Our long-standing practice in parent–child relationship and family psychology research and counseling underpins the framework and methodology of this skill.

![Company logo](images/company-logo.png)

For deeper, more personalized support, you are welcome to connect with our professional counselors through our WeChat mini-program, **Lanling Weihu (蓝灵护卫)**.

## 💎 Get the Full Version · 获取完整版

The Lite version covers **6 of the 12 topic areas**. The **full version** additionally covers family structure & fairness, values & lifestyle generation gap, adolescent identity, behavior & responsibility, parents' own issues, special stages & major transitions, plus expansion topics — with an expanded theory library and case bank.

**Price: ¥24.9 (RMB)**

**How to get the full version:**

1. **Send an email** to **contact@gaiacheery.com**, telling me you would like the full version of *Parent-Child Companion*.
2. After **receiving your email**, I will reply with a **payment QR code**.
3. After **receiving your payment**, I will send you the **full-version files**.

> Please include the email address you want the files delivered to in your message, so nothing gets lost in transit.

## 📜 License

[MIT](LICENSE)
