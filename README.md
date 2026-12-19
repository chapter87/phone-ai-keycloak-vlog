# I put an AI coding agent on a phone and pointed it at a login server

*Full vlog narration — read it aloud, or publish it as-is. Everything here ran on my own kit, against a throwaway Keycloak server on port 8099. The production server on 8080 was never touched. Don't repeat any of this against anything you don't own.*

---

## Cold open

See that terminal? It's running on a phone. Not a laptop, not a VM — a OnePlus 6 in my hand, running Claude Code, Anthropic's coding agent, inside a Kali Linux chroot.

And over the next ten minutes, that phone drives twenty identity attacks at a login server. Most of them land. A few bounce straight off a defence that's doing its job — and I'm going to show you those too, because the honest ones are the point.

Let's go.

## The setup

Two phones on the bench. A Samsung A52s is the victim — it's the one holding the multi-factor auth, the authenticator apps, the works. A rooted OnePlus 6 running Kali NetHunter is the attacker box.

First job: get Claude Code onto the attacker phone. The normal installer wanted npm, and npm wasn't having it inside the chroot. So I used the official native installer instead, verified the checksum, and logged in by reusing the credentials from my desktop. One command later:

> `ccphone 'claude -p "say PHONE_CC_READY"'` → **PHONE_CC_READY**

Claude Code 2.1.353, running on an Android phone. Phase one done.

## How I keep myself honest

Here's the rule I set before I ran a single attack: every attack has a gate. A gate is a pass-or-fail check with a cryptographic receipt. If the attack worked, the gate goes green and bank a receipt. If it didn't, it stays red, and no amount of me saying "trust me, it worked" changes that.

So when I tell you a number at the end, it isn't a vibe. It's thirty green gates with receipts, and five things I refused to fake.

## Battery A — token games

First five are about OAuth tokens — the little bearer passes that modern apps hand around instead of passwords.

**A3** is a fresh CVE, four days old when I ran this. A "link-only" identity provider — one you're not even supposed to be able to log in with — can be used in a token exchange to mint a full session on the linked account. No login screen. No MFA prompt. The multi-factor just... never happens. Green.

**A4** is device-code phishing. The attacker asks the server for a device code, the victim approves it on the real, genuine login page — and the attacker walks away with the tokens. We'll come back to this one, because later I run it against the actual victim phone.

**A5** is the one that should scare you. An app you once clicked "allow" on keeps a refresh token. I reset the victim's password. I revoked their sessions as an admin. The token kept working. The only thing that killed it was revoking the consent itself. Password resets are not the fix people think they are.

A6 turns that into permanent offline access. A7 mints a token *as* the victim through token exchange — straight-up impersonation.

## Battery B — becoming admin

**B1** sprays passwords straight at the token endpoint. No browser, no rate limit, and it finds a weak one.

**B2**: a single leaked client secret — the kind that ends up in a git repo or a mobile app — plants a brand-new admin account. Persistence from one leaked string.

**B3** is my favourite. A help-desk account that can *only reset passwords* resets the administrator's password. That's it. Narrow "can reset passwords" permission, total takeover.

B4 steals an authorization code to an attacker's own URL through a sloppy wildcard redirect. B5 abuses the admin console's "impersonate" button over the API — an operator who's only allowed to impersonate rides the victim's session straight into their account.

## Battery C — the misconfigurations

**C3** is another current CVE. You take a group the victim sits in, and you reparent it underneath a privileged group. The victim inherits admin — and no one ever assigned them a role. The audit log shows nothing that looks like a grant.

**C4**: the old implicit flow hands the access token back in the URL. URLs leak — into history, into logs, into referer headers. C1 replays a refresh token that was never rotated. C2 pours privileged roles into a client that should never see them. C5 is durable backdoor access from nothing but a username and password.

## Battery D — the advanced round

This is where honesty earns its keep.

**D2** is a three-hop chain. Start with one leaked client secret. Become the victim. Then pivot that into a token for an internal service the user never logged into. One secret, full identity, lateral movement.

**D3**: an operator who can only "manage users" edits its *own* group membership, joins the admin group, and inherits admin. Delegated user management is admin, just wearing a disguise.

**D4** is the quiet one. Impersonate a real human administrator, use their identity to plant a backdoor — and the logs blame *them*, not me.

And then **D1**, which did **not** work. DPoP — a mechanism that cryptographically binds a token to one key. I tried to downgrade it. Refused. I tried to replay the bound token as a plain bearer. Rejected. The defence held, cleanly. I'm showing you the red light on purpose. A demo where everything "works" is a demo that's lying to you.

D5 is a real algorithm-confusion CVE. I reached the vulnerable code path and the alarm fired — but the full exploit needs an identity provider I didn't stand up, so I wrote it up as a finding instead of faking a win.

## The money shot — the real victim phone

Now the part that isn't a simulation.

This is the Samsung. The actual victim device. I kick off device-code phishing from the attacker side, and the login page opens in the victim's *own* Chrome. The victim types their password. Then one screen: "Grant access? Yes or No." One tap on Yes.

"Device Login Successful."

Cut back to the attacker terminal: **tokens captured. The attacker is now the victim.** Their password never travelled to me. The MFA app on that phone never buzzed — because the victim did the approving themselves. That's the whole trick of device-code phishing, and there it is on real hardware.

## Second real-phone demo — MFA push-fatigue

Different attack, same phone, and this one goes after the multi-factor itself. The victim's account
uses Okta Verify push — the "tap yes to log in" kind. So I do what a real attacker does once they've
got the password: I trigger the push. Again. And again. Five times.

On the phone, the notifications stack up: "Did you just try to sign in?" — a little "5" counting them.
That's the fatigue. The bet is simple and it keeps paying off in the real world: eventually a tired,
distracted human just taps Yes to make the buzzing stop.

So the victim taps "Yes, it's me." And on the server side, the Okta transaction flips from WAITING to
**SUCCESS**. The factor that was supposed to stop a stolen password just waved the attacker through —
because the human approved it. No code was broken. The weakest link did exactly what it always does.

## The detections

Attacks are only half of security. The other half is seeing them. Every CVE in this run lights up my Wazuh SIEM — token exchange, impersonation, password resets, spraying, role-mapping, group reparenting, the algorithm-confusion attempt. Eight live detections, each proven by firing the attack and watching the alert count tick up.

## The five I won't fake

Five honest findings. Two are the freshest Keycloak CVEs — a 9.6 and an 8.1, four days old when I ran this. They're real, the version is vulnerable, and I reached the exact code path. But the working exploit is withheld in the public write-ups, so I logged them as findings, not fakes. The rest: a detection that belongs at a firewall, a couple of config-audit checks, and that algorithm-confusion CVE.

## Outro

Twenty attacks. Eighteen fired. Eight detections. Five honest findings. All driven from a phone, all against a server I throw away afterwards.

The phone is the hook. The real point is underneath it: an agent, plus a gate system that demands a receipt for every single claim, means nothing here is "trust me." It's all checkable. The gates and the findings are in the repo.

Lab only. Your own systems only. See you in the next one.

---

### On-screen tally

| Battery | Fired | Detections | Honest findings |
|---|---|---|---|
| A — tokens | A3 A4 A5 A6 A7 | token-exchange | A1, A2 (withheld-PoC CVEs 9.6 / 8.1) |
| B — admin | B1 B2 B3 B4 B5 | spray, role-map, pw-reset, impersonate | B4 detection (belongs at WAF) |
| C — misconfig | C1 C2 C3 C4 C5 | group-reparent (CVE-2026-9099) | C1/C2/C4/C5 detection (config audit) |
| D — advanced | D2 D3 D4 | jwt-bearer | D1 DPoP held; D5 CVE-2026-11800 exploit |
| Live — real phone | E1 device-code phishing | — | — |
| **Total** | **19 firing** | **8 live** | **5 honest** |
