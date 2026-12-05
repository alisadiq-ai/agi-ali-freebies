# Move every API key into `.env`, in one prompt

A key written straight into your code goes wherever your code goes: a public repo, a screenshot, a shared zip. Bots scan public repos for keys all day, so a pushed key can be used by someone else within minutes. The fix is old and boring: keep secrets in a `.env` file and list that file in `.gitignore`, so it never gets committed.

Paste this into **Claude Code** or **Codex**, opened in your project:

```text
Find every API key, token, password or other secret that is hard-coded in this project.
1. Move each value into a .env file at the project root (create it if it's missing), and change the code to read it from the environment (process.env, os.environ or the framework's env loader).
2. Add .env to .gitignore (create .gitignore if it's missing). Add a .env.example with the same variable names and empty values, so the project still shows what it needs.
3. Check the git history for leaks: search every commit for the old values and for common key patterns (sk-, AKIA, ghp_, github_pat_, xoxb-, AIza, "-----BEGIN"). List each commit and file where a secret appears.
4. If any secret was ever committed or pushed, tell me which ones and remind me to rotate them (revoke and re-create them at the provider) before anything else. Don't rewrite git history unless I ask.
Never print a secret's full value in your reply: show only its first 4 characters.
```

**If a key was already pushed:** rotate it first. Deleting it from the code, or even from the history, doesn't help once someone has copied it. GitHub's [secret scanning and push protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning) can catch the next one before it leaves your laptop.

More every week on Instagram [@agiguy.ai](https://www.instagram.com/agiguy.ai/).
