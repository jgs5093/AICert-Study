# AI Security Exam Prep

A free, unofficial study kit for the ISC2 AI Security pilot exam. It runs in any browser with no account, no server and no install: everything is static files, and your progress is saved in your own browser.

**What's inside**

- **Practice** (`index.html`): 1,056 flash cards across all six exam domains plus ISC2 ethics and exam craft, with four modes:
  - **Browse**: an index of every card, searchable, with flip and mark-as-known.
  - **Random**: shuffled cards, with a toggle for unknown cards only.
  - **Quiz**: bidirectional active recall—match definitions to terms OR toggle **Ask term → pick definition**.
  - **Exam prep**: 354 ISC2-style multiple-choice questions across all 197 outline subtopics (including 93 cross-domain synthesis scenarios and 10 ISC2 ethics items) at knowledge, application and analysis levels, with unseen-first prioritization. Includes:
    - **Practice sessions** (10, 25, 50 or all) with cognitive-level, missed-only, ethics, and cross-domain filters, Pearson-style **answer eliminator** (right-click or `✕`), **ISC2 mindset tips**, full distractor rationales, and study-guide deep links.
    - **Timed mock exams** (10, 25, 50 or full 160 questions) in the exact exam domain proportions (10% / 17% / 19% / 18% / 19% / 17%) with **authentic ISC2 linear mode (no skipping or backtracking)** as default (plus an optional Flexible Review mode), a live **pacing coach** against the 67.5-second/question budget, and pause.
    - **ISC2 exam-weighted readiness dashboard** with one-click priority drills targeting your highest-impact weak domain.
- **Study guide** (`guide.html`): covers every outline subtopic plus a dedicated **How ISC2 develops exams & test-taking craft** playbook (JTA, Bloom's taxonomy verbs, psychometric standard setting, qualifier decoding, distractor traps, linear pacing) and **Cross-domain quick-reference matrices** (frameworks, attacks/controls/IR, and privacy/crypto comparisons).
- **References** (`references.html`): ISC2's 22 suggested references, ISC2 exam-development resources, 2026 agentic AI standards, and every primary link cited in the guide.
- **Printable flash cards** (`downloads/AI_Security_Flash_Cards.pdf`).

## Use it

- **Online:** open the GitHub Pages site for this repository.
- **Offline:** download the repository (Code → Download ZIP), unzip it, then serve the folder locally, because browsers block the data files when a page is opened straight from disk:

  ```
  cd AICert-Study-main
  python3 -m http.server 8000
  ```

  Then open http://localhost:8000.

Progress (known cards, question history, an unfinished mock exam) is kept in your browser's local storage on that device. Clearing site data resets it.

## Accuracy and affiliation

This is an unofficial study aid. It is not affiliated with, sponsored or endorsed by ISC2, and ISC2 and its certification names are trademarks of their owner. The content was written with an AI assistant (Claude, by Anthropic) from the public pilot exam outline and the sources it links, then revised over several review rounds. It can still contain errors, and exam details such as dates and eligibility were current as of December 2026. Check anything important against the [official exam outline](https://www.isc2.org/new-ai-certification) and the references.

Found a mistake? Open an issue naming the question or section number.
