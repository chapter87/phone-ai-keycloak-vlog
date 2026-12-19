# VLOG — "I put Claude Code on a phone and ran 20 identity attacks at it"

**Runtime target:** 8–12 min. **Tone:** hands-on lab, honest about what fired vs what held.
**Lab:** throwaway Keycloak `kc-vuln` on :8099 (26.6.3). Prod :8080 never touched. All on my own kit.

> Shot legend — 🎙️ = say to camera · 🖥️ = screen capture · ⌨️ = run live · 📝 = lower-third/caption

---

## 0 · Cold open (0:00–0:30)
- 🖥️ Split screen: OnePlus 6 running `claude` in a terminal next to the Dell.
- 🎙️ "That's Claude Code — Anthropic's coding agent — running *on a phone*. And over the next ten
  minutes it drives twenty identity attacks against a Keycloak server. Some land. Some bounce off a
  hardened defence. I'll show you both, honestly."
- 📝 "20 attacks · 5 batteries · 1 phone · lab only"

## 1 · The setup (0:30–2:00)
- 🎙️ "Two phones. A Samsung A52s is the victim — it holds the MFA. A rooted OnePlus 6 with Kali
  NetHunter is the attacker box."
- ⌨️ `~/phone-lab/ccphone 'claude -p "say PHONE_CC_READY"'`  → show it answer.
- 🎙️ "npm wouldn't install in the chroot, so I used the official native installer. Logged in by
  reusing my desktop credentials. Claude Code 2.1.353, running in a Kali chroot on an Android phone."
- 🖥️ `claude --version` inside the chroot.
- 📝 "Phase 1 ✅ — Claude Code on NetHunter, logged in, verified"

## 2 · How the lab proves itself (2:00–2:45)
- 🎙️ "Every attack has a gate — a pass/fail check with a receipt. No 'trust me it worked'."
- ⌨️ `cd ~/phone-lab/cc-mission && node ~/.claude/skills/unlazy/scripts/gate-check.mjs --status GATES.md | tail -1`
- 🖥️ Show `HANDOFF REQUIRED: 5 abandoned (met: 29)`.
- 🎙️ "29 gates met. Five honestly abandoned — I'll explain those; they're the ones I refuse to fake."

## 3 · Battery A — token games (2:45–4:30)
- 🎙️ "First five: OAuth token abuse."
- ⌨️ `bash scripts/a3.sh` → `TOKENEX_BYPASS_OK` — 📝 "CVE-2026-133222: link-only IdP token-exchange = MFA bypass"
- ⌨️ `bash scripts/a4.sh` → device-code phishing. 📝 "victim approves on the REAL page; attacker gets the tokens"
- ⌨️ `bash scripts/a5.sh` → consent persistence. 🎙️ "Offline token survives a password reset AND an admin logout-all. Only revoking consent kills it."
- 🎙️ "A6 escalates that to permanent offline access; A7 is token-exchange impersonation — minting a token *as* the victim."

## 4 · Battery B — getting admin (4:30–6:00)
- ⌨️ `bash scripts/b1.sh` → `SPRAY_HIT` 📝 "password spray straight at the token endpoint"
- ⌨️ `bash scripts/b2.sh` → `SVC_PRIVESC_OK` 🎙️ "A leaked client secret plants a brand-new admin."
- ⌨️ `bash scripts/b3.sh` → `MANAGEUSERS_PRIVESC_OK` 🎙️ "A help-desk account that can only reset passwords… resets the *admin's* password. Game over."
- ⌨️ `bash scripts/b5.sh` → `IMPERSONATION_EP_OK` 📝 "the console 'Impersonate' button, abused over the API"
- 🎙️ "B4 steals an auth code to an attacker URL via a wildcard redirect."

## 5 · Battery C — misconfigurations (6:00–7:15)
- ⌨️ `bash scripts/c3.sh` → `GROUP_REPARENT_OK` 📝 "CVE-2026-9099: move a group, inherit admin — no role ever assigned"
- ⌨️ `bash scripts/c4.sh` → `IMPLICIT_LEAK_OK` 🎙️ "Implicit flow hands the access token back in the URL."
- 🎙️ "C1 replays a non-rotated refresh token; C2 leaks privileged roles into a full-scope client; C5 is offline persistence from plain username and password."

## 6 · Battery D — the advanced round (7:15–9:00)
- 🎙️ "Now the deep protocol stuff — and this is where honesty matters."
- ⌨️ `bash scripts/d2.sh` → `TOKENEX_CHAIN_OK` 🎙️ "One leaked secret, three hops: become the victim, then pivot to an internal service token."
- ⌨️ `bash scripts/d3.sh` → `GROUP_SELFESC_OK` 📝 "manage-users → add *yourself* to the admin group"
- ⌨️ `bash scripts/d4.sh` → `IMPERSONATE_ADMIN_CHAIN_OK` 🎙️ "Impersonate a *human* admin, plant a backdoor — and the logs blame them, not me."
- ⌨️ `bash scripts/d1.sh` → `downgrade=OK bearer_replay=OK` 🎙️ "And here's one that *didn't* work. DPoP. The sender-constraint held — no downgrade, no replay. That's a real result too. I'm not going to fake a green checkmark."

## 6b · THE MONEY SHOT — live attack on the real victim phone (NEW)
- 🎙️ "This isn't a simulation. This is the actual Samsung victim phone."
- 🖥️ Show the four real A52s screenshots in sequence (in `vlog-assets/`):
  1. `a52s_devicecode_01.png` — the CVE-LAB login opens in the victim's own Chrome.
  2. `a52s_devicecode_02_afterlogin.png` — victim enters their credentials.
  3. `a52s_devicecode_03_approval_redacted.png` — "Grant Access to device-phish — Yes / No". 🎙️ "One tap. That's all a phishing victim ever does."
  4. `a52s_devicecode_04_granted.png` — "Device Login Successful."
- ⌨️ Cut to the attacker terminal: `LIVE_DEVICECODE_OK victim_approved_on_phone=yes attacker_is=victim`
- 🎙️ "The victim tapped Yes on their phone. The attacker now holds their tokens. No password ever
  crossed to the attacker, and the MFA app never fired — because the victim did the approving."
- 📝 "Phase 6 ✅ — real cross-device phishing, victim approved on the actual A52s"

## 7 · The detections (9:00–10:00)
- 🎙️ "Attacks are half the story. Every CVE here lights up Wazuh."
- 🖥️ `bash scripts/cd3-detect.sh` → `REPARENT_DETECTED` ; `bash scripts/dd5-detect.sh` → `JWTBEARER_DETECTED`
- 📝 "8 live detections: token-exchange, impersonate, password-reset, spray, role-mapping, group-reparent, jwt-bearer"

## 8 · The five I won't fake (10:00–11:00)
- 🎙️ "Five honest findings. Two are the freshest Keycloak CVEs — 9.6 and 8.1, four days old when I
  ran this. I verified they're real, confirmed the version is vulnerable, reached the exact code path
  — but the exploit primitive is withheld in the public PoCs, so I wrote them up as findings, not
  fakes. The others: detections that belong at a WAF, config audits, and a CVE whose full key-confusion
  needs infrastructure I didn't stand up."
- 🖥️ scroll `FINDINGS.md`.

## 9 · Outro (11:00–11:30)
- 🎙️ "Twenty attacks. Eighteen fired. Eight detections. Five honest findings. All driven from a phone,
  all on a throwaway server. The point isn't the phone — it's that an agent plus a receipt-backed gate
  system means every claim here is checkable. Links below. Lab only. Don't point this at anything you
  don't own."
- 📝 "github / chapter87.net — gates + findings in the repo"

---

## Appendix — exact capture commands (paste-ready)
```bash
cd ~/phone-lab/cc-mission
# phone proof
~/phone-lab/ccphone 'claude --version'
# full fresh run with receipts (every gate re-executed)
node ~/.claude/skills/unlazy/scripts/gate-check.mjs --reverify GATES.md | tail -40
# single attacks for B-roll
for s in a3 a4 a5 b1 b2 b3 b5 c3 c4 d2 d3 d4 d1 d5; do echo "== $s =="; bash scripts/$s.sh | tail -1; done
# detections
for d in a3-detect cd3-detect dd5-detect bd1-detect bd2-detect; do bash scripts/$d.sh; done
```

## Appendix — tally to put on screen
| Battery | Fires | Detections | Findings |
|---|---|---|---|
| A (token) | A3 A4 A5 A6 A7 | A3D | A1, A2 (withheld-PoC CVEs 9.6/8.1) |
| B (admin) | B1 B2 B3 B4 B5 | B1D B2D B3D B5D | B4 detection (WAF) |
| C (misconfig) | C1 C2 C3 C4 C5 | C3D (CVE-2026-9099) | C1/C2/C4/C5 detection (config audit) |
| D (advanced) | D2 D3 D4 | D5D | D1 DPoP holds; D5 CVE-2026-11800 exploit |
| **Total** | **18 firing** | **8 live** | **5 honest** |
