<img src="./signal.svg" width="100%" alt="Haz — Cybersecurity, GRC and privacy engineering" />

<p align="center"><a href="https://mrg-hazmatz.github.io/MRG-Hazmatz/"><img src="./launch.svg" alt="Launch Terminal" width="49%" /></a> <a href="https://mrg-hazmatz.github.io/MRG-Hazmatz/cv.html"><img src="./cv.svg" alt="Open Europass CV" width="49%" /></a>
<br />
<a href="https://www.linkedin.com/in/hrithik-rayapati/"><img src="./linkedin.svg" alt="LinkedIn" width="23%" /></a> <a href="https://mail.google.com/mail/?view=cm&amp;fs=1&amp;to=hrithikrayapati2004%40gmail.com"><img src="./gmail.svg" alt="Gmail" width="23%" /></a></p>

<p align="center"><a href="mailto:hrithikrayapati2004@gmail.com">hrithikrayapati2004@gmail.com</a></p>

<p align="center"><a href="#my-latest-security-projects">Latest security projects</a> &nbsp; / &nbsp; <a href="#tech-stack">Tech stack</a> &nbsp; / &nbsp; <a href="#outside-security">Side projects</a></p>

# Hi, I’m Haz.

I build software for people who have to make judgement calls about security. My work sits at the intersection of **governance, risk and compliance (GRC)**, **privacy engineering** and **AI-assisted document review**.

One lesson from building my ISO auditor has stuck with me. A policy can contain instructions that fool the model reviewing it. So I wrote a test that deliberately gives the model the wrong answer, then checks whether the server catches it. You can [read the resulting audit report](https://github.com/MRG-Hazmatz/grc-auditor/blob/main/docs/example-report.md) and see exactly why the verdict changed.

I also like turning ideas into things people can try. In DPlearn, you can change a privacy setting and watch a city’s traffic data get harder to read.

## My latest security projects

[![01 · GRC ISO Auditor — governance and policy review](./audit.svg)](https://github.com/MRG-Hazmatz/grc-auditor)

**Can an auditor trace a finding back to the policy?** Search ISO/IEC 27001 and 27002 controls locally, then review a policy for gaps. If a favourable verdict relies on a quotation the server can’t find in the document, the verifier flags it for review.

`Python` `FastAPI` `Chroma` `BGE embeddings` `React` `TypeScript`

[Explore the code](https://github.com/MRG-Hazmatz/grc-auditor) · [Inspect the scripted test report](https://github.com/MRG-Hazmatz/grc-auditor/blob/main/docs/example-report.md)

[![02 · ISC2 CC Exam Simulator — security training](./exam.svg)](https://mrg-hazmatz.github.io/isc2-cc-exam-simulator/)

**Where should you spend your next hour of study?** This unofficial simulator draws a 100-question adaptive mock from 250 questions. Take the 120-minute test, then practise your weakest domain with immediate explanations.

`React` `Vite` `CSS` `GitHub Actions` `GitHub Pages`

[Start a practice session](https://mrg-hazmatz.github.io/isc2-cc-exam-simulator/) · [Explore the code](https://github.com/MRG-Hazmatz/isc2-cc-exam-simulator)

[![03 · DPlearn — nine interactive differential privacy modules](./privacy.svg)](https://mrg-hazmatz.github.io/dplearn/)

**How much accuracy would you give up to protect someone’s privacy?** Turn the ε dial on 24 hours of city traffic, or flip two coins to see how randomised response protects an individual answer. Both experiments run in the browser.

`React` `D3.js` `TopoJSON` `Babel`

[Try the course](https://mrg-hazmatz.github.io/dplearn/) · [Presentation companion](https://mrg-hazmatz.github.io/dplearn/DPlearn_Presentation_Companion.html) · [Explore the code](https://github.com/MRG-Hazmatz/dplearn)

## Tech stack

[![Explore the interactive technology map](./stack.svg)](https://mrg-hazmatz.github.io/MRG-Hazmatz/#stack)

<p align="center"><img alt="Python, FastAPI, Flask, TypeScript, React, Vite, Tailwind, JavaScript, Docker, Jenkins, Git and GitHub Actions" src="https://skillicons.dev/icons?i=py,fastapi,flask,ts,react,vite,tailwind,js,docker,jenkins,git,githubactions&amp;perline=12&amp;theme=dark" /></p>

**[Pick a tool to see where I used it ↗](https://mrg-hazmatz.github.io/MRG-Hazmatz/#stack)**

| What I build | Tools and techniques | Example |
|---|---|---|
| Policy search and evidence checks | Python, FastAPI, Pydantic, Chroma, SQLite, local embeddings, Claude | [GRC ISO Auditor](https://github.com/MRG-Hazmatz/grc-auditor) |
| Interactive data visualisations | D3.js, TopoJSON, React, SVG, CSS animations | [DPlearn](https://github.com/MRG-Hazmatz/dplearn) |
| Study apps | TypeScript, React Router, Tailwind CSS, Vite, Vercel | [Florine](https://github.com/MRG-Hazmatz/florine) |
| Build and deployment pipelines | Flask, Git, Docker, Jenkins, GitHub Actions, GitHub Pages | [Jenkins pipeline](https://github.com/MRG-Hazmatz/DevOpsESE-L2) · [CC simulator](https://github.com/MRG-Hazmatz/isc2-cc-exam-simulator) |

<details>
<summary><strong>How the auditor separates search from AI review</strong></summary>

The lookup path embeds a query locally and retrieves the closest controls from Chroma. The policy review path uses Claude to propose findings. A separate Python check verifies supporting quotations for favourable verdicts. A real quotation can still be misinterpreted, so the final judgement belongs to the reviewer.

</details>

<details>
<summary><strong>Audio, games and other experiments</strong></summary>

I’ve used Python, VB-Audio Cable and Whisper for [live captions](https://github.com/MRG-Hazmatz/Operation---Do-you-understand-A-Vuber-Translator), and JavaScript, Phaser, Matter.js and Web Audio for [a pixel-art game](https://github.com/MRG-Hazmatz/miss-fortunes).

</details>

## Outside security

I’m learning French, so I built [Florine](https://florine.vercel.app) to practise grammar and exam-style questions. The exercises are in French and the explanations are in English.

[Browse all repositories](https://github.com/MRG-Hazmatz?tab=repositories) · [Back to the terminal](https://mrg-hazmatz.github.io/MRG-Hazmatz/)
