# Blancoo Mobile Testers — setup and run (prepared 26 Dec 2026)

Ready-to-push copy of `pierridotite/mobile-agent-testers` (template, commit
5d7ccc9), prepared for the Blancoo Merchant APK v60. The run itself has NOT
been executed: two things are still missing (see §1).

## 0. What is already done

- APK downloaded from Google Drive and verified: `app/Blancoo-Merchant-v60.apk`
  (package `xyz.blancoo.merchant`, versionCode 60, versionName 60.0,
  SHA-256 `e0e20ed40b438a6ac7c06c58a5b8a51c76fded44304513a54e186487e8d9b09a`).
  It opens `https://blancoo-merchant.pages.dev/` — the LIVE production site.
- New RSA key pair generated for result encryption. Public key committed in
  this copy as `results_public.pem` (SHA-256
  `4cfcfbf0a980b8efded0996472c6a1a011a10cafce77943bbd4f6f04c2f6181e` —
  different from the template key, so the workflow's fail-closed check passes).
  Private key: `~/.mobile-agent-testers/ycyourchoice3004-droid_blancoo-mobile-testers.pem`
  (keep it — without it the reports cannot be decrypted).
- Blancoo brief: `briefs/blancoo-merchant.md`. It forbids the agents from
  creating accounts, placing/modifying orders or changing anything: the APK
  wraps the live site and there is no staging backend, so the agents test
  logged-out screens only (splash, welcome, login screen, language switch,
  layout/translation). Anything behind login is reported as blocked, not tested.

## 1. Blockers — why the run has not happened

### (a) No Claude / LLM key available (hard blocker for any run)

No `ANTHROPIC_API_KEY`, no `CLAUDE_CODE_OAUTH_TOKEN`, no `claude` CLI auth,
and no alternative key (OpenAI / Gemini / OpenRouter) exists in this
environment or in the Secure Vault. Nothing was invented or substituted.

To unblock, Mohamed must supply ONE of these (it goes into a GitHub repo
secret, never into chat):
- a Claude Pro/Max subscription token: run `claude setup-token` and paste it
  as secret `CLAUDE_CODE_OAUTH_TOKEN`, or
- an Anthropic API key (pay per token) as secret `ANTHROPIC_API_KEY`, or
- an OpenAI key as `OPENAI_API_KEY` with `-f model=codex:<model>`, or a
  Gemini key as `GEMINI_API_KEY` with `-f model=gemini:<model>`, or any
  Anthropic-compatible key as `LLM_API_KEY` with `-f llm_base_url=...`
  (see `docs/cheaper-models.md`).

### (b) GitHub CLI not logged in (blocks repo creation from the template + secrets)

`gh auth status` reports not logged in. The template route needs it:
`gh repo create ... --template` and `gh secret set` cannot run without it,
and the GitHub MCP connection cannot create a repo from a template or set
repo secrets. One interactive `gh auth login` (or the web UI: open the
template repo → "Use this template") unblocks this.

## 2. Finish the setup (after the blockers are cleared)

From the directory that holds this copy:

```bash
# 1. Create the public repo from the template and push this copy into it
gh repo create blancoo-mobile-testers --public --template pierridotite/mobile-agent-testers --clone
cd blancoo-mobile-testers
cp -r <path-to-this-prep-copy>/repo/. .   # or: rsync -a --exclude .git <prep>/repo/ ./
git add -A && git commit -qm "Blancoo Merchant v60 test setup" && git push -q

# 2. Secrets (ARTIFACT_PASSPHRASE is new; the LLM secret comes from §1a)
openssl rand -hex 32 | gh secret set ARTIFACT_PASSPHRASE
printf '%s' '<PASTE THE KEY>' | gh secret set ANTHROPIC_API_KEY
#    — or: gh secret set CLAUDE_CODE_OAUTH_TOKEN   (subscription token)

# 3. Demo run: 2 Android phones only (no iOS .app exists for Blancoo —
#    the merchant app is a web app, there is no Xcode project — so the
#    2+2 demo is impossible; this is its Android-only equivalent).
#    layla = Arabic RTL (ar-EG), ravi = shop owner — the two personas
#    that match this app best.
gh workflow run agent-testers.yml \
  -f app_dir=app \
  -f app_id=xyz.blancoo.merchant \
  -f android_build=true \
  -f apk_path=Blancoo-Merchant-v60.apk \
  -f android_personas=layla,ravi \
  -f ios_personas=none \
  -f brief=briefs/blancoo-merchant.md
```

Estimated cost of the demo: ~$0.15–0.55 per phone on Sonnet
(~$0.30–1.10 for the two phones; Haiku is 4–20× cheaper).
GitHub runners are free for a public repo. Expected duration ~20 min.

## 3. Collect the results

```bash
gh run watch
bash scripts/collect.sh <run id>   # decrypts reports, writes runs/<id>/SUMMARY.md
```

Reports land encrypted on the runner and are decrypted locally with the
private key in `~/.mobile-agent-testers/`. Open the screenshots before
filing anything: agent findings can be wrong.

## 4. Full 20-phone run (only after the demo proves useful)

Same command with `-f android_personas=all -f ios_personas=none`
(iOS stays `none`: no iOS build exists). ~$3–11 on Sonnet.
A web-persona run against the site directly is also possible
(`-f web_personas=amelie -f web_url=https://blancoo-merchant.pages.dev`
with both mobile platforms `none`) — same production-data rule applies.
