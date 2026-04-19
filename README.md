# anatomy-exam-prep

An [Agent Skill](https://agentskills.io/specification) that quizzes users interactively on B12 Gross Anatomy (大體解剖學) midterm exam questions.

## What it does

- Asks exam questions one at a time from a real past-exam bank (B06–B11)
- Supports fill-in-blank, multiple choice, true/false, matching, and short answer
- Evaluates answers and provides detailed explanations
- Covers: cranial cavity, spinal cord, neck, face/scalp, orbit
- Tracks session score and identifies weak areas

## Requirements

- No external dependencies
- PDF files available at: https://github.com/shaun-agent/anatomy-exam-b12

## Installation

```bash
cp -r anatomy-exam-prep/ ~/.kiro/skills/anatomy-exam-prep/
```

## Usage

Once installed, the skill activates on prompts like:
- "Quiz me on anatomy"
- "大體解剖學 review"
- "Ask me neck anatomy questions"
- "Start midterm exam prep"
- "Test me on cranial nerves"

## License

MIT
