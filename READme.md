JARVIS — Local-First Autonomous Engineering Agent

![License: MIT

![Status: Alpha
JARVIS is a local-first autonomous software engineering workstation designed to execute complex coding lifecycles, learn verifiable rules, and perform automated self-testing—without recurring cloud API costs or privacy trade-offs.

Key Features

• Local-First & Zero API Cost: Runs seamlessly on local hardware using open-weight models, ensuring complete code privacy and eliminating per-token expenses.
• Verifiable Rule Induction (induction.py): Learns deterministic, periodic rules grounded in strict numerical evidence. If multiple conflicting witnesses appear or values fall outside verified bounds, the system halts and requests validation instead of hallucinating or guessing.
• Safe Autonomous Planning (planner.py): Manages capability lifecycles and multi-step execution plans with built-in guardrails and state verification.
• Automated Self-Testing: Continuously validates generated code, rules, and system updates against comprehensive test suites before committing changes.

Project Architecture

Show Code
Download diagram SVG

Getting Started


Prerequisites

• Python 3.10 or higher
• Git
• Local LLM runtime (e.g., Ollama) configured on your machine

Installation

1. Clone the repository:bash
git clone https://github.com
cd jarvis
Use code with caution.
2. Create and activate a virtual environment:bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
Use code with caution.
3. Install dependencies:bash
pip install -r requirements.txt
Use code with caution.

Running Tests

To run the automated verification and self-testing suite:
bash
pytest
Use code with caution.

Roadmap

• [x] Core rule induction with single-witness verification (induction.py)
• [x] Capability lifecycle updates & safe halting (planner.py)
• [x] Comprehensive unit and integration test suites
• [ ] Domain-agnostic autonomous exploration engine
• [ ] CLI and interactive developer dashboard

Contributing

Contributions, bug reports, and feature requests are welcome! Feel free to open an issue or submit a pull request.
1. Fork the repository.
2. Create your feature branch (git checkout -b feature/amazing-feature).
3. Commit your changes (git commit -m 'Add amazing feature').
4. Push to the branch (git push origin feature/amazing-feature).
5. Open a Pull Request.

License

Distributed under the MIT License. See LICENSE for more information.
