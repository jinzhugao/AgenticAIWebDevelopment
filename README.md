# Agentic AI for Web Development

This is a static workshop website for teaching students how to use agentic AI to build websites and web apps.

Files:

- `index.html`
- `codex.html`
- `styles.css`
- `auth.js`

## Run locally

```bash
cd /Users/jgao/Agents/AgenticAIWebDevelopment
python3 -m http.server 8020
```

Then open:

```text
http://127.0.0.1:8020
```

## Notes

- This site now includes a lightweight browser-side password gate. The current password is `WebDevSummer2026`.
- To change the password, replace the SHA-256 hash in `auth.js` with a hash of your new password.
- Because this is a static site, this is only light access control for students, not strong server-side security.
