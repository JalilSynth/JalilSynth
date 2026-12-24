<a href="https://mrjalil.com"><img src="assets/banner.jpg" width="100%" alt="Jalil Muñoz Robles, physicist and AI engineer: quantum machine learning and post-quantum security. An open vault door with a quantum chip at its center."></a>

I'm a physicist and AI engineer in Mexico City, working where quantum computing meets AI. I measure quantum models against classical baselines, build tools for the move to post-quantum cryptography, and publish the code, the results and their limits.

**[mrjalil.com](https://mrjalil.com)** · [Quantum + AI](https://mrjalil.com/quantum-ai) · [LinkedIn](https://www.linkedin.com/in/jalil-munoz-robles) · [Contact](https://mrjalil.com/contact)

## Quantum + AI

| Project | Question | What I found |
|---|---|---|
| [proofgap-mlkem](https://github.com/JalilSynth/proofgap-mlkem) | Do the proofs of a "verified" post-quantum library catch real mistakes? | I planted the same 18 bugs in three ML-KEM libraries. Their proofs rejected 18, 1 and 0, because each one promises something different. |
| [rekey](https://github.com/JalilSynth/rekey-pqc-migration) | What would a quantum computer break in your code, and what do you change first? | The scanner reaches F1 0.94 on the held-out half of a public benchmark. The compatibility gate stopped all 24 faulty migrations I prepared. |
| [quantum-phase-classifier](https://github.com/JalilSynth/quantum-phase-classifier) | Can a small quantum model recognize the phase of a quantum magnet better than a simple classical rule? | No. With one measurement per state it reached 0.723 accuracy, against 0.866 for logistic regression. All on local simulators. |
| [quantum-canary](https://github.com/JalilSynth/quantum-canary) | Which bitcoins would be exposed, and would anyone notice an attack? | Early version on synthetic data, so no claims about the real network yet. |
| [qml-bench](https://github.com/JalilSynth/qml-bench) | Do quantum models beat classical ones on the same data and splits? | Not here. The best hybrid model reached 0.950 accuracy and the best classical one 0.961, on simulators. |

## AI agents and evaluation

- **[Footnote](https://github.com/JalilSynth/footnote-financial-rag)**: RAG over SEC filings that cites the exact page. The right page is in the top 5 for 58.7% of FinanceBench questions, against 10.7% for plain BM25.
- **[Lever](https://github.com/JalilSynth/lever-causal-agent)**: a causal analyst agent, graded on synthetic worlds where the true effect is known. [Live demo](https://lever-causal-agent.streamlit.app/).
- **[Sentinel](https://github.com/JalilSynth/sentinel-fraud-detection)**: models flag suspicious transfers, agents investigate and a person approves. [Live demo](https://sentinel-aml-agents.streamlit.app/).
- **[Validador](https://github.com/JalilSynth/validador-genai-mrm)**: independent validation of two of my own AI systems. The first verdict was "not approved".

## Physics and data

- **[Sismo](https://github.com/JalilSynth/sismo-forecast-mx)**: probabilistic aftershock forecasts for Mexico, scored on years the models never saw.
- **[Water harvesting with PINNs](https://github.com/JalilSynth/captacion-agua-atmosferica-pinn)**: physics-informed neural networks for capturing water from the air.

## Tools I use

PennyLane, Qiskit, Amazon Braket (local simulator) · ML-KEM, ML-DSA · Python, PyTorch, LightGBM · LangGraph, MCP · Docker, GitHub Actions

Open to roles in quantum machine learning, quantum software, post-quantum security and AI engineering. Remote or Mexico City. Spanish, English and German.
