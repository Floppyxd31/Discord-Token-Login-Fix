# Discord Token Login — FIX

> ⭐ **If this fix worked for you, please leave a star — it really helps others find it!** ⭐

> The original Token Login plugin is currently **broken**.
> This is the **fixed version** that works again.

A **Vencord** user plugin that adds a token login button to Discord's account panel, letting you log in with a token and quickly switch between saved accounts.

> Fixed version of Token Login — author: **floppythegod**

---

## Why this fix?

The original plugin stopped working after a recent Discord update and everyone started sharing broken copies. This repo contains the patched version, with full installation steps included. If Token Login stopped working for you — you're in the right place.

---

## Features

- Adds a **Token Login** button next to the mic / deafen buttons in your account panel
- Log in to any account with its token
- Saved token list — right-click the button to open it
- Click a saved account to log in instantly, `x` to delete it
- Account usernames are fetched automatically

---

## Requirements

You need these programs installed first:

| Program | Download | Note |
|---------|----------|------|
| **Node.js** (v22 or newer) | https://nodejs.org/en/download | Choose the **LTS** version |
| **Git** | https://git-scm.com/download/win | |
| **pnpm** | see below | Install after Node.js |

Install pnpm:

```bash
npm install -g pnpm
```

Verify everything works:

```bash
node -v
git --version
pnpm --version
```

---

## Installation

**1. Clone Vencord** (do **not** download it as a ZIP — the build needs the `.git` folder):

```bash
git clone https://github.com/Vendicated/Vencord.git
cd Vencord
```

**2. Copy the plugin** into the userplugins folder (download `tokenlogin.tsx` from this repo first):

```bash
# Windows (cmd)
copy tokenlogin.tsx src\userplugins\tokenlogin.tsx
```

**3. Install dependencies:**

```bash
pnpm install
```

**4. Build:**

```bash
pnpm build
```

**5. Inject into Discord:**

```bash
pnpm inject -- --branch stable    # normal Discord
pnpm inject -- --branch canary    # Discord Canary
```

**6. Enable the plugin:** open Discord → **Settings → Vencord → Plugins** → enable **Token Login**.

---

## Important

- **Build before inject:** always run `pnpm build` **before** `pnpm inject`.
  If you inject without building, Discord will crash on startup with:
  `Cannot find module ...\Vencord\dist\patcher.js`
- **Don't download Vencord as a ZIP:** if `pnpm build` fails with
  `fatal: not a git repository`, you got Vencord without the `.git` folder.
  Use `git clone` instead.
- If you're coming from the broken plugin, **remove the old copy first** and follow the installation above from scratch.

---

## Uninstall

```bash
pnpm uninject -- --branch canary
# or
pnpm uninject -- --branch stable
```

---

## Author

**floppythegod**
