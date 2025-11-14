# ECE-160 Pacman — Project Skeleton

This repository contains a minimal skeleton for a Python-based Pacman game for the ECE-160 group project. The goal is to provide a consistent project layout so team members can quickly clone, develop, run, and push changes using VS Code and GitHub.

What this skeleton includes
- Basic Python package layout under `src/pacman/`
- Minimal runnable entrypoint `main.py`
- Placeholder modules for core subsystems: game loop, maze, player, ghost
- pytest-based test placeholder
- CI (GitHub Actions) workflow template
- VS Code debug configuration
- .gitignore and requirements.txt

Quick start
1. Create a virtual environment:
   python3 -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
2. Install dependencies:
   pip install -r requirements.txt
3. Run:
   python -m pacman.main

Contributing
Please read CONTRIBUTING.md for development workflow and branch/PR rules.

License
MIT (see LICENSE file)