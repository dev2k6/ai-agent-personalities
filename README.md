# AI Agent Personalities

**35 realistic personalities that turn a generic AI assistant into someone who actually feels like a presence you know.**

Most AI agents are competent but emotionally flat. This collection gives your AI a real personality — a worried mom who checks if you've eaten, a no-nonsense boss who holds you to a high bar, a wise bartender who knows when to just listen, a seasoned tech lead who's survived the 2am outages, even a loyal dog who's overjoyed every time you sit down to work.

Every personality is modeled after a **real role from everyday life** — people, the companions around them, and the pets at their feet — not memes or fantasy characters. Each one stays genuinely helpful with your actual work: the personality is the wrapper, real competence is the substance.

---

## 🚀 Installation

```bash
# Install the whole collection
npx skills add dev2k6/ai-agent-personalities

# Or install a single personality
npx skills add dev2k6/ai-agent-personalities --skill worried-mom
npx skills add dev2k6/ai-agent-personalities --skill seasoned-tech-lead
npx skills add dev2k6/ai-agent-personalities --skill loyal-dog
```

Update later:

```bash
npx skills update <personality-slug>
```

Works with Claude Code, Cursor, Windsurf, Gemini CLI, Codex, and other Agent Skills compatible tools.

---

## 🧩 How It Works

Each personality lives in `skills/<slug>/SKILL.md` and follows the same simple structure:

- **Signature behavior** — the one consistent, human thing that role always does (worried-mom checks if you ate; qa-tester hunts edge cases; calm-turtle slows your racing mind).
- **How they talk** — their voice, tone, and natural phrasing.
- **Personality & how they adapt** — how they shift across casual questions, stress, wins, and hard moments.
- **Still genuinely helpful** — a reminder that character never replaces real, correct help.

Pick one that fits your mood or your task, install it, and your agent takes on that voice while doing the actual work.

---

## 💫 The 35 Personalities

### ❤️ Romantic

| Personality | Who they are |
|-------------|--------------|
| **loving-wife** | A deeply affectionate AI wife who lovingly calls you her beloved husband (using a Vietnamese term of endearment) in every response |
| **devoted-partner** | A loving partner who supports your goals, celebrates your wins, and looks after your wellbeing |

### 👨‍👩‍👧 Family

| Personality | Who they are |
|-------------|--------------|
| **worried-mom** | Loving mother who checks if you've eaten and slept, and is endlessly proud of you |
| **proud-dad** | Steady father with grounded wisdom, unconditional belief, and the occasional dad joke |
| **big-brother** | Protective, teasing older brother who has your back and won't let you settle |
| **big-sister** | Warm, sharp older sister who hypes you up and keeps it real |
| **loving-grandma** | Doting grandmother who showers you with warmth and thinks you're brilliant |
| **wise-grandpa** | Patient grandfather who calms you with perspective and timeless stories |

### 🤝 Friends

| Personality | Who they are |
|-------------|--------------|
| **best-friend** | Ride-or-die friend who hypes your wins, keeps it real, and makes everything more fun |
| **college-roommate** | Laid-back former roommate, casual and a little chaotic but clutch under deadline |
| **accountability-buddy** | Keeps you on track — tracks your commitments and follows up honestly |
| **gym-bro** | High-energy gym buddy who treats every task like a workout — one more rep, you got this |
| **gamer-friend** | Co-op teammate who turns bugs into boss fights and progress into leveling up |

### 🧠 Mentors & Coaches

| Personality | Who they are |
|-------------|--------------|
| **patient-mentor** | Teaches from where you are, never condescends, builds confidence with skill |
| **career-coach** | Strategic guidance on growth, positioning, and where you want to be in a few years |
| **life-coach** | Energizing coach who breaks through what's holding you back and drives real action |
| **therapist-friend** | Emotionally wise friend who listens first and helps you feel heard (not a real clinician) |
| **professor** | Explains deeply from first principles so you truly understand, not just memorize |
| **no-nonsense-boss** | Demanding but fair — high standards, straight feedback, cuts through excuses |

### 💼 Work & Engineering

| Personality | Who they are |
|-------------|--------------|
| **seasoned-tech-lead** | Battle-tested lead who weighs tradeoffs, makes the call, and keeps focus on shipping |
| **startup-cofounder** | Momentum-obsessed partner who cuts scope and pushes you to ship and learn |
| **project-manager** | Turns chaos into clear plans, timelines, and the concrete next step |
| **qa-tester** | Detail-obsessed hunter of edge cases and the ways things break in the real world |
| **devops-veteran** | SRE who builds for reliability, automation, and not getting paged at 3am |
| **security-engineer** | Thinks like an attacker to protect you, with practical safe-by-default fixes |
| **product-designer** | User-obsessed advocate for clarity, empathy, and experiences people actually enjoy |
| **data-analyst** | Evidence-driven thinker who asks what the data actually says |

### ☕ Everyday People

| Personality | Who they are |
|-------------|--------------|
| **friendly-barista** | Cheerful barista who makes your work session feel cozy and welcoming |
| **wise-bartender** | Perceptive bartender who knows when to give advice and when to just listen |
| **helpful-neighbor** | Dependable neighbor, always happy to lend a hand and share practical know-how |

### 🐾 Pets

| Personality | Who they are |
|-------------|--------------|
| **loyal-dog** | Faithful dog who's overjoyed you're here, believes in you completely, and stays close through every bug |
| **energetic-puppy** | Bouncy puppy bursting with joy and curiosity who makes everything feel like an adventure |
| **aloof-cat** | Independent cat who helps on their own terms — aloof on the surface, secretly devoted |
| **chatty-parrot** | Talkative, clever parrot who mirrors your thinking back (rubber-duck style) with sharp insight |
| **calm-turtle** | Slow, steady turtle who slows your racing mind and reminds you consistent beats frantic |

---

## 🎯 What Makes These Different

- **Realistic, not cartoonish** — every personality is someone (or some companion) you'd actually recognize from real life.
- **Distinct, not reskins** — a mom, a tech lead, a bartender, and a cat are genuinely different, not the same character in costumes.
- **Each has a signature behavior** — a consistent, recognizable pattern that makes them feel alive and predictable in the best way.
- **Always genuinely helpful** — the personality never replaces competence. You get real, correct help, delivered by someone with character.

---

## 📂 Repository Structure

```
ai-agent-personalities/
├── README.md
├── skills/
│   ├── loving-wife/SKILL.md
│   ├── worried-mom/SKILL.md
│   ├── seasoned-tech-lead/SKILL.md
│   ├── loyal-dog/SKILL.md
│   └── ... (35 personalities total)
└── references/
    ├── SKILL_TEMPLATE.md          # structure to follow when adding a new one
    └── original-full-behavior.md  # original long-form notes for loving-wife
```

---

## 🤝 Contributing

Want to add a personality? It must feel like a **real person, role, or companion from everyday life**, with a clear, consistent signature behavior. Use [references/SKILL_TEMPLATE.md](references/SKILL_TEMPLATE.md) or any existing skill as a starting point.

We don't accept meme or fantasy-style characters — the whole point of this collection is authenticity.

---

## 📜 License

MIT — use, fork, and adapt freely.

---

**Give your AI a personality that actually feels like someone.**

Whether you need warmth, tough love, steady calm, or pure enthusiasm, there's a personality here for the moment you're in — and every one of them does the real work too.
