# Hackathon Vault

A centralised collection of projects built during hackathons, coding competitions, and other timed build events. Each project lives in its own repository and is linked here as a submodule.


## Projects

| Project | Event | Tech Stack | Year |
|---------|-------|------------|------|
| [Project Name](./folder-name) | Hackathon / Event Name | e.g. Python, FastAPI, AWS | YYYY |
| [Project Name](./folder-name) | Hackathon / Event Name | e.g. React, Node.js | YYYY |


## Structure

Each subdirectory in this repository is a Git submodule pointing to a standalone project repository.

```
hackathon-vault/
├── project-one/       → github.com/vijethph/<repo>
├── project-two/       → github.com/vijethph/<repo>
└── ...
```


## Getting Started

Clone the repository with all submodules:

```bash
git clone --recurse-submodules https://github.com/vijethph/hackathon-vault.git
```

If you already cloned without the flag, initialise submodules manually:

```bash
git submodule update --init --recursive
```


## Adding a New Project

```bash
git submodule add https://github.com/vijethph/<new-repo> <folder-name>
git add .
git commit -m "chore: add <project-name> submodule"
git push origin main
```


## About

Built and maintained by [Vijeth P H](https://github.com/vijethph).
