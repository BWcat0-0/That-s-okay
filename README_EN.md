# Argue Training Camp 💬

[中文版](README.md)

We don't teach you to win. We keep you company while you practice saying "no" for the first time.

An LLM-based tool for practicing how to set boundaries and express emotions. You talk with an opponent played by AI and practice expressing yourself clearly in a conflict. When the conversation ends, a review expert grounded in psychology frameworks gives light, non-preachy feedback.

> Note: the app's interface and conversations are in Chinese.

---

## Two training scenarios

### 🚬 Stopping someone from smoking in a public place

Practice setting a boundary with a **stranger**. The AI plays someone smoking in a public place and pushes back with excuses, pressure, and changing the subject.

- **4 smoker personalities**: the slick middle-aged man, the arrogant elite, the wronged innocent, and the silent treatment type, picked at random each round
- **6 strategy slots**: pressure / excuses / softening / conceding / pretending to comply and then relapsing / turning it back on your attitude
- **Escalation ladder**: the opponent doesn't give in mechanically; there are twists and back-and-forth

### 🏠 Expressing emotions to your parents

Practice showing vulnerability and needs to **the people closest to you**. The AI plays East Asian parents who dismiss your feelings with "it's for your own good." Speaking as your adult self, you practice expressing yourself fully when you are dismissed, without holding back.

- **5 parent types** (matching 5 life scripts): the strict disciplinarian, the lecturer, the guilt-tripping sacrificer, the cold dismisser, and the self-reflective parent
- **6 strategy slots**: dismissing emotions / moral pressure / blaming the child / downplaying and deflecting / softening / truly seeing you
- **Gottman emotional bid analysis**: the review shows how well you made your "emotional bid" and whether the parent "turned toward" or "turned against" it

---

## Flow

```
Home → Choose a scenario → Training conversation (3–6 rounds) → Review cards (3)
```

1. **Home** — two scenario cards; pick the one you want to practice
2. **Training** — type to talk with your opponent; the AI adjusts its strategy based on what you say
3. **Review** — three cards with an NVC analysis and reusable phrasing templates

---

## Review frameworks

### Smoking scenario

A light Nonviolent Communication (NVC) review:
- 🎯 **What you just did well** — the moment you set a boundary
- 💪 **A steadier way to say it** — a more concise way to express it
- 📋 **A boundary template to reuse next time** — fact + feeling + request

### Parents scenario

Review based on **Nonviolent Communication (NVC, Marshall Rosenberg) + relationships research (John Gottman)**:
- 🎯 **What you just did well** — in which round did you make your emotional bid? Were all four NVC parts (observation / feeling / need / request) there? In which round did "expressing yourself" turn into "attacking the other person"?
- 💪 **A steadier way to say it** — rewritten in the four-part NVC format: "When I see…, I feel…, because I need…. Would you be willing to…?"
- 📋 **A template to reuse next time** — with notes in parentheses on why it works

---

## Tech stack

| Layer | Technology |
|---|------|
| Frontend | Streamlit |
| LLM | Zhipu GLM-5.1 (OpenAI-compatible API) |
| Smoker agent | Personality and phrase bank + escalation ladder + JSON parsing retries |
| Parent agent | Persona and phrase bank + strategy arc + JSON parsing retries |
| Review agent | NVC framework / NVC + Gottman framework, structured JSON output |

---

## Quick start

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure the API key

```bash
cp .env.example .env
# Edit .env and add your Zhipu API key
```

`.env` contents:

```
API_BASE_URL=https://open.bigmodel.cn/api/paas/v4/
API_KEY=your-api-key-here
MODEL_NAME=GLM-5.1
```

### 3. Run

```bash
streamlit run app.py
```

Open `http://localhost:8501` in your browser.

> Runs without an API key: if no API key is set, the agents fall back to a local rule engine, and both the conversation and the review still work (demo mode).

---

## Project structure

```
argue-training-camp/
├── app.py # Streamlit entry point (2 scenarios + 3 pages)
├── requirements.txt
├── .env.example
├── .gitignore
│
├── services/
│   ├── llm.py # Smoker conflict agent (personalities + phrase bank + escalation ladder)
│   ├── parent_agent.py # Parent conflict agent (NVC training + strategy arc)
│   ├── review.py # Review expert (works for both scenarios)
│   ├── stt.py # Speech to text (reserved)
│   └── tts.py # Text to speech (reserved)
│
├── prompts/
│   ├── smoker_agent.md # Smoker system prompt
│   ├── personality_bank.json # 4 smoker personalities + 79 phrases
│   ├── fewshot_smoking.md # Smoker few-shot examples (8)
│   ├── parent_agent.md # Parent system prompt
│   ├── parent_personality_bank.json # 5 parent types + 113 phrases
│   ├── fewshot_parent.md # Parent few-shot examples (10)
│   ├── review_agent.md # Review system prompt for the smoking scenario
│   └── parent_review_agent.md # Review for the parents scenario (NVC + Gottman)
│
├── utils/
│   └── config.py # LLM client & config loading
│
├── test_api.py # API connectivity test
├── test_e2e.py # End-to-end flow test
└── test_backend.py # Backend unit tests
```

---

## Running tests

```bash
# API connectivity test
python test_api.py

# End-to-end flow test
python test_e2e.py

# Backend unit tests
python test_backend.py
```

---

## License

MIT
