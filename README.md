<p align="center">
  <img src="https://img.shields.io/badge/🐙_GitHub_Kids_Lab-Workshop_DIY-24292e?style=for-the-badge&labelColor=0d1117" alt="GitHub Kids Lab" />
</p>

<h1 align="center">🐙 GitHub Kids Lab</h1>

<p align="center">
  <strong>Learn Git & GitHub — from your first commit to GitHub Actions!</strong><br>
  An interactive, kid-friendly learning app for mastering Git & GitHub.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Commands-62-24292e?style=flat-square" />
  <img src="https://img.shields.io/badge/Categories-12-6e40c9?style=flat-square" />
  <img src="https://img.shields.io/badge/Badges-8-f78166?style=flat-square" />
  <img src="https://img.shields.io/badge/Themes-7-28c840?style=flat-square" />
  <img src="https://img.shields.io/badge/Languages-3-2196F3?style=flat-square" />
  <img src="https://img.shields.io/badge/Dependencies-0-success?style=flat-square" />
</p>

<p align="center">
  🇬🇧 English · 🇫🇷 Français · 🇸🇦 العربية
</p>

---

## 🚀 What Is This?

**GitHub Kids Lab** is a single-file, zero-dependency interactive web app that teaches kids (and beginners!) how to use Git and GitHub. Every concept is presented as a visual card with a real command, sample output, a hint, and a "Try it" button that sends the command to a built-in terminal simulator.

Part of the **Workshop DIY** family of educational apps.

---

## 📚 The 12 Categories

| # | Icon | Category | Commands | What You'll Learn |
|---|------|----------|----------|-------------------|
| 1 | 📦 | **Git Basics** | 8 | `init`, `clone`, `status`, `add`, `commit`, `log`, `diff`, `rm` |
| 2 | 🌿 | **Branching & Merging** | 7 | `branch`, `checkout`, `switch`, `merge`, `rebase`, `cherry-pick`, `stash` |
| 3 | 🌐 | **Remote & Sync** | 5 | `remote`, `push`, `pull`, `fetch`, `force-with-lease` |
| 4 | 🔀 | **Pull Requests** | 6 | Create PR, list PRs, checkout PR, merge PR, draft PR, review comments |
| 5 | 🚀 | **GitHub Actions** | 6 | Workflow basics, tests, matrix strategy, secrets, caching, reusable workflows |
| 6 | 📄 | **GitHub Pages** | 3 | Static site deploy, Jekyll, custom domains |
| 7 | 📋 | **Issues & Projects** | 4 | Issue refs in commits, templates, `gh issue create`, GitHub Projects v2 |
| 8 | ⌨️ | **GitHub CLI (gh)** | 5 | Install, `repo create`, `repo fork`, `browse`, `gist` |
| 9 | 🔒 | **Security & Settings** | 4 | Dependabot, branch protection, secret scanning, CODEOWNERS |
| 10 | ⚙️ | **Git Config & SSH** | 4 | `git config`, SSH keys, test connection, `.gitignore` |
| 11 | 🧪 | **Advanced Git** | 5 | `bisect`, `reflog`, `reset`, `tag`, interactive rebase |
| 12 | ✨ | **GitHub Features** | 4 | Codespaces, Copilot, README/Markdown, Releases |

**Total: 62 commands** — each with description, code, sample output, and a hint in 3 languages.

---

## 🎨 Themes

| Theme | Vibe |
|-------|------|
| 🚀 **Rocket** | Dark space with orange accents (default) |
| 🌊 **Ocean** | Deep navy with cyan glow |
| ☀️ **Sun** | Warm light mode with golden tones |
| 🌲 **Forest** | Dark greens, nature-inspired |
| 🌙 **Moon** | Soft dark with purple highlights |
| ⚡ **Lightning** | Deep purple with electric yellow |
| 🔥 **Fire** | Dark crimson with red/orange accents |

Click the 🎨 button to cycle through all themes.

---

## 🌍 Languages

| Flag | Language | Direction |
|------|----------|-----------|
| 🇬🇧 | English | LTR |
| 🇫🇷 | Français | LTR |
| 🇸🇦 | العربية | RTL |

All 62 command descriptions, hints, UI labels, badge names, and quest text are translated. Arabic mode automatically switches to right-to-left layout with Amiri font.

---

## 💻 Interactive Terminal

A built-in fake bash terminal where kids can practice Git commands safely:

- **25+ working commands** — `git init`, `git status`, `git branch`, `git log`, `git diff`, `git stash`, `git reflog`, `git tag`, `git remote -v`, `gh pr list`, `gh repo create`, `gh browse`, and more
- **Smart parsing** — `git checkout <branch>`, `git merge <branch>`, `git clone <url>`, `git commit -m "..."` all respond contextually
- **Fun commands** — `cowsay <text>`, `fortune`, `whoami`, `date`
- **Arrow key history** — press ↑/↓ to cycle through previous commands
- **"Try it" buttons** — click on any command card to send it straight to the terminal

---

## 🏅 Badges

| Badge | Name | How to Earn |
|-------|------|-------------|
| 🌱 | First Commit | Visit 1 command |
| 🌿 | Branch Explorer | Visit 10 commands |
| 🔀 | PR Master | Visit 25 commands |
| 🚀 | Actions Pro | Visit 40 commands |
| 🐙 | GitHub Hero | Visit all 62 commands |
| 💻 | Terminal Hacker | Run 5 terminal commands |
| 🔍 | Code Detective | Try `git bisect` in terminal |
| 🛡️ | Security Guard | Visit all security commands |

Progress is tracked live in the sidebar quest bar.

---

## 📖 How to Use

### Just open it!

1. Double-click `index.html` — that's it, it runs in any modern browser
2. No server, no install, no dependencies, no build step

### Or host it:

**GitHub Pages:**
```bash
# Push to a repo, enable Pages, done
cp index.html public/index.html
```

**Netlify:**
```
Drag and drop the file → instant deploy
```

**Local server (optional):**
```bash
python3 -m http.server 8000
# Open http://localhost:8000
```

---

## 🏫 For Teachers & Parents

**Classroom ideas:**
- Start with **Git Basics** — have kids follow along in the terminal simulator
- Move to **Branching** — explain with the tree metaphor (trunk = main, branches = features)
- **Pull Requests** — teach how teams collaborate and review code
- **GitHub Actions** — show how code gets tested and deployed automatically
- **Security** — teach why we never commit passwords
- Use the **badge system** as a progress reward — who can earn GitHub Hero first?
- Switch to **French or Arabic** for bilingual/multilingual classrooms
- Try different **themes** to keep things fresh across sessions

**Age range:** 10+ (with guidance), 13+ (independent)

---

## 🛠️ Technical Details

| Spec | Value |
|------|-------|
| **File** | Single `index.html` |
| **Size** | ~85 KB |
| **Lines** | ~1,100+ |
| **Dependencies** | 0 (zero) |
| **Frameworks** | None — pure HTML, CSS & JavaScript |
| **Fonts** | Fredoka (display), Nunito (body), Amiri (Arabic) via Google Fonts |
| **Browser support** | Chrome, Firefox, Safari, Edge (modern) |
| **Mobile** | Fully responsive with hamburger menu |
| **Offline** | Works offline after first load (fonts cached) |

---

## 🤝 Contributing

This is an open educational project! You can help by:

- 🌍 **Adding a language** — add a new key to the I18N object and translate each command
- 📝 **Adding commands** — pick a category, add a new object (name, desc, code, output, hint, tags)
- 🐛 **Fixing a bug** — open an issue or submit a PR
- 🎮 **Adding a mini-game** — maybe a "Merge Conflict Resolver" game?

---

## 📜 License

This project is open source under the **MIT License**. Use it, share it, remix it, teach with it!

---

## 🙏 Credits

- **Design inspired by** [Workshop DIY](https://github.com/workshop-diy) design system
- **Fonts** — [Fredoka](https://fonts.google.com/specimen/Fredoka) (display), [Nunito](https://fonts.google.com/specimen/Nunito) (body), [Amiri](https://fonts.google.com/specimen/Amiri) (Arabic)
- **Built with** pure HTML, CSS & JavaScript — no frameworks, no dependencies
- **Made with ❤️** for young explorers everywhere

---

<p align="center">
  <strong>🐙 Push your code, Commander! The Actions are running! 🚀</strong>
</p>
