<img src="./signal.svg" width="100%" alt="Haz — Cybersecurity, GRC and privacy engineering" />

[![Launch interactive terminal](./launch.svg)](https://mrg-hazmatz.github.io/MRG-Hazmatz/)

<p align="center"><a href="#tech-stack">Tech stack</a> &nbsp; / &nbsp; <a href="#security-projects">Security projects</a> &nbsp; / &nbsp; <a href="#outside-security">Side projects</a></p>

# Hi, I’m Haz.

I build tools for people who need to make security decisions. Two questions keep coming up in my work. Can an auditor trace a finding back to the exact words in a policy? And can someone see what a privacy guarantee costs in accuracy?

## Tech stack

<p align="center"><img alt="Python, FastAPI, Flask, TypeScript, React, Vite, Tailwind, JavaScript, Docker, Jenkins, Git and GitHub Actions" src="https://skillicons.dev/icons?i=py,fastapi,flask,ts,react,vite,tailwind,js,docker,jenkins,git,githubactions&amp;perline=12&amp;theme=dark" /></p>

![Animated map of my application, backend, data, delivery and visualisation tools](./stack.svg)

<details>
<summary><strong>01 &nbsp; / &nbsp; Security, privacy and AI</strong></summary>

- [GRC ISO Auditor](https://github.com/MRG-Hazmatz/grc-auditor) combines FastAPI, Pydantic, Chroma and local BGE embeddings for control lookup. Claude supports the separate policy review step.
- [DPlearn](https://github.com/MRG-Hazmatz/dplearn) uses React and D3 to make privacy budgets and noise visible.
- [Live captions](https://github.com/MRG-Hazmatz/Operation---Do-you-understand-A-Vuber-Translator) route system audio through a Python prototype using Whisper.

</details>

<details>
<summary><strong>02 &nbsp; / &nbsp; Frontend and visualisation</strong></summary>

- [Florine](https://github.com/MRG-Hazmatz/florine) uses React, TypeScript, Vite and Tailwind CSS for interactive language drills.
- [Miss Fortune’s](https://github.com/MRG-Hazmatz/miss-fortunes) uses Phaser, Matter.js and Web Audio for graphics, physics and sound.

</details>

<details>
<summary><strong>03 &nbsp; / &nbsp; DevOps and delivery</strong></summary>

- [Jenkins CI/CD](https://github.com/MRG-Hazmatz/DevOpsESE-L2) takes a Flask app through a Jenkins pipeline with Docker.
- [CC simulator](https://github.com/MRG-Hazmatz/isc2-cc-exam-simulator) uses a GitHub Actions workflow for GitHub Pages deployment.

</details>

## Security projects

### 01  ·  [GRC ISO Auditor](https://github.com/MRG-Hazmatz/grc-auditor)

Search ISO/IEC 27001 and 27002 controls and review policy gaps. The part I care most about is the evidence check. The tool compares each quotation with the original document before showing it to a reviewer.

### 02  ·  [DPlearn](https://github.com/MRG-Hazmatz/dplearn)

Explore differential privacy through nine interactive modules. Start with a query, add noise and watch what happens to the answer.

[Try the course](https://mrg-hazmatz.github.io/dplearn/) &nbsp; · &nbsp; [Open the presentation companion](https://mrg-hazmatz.github.io/dplearn/DPlearn_Presentation_Companion.html)

### 03  ·  [ISC2 CC Exam Simulator](https://github.com/MRG-Hazmatz/isc2-cc-exam-simulator)

An unofficial study tool for the Certified in Cybersecurity exam. Take a timed adaptive test or work through one domain at a time with explanations.

[Start a practice session](https://mrg-hazmatz.github.io/isc2-cc-exam-simulator/)

## Outside security

I’m learning French, so I built [Florine](https://github.com/MRG-Hazmatz/florine) to practise grammar and exam-style questions. I also experiment with [live audio transcription](https://github.com/MRG-Hazmatz/Operation---Do-you-understand-A-Vuber-Translator) and [pixel-art games](https://github.com/MRG-Hazmatz/miss-fortunes).

[Try Florine](https://florine.vercel.app) &nbsp; · &nbsp; [Browse all repositories](https://github.com/MRG-Hazmatz?tab=repositories)
