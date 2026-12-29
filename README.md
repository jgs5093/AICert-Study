# AI Security Exam Prep

A free, unofficial study kit for the ISC2 AI Security pilot exam. It runs in any browser with no account, no server and no install: everything is static files, and your progress is saved in your own browser.

**What's inside**

- **Practice** (`index.html`): 996 flash cards across the six exam domains, with four modes:
  - **Browse**: an index of every card, searchable, with flip and mark-as-known.
  - **Random**: shuffled cards, with a toggle for unknown cards only.
  - **Quiz**: see the definition and pick the term from four choices.
  - **Exam prep**: 202 multiple-choice questions at knowledge, application and analysis levels, one per item in the exam outline plus five on the ISC2 ethics codes. It has practice sessions of 10, 25 or 50 questions, with explanations and links to the study guide. It also has timed mock exams of 10, 25, 50 or 160 questions in the real exam's domain proportions, with pause.
- **Study guide** (`guide.html`): a section for every outline item, with an explanation, a "Going deeper" Q&A, key terms, links to learn more, practice questions with answers, and the official reading for each group of items.
- **References** (`references.html`): ISC2's 22 suggested references with what each covers, plus every link cited in the guide.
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
