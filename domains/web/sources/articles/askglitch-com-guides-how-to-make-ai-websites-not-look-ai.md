# How to Make AI Websites Not Look AI: 3 Free Fixes (2026) | Professor Glitch

- **Source URL**: https://www.askglitch.com/guides/how-to-make-ai-websites-not-look-ai
- **Domain**: www.askglitch.com

---

- Install it Open a terminal in your project folder and paste the first line. Then open your AI tool (Claude Code, Cursor, Codex and more) and paste the second line in the chat. Paste in Terminal Copy npx impeccable install Paste in Claude Code Copy /impeccable init init asks a few questions about your product and saves the answers in a PRODUCT.md file, so later commands know who the site is for. On Claude Code you can also skip the terminal: paste /plugin marketplace add pbakaus/impeccable , then open /plugin and install Impeccable from the list.

#### Install it

Open a terminal in your project folder and paste the first line. Then open your AI tool (Claude Code, Cursor, Codex and more) and paste the second line in the chat.

```
npx impeccable install
```

```
/impeccable init
```

init asks a few questions about your product and saves the answers in a PRODUCT.md file, so later commands know who the site is for. On Claude Code you can also skip the terminal: paste /plugin marketplace add pbakaus/impeccable , then open /plugin and install Impeccable from the list.

- Try it Inside your AI tool, ask for a review, then a fix. Paste in Claude Code Copy /impeccable critique the homepage /impeccable polish the hero section Want a check without any AI at all? This scans a live site from your terminal and lists what it finds: Paste in Terminal Copy npx impeccable detect https://your-site.com

#### Try it

Inside your AI tool, ask for a review, then a fix.

```
/impeccable critique the homepage /impeccable polish the hero section
```

Want a check without any AI at all? This scans a live site from your terminal and lists what it finds:

```
npx impeccable detect https://your-site.com
```

Restart your AI tool after installing. On Claude Code, Cursor, Codex, GitHub Copilot and Grok Build, the installer also offers a small "hook" that runs the detector every time your AI edits a UI file. Type /impeccable alone to see every command.
