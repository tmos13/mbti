# MBTI Assessment

**A TMOS13 pack for conversational personality typing.**

No checkbox questionnaires. The pack asks situational questions,
you answer naturally, and it types you across all four MBTI dimensions.

---

### The 16 types

ISTJ · ISFJ · INFJ · INTJ · ISTP · ISFP · INFP · INTP
ESTP · ESFP · ENFP · ENTP · ESTJ · ESFJ · ENFJ · ENTJ

### The four dimensions

- **E/I** — Extraversion vs. Introversion
- **S/N** — Sensing vs. Intuition
- **T/F** — Thinking vs. Feeling
- **J/P** — Judging vs. Perceiving

### The deliverable

`mbti_profile` — your four-letter type, dimension scores, cognitive
function stack, common mistype, strengths, blind spots.

---

### Pack structure

```
mbti/
├── README.md
├── header.yaml
└── MANIFEST.md
```

---

### Run it yourself

This is a reference implementation of a TMOS13 pack. Clone the repo,
load the protocol into any Claude API session, and run it directly.

**Minimum setup:**

```python
import anthropic

with open("MANIFEST.md", "r") as f:
    manifest = f.read()

client = anthropic.Anthropic()

messages = []

print("Session started. Type your message.\n")

while True:
    user_input = input("You: ")
    messages.append({"role": "user", "content": user_input})

    response = client.messages.create(
        model="claude-opus-4-5-20251101",
        max_tokens=1024,
        system=manifest,
        messages=messages
    )

    reply = response.content[0].text
    messages.append({"role": "assistant", "content": reply})
    print(f"\nAssistant: {reply}\n")
```

Requires: `pip install anthropic` and an `ANTHROPIC_API_KEY` environment variable.

For the full TMOS13 engine — pack state management, vault, deliverables,
multi-cartridge routing — visit [tmos13.ai](https://tmos13.ai).

---

**TMOS13, LLC** · Deploy Yourself™
