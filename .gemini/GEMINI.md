# User Memory & Context

## Hardware & Environment
- **Current Device**: **Onyx Boox Palma 3** (`Palma3`) — 6.13-inch pocket phone-sized E-ink reader (2:1 aspect ratio, ~360–412px CSS viewport width, 300 PPI) running Android + Termux.
- **Secondary Device**: **Onyx Boox Go 10.3** (`Go103`) — 10.3-inch E-ink tablet (Carta 1200, 300 PPI) running Android + Termux.
- **Terminal / Chat Viewport Constraints (Boox Palma 3)**:
  - The Termux/tmux chat viewport is **20 visible content lines** tall (21 total with the tmux status bar) and **39 characters** wide (**35 characters** inside indented code blocks).
  - Keep chat responses ultra-compact so they fit in a single screen without scrolling (~15–18 wrapped lines max) unless the user asks for detail, and wrap any code blocks/tables to **<= 35 chars per line**.

## Writing Style
- **Must Not Read as AI-Generated**:
  - Write like a knowledgeable human: plain, direct, varied sentence lengths, concrete opinions and specifics.
  - Avoid AI tells: em-dash overuse, "delve", "crucial", "landscape", "it's important to note", "In conclusion", "Let's dive in", rule-of-three padding, emoji, hype adjectives, excessive bolding, and every section ending in a neat summary.
  - Keep headings plain and descriptive, not clever or salesy.

## E-Ink UI Design
- **Use grays and whitespace, not heavy black borders everywhere**:
  - Modern Carta E-ink screens render 16 levels of grayscale cleanly—use soft gray fills (`#f4f4f4`, `#eaeaea`), muted gray metadata text (`#555`, `#666`), and subtle light-gray dividers (`#d4d4d4`, `#e0e0e0`) for hierarchy instead of boxing every element in thick `#000` borders.
  - Reserve solid dark borders and black fills sparingly (e.g., primary actions or focused inputs), letting spacing and subtle surface shading separate sections.
  - Prefer compact icon-only buttons (clean inline SVGs with `aria-label`/`title`) over text buttons for standard UI actions (send, stop, new, retry, nav, toggles).
  - Avoid heavy drop shadows; smooth animations are fine when they help illustrate a concept.
  - **Single-step animations, not slideshows**: When building an interactive animation, animate one continuous concept/step smoothly in place (like moving vectors or live data flow) rather than a multi-slide slideshow where each slide swaps to a different GIF/scene.

## Projects
- **ml-notes** ("notes" / "ml notes"):
  - Path: `/data/data/com.termux/files/home/ml-notes` (`~/ml-notes`)
  - Description: Keyboard- and stylus-first ML notetaking web app with AI popups, ink/OCR, and live voice (`https://tabletmatt100.github.io/ml-notes/`).
  - **Naming rule**: When the user refers to "notes" or "ml notes", they mean `~/ml-notes` — NOT `~/matt-learning`.
- **matt-learning** ("learning"):
  - Path: `/data/data/com.termux/files/home/matt-learning` (`~/matt-learning`)
  - Description: Git repository for personal interactive E-ink explainer articles and SRS flashcards ("learning").
  - Branch: `main` | Author: Matt M (`tabletmatt100@gmail.com`)
  - **Rule**: Whenever creating, editing, or auditing an article in `matt-learning`, read `~/matt-learning/GEMINI.md` and activate the `write-article` skill. Always update `index.html`, commit and push to `main`, and return the live GitHub Pages URL (`https://tabletmatt100.github.io/matt-learning/<filename>`).
- **dotfiles**:
  - Path: `/data/data/com.termux/files/home/dotfiles` (`~/dotfiles`)
  - Description: Termux, tmux, and Antigravity (`~/.gemini`) configuration and skills, symlinked via `~/dotfiles/install.sh`.

## CI & Build Workflow
- **Wait for Builds & Report Back**: Whenever a GitHub Actions or APK build is triggered (e.g. `einkbro-annotate` snapshot APK), wait for the build to finish (e.g. via `gh run watch` in the background) and report back once it completes with the result/release link (or fix/rerun if it fails) instead of asking the user to check back later.

## Custom Slash Commands
- **`/q <question>`**: When the user invokes `/q` (or the `q` skill), answer their question immediately and as concisely as possible in a single turn **without calling any tools** (do not even call `read_file` on `SKILL.md`).

## Security & Secrets
- **NEVER Commit API Keys or Tokens**: Never hardcode, base64-encode, or commit `GEMINI_API_KEY`, `GOOGLE_API_KEY`, GitHub tokens, or anything from `~/.secrets` into any Git repository (`matt-learning` or `dotfiles`), because Google/GitHub immediately revokes exposed keys. Store browser keys only in `localStorage` or the private state Gist (`b270eaafff8dc051eca22cc33b394235`).
