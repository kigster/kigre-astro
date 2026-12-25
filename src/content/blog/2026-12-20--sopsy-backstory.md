---
title: "Death by a Thousand Thumbs: Secrets Management in the Age of AI Agents"
date: 2026-12-20
permalink: "/2026/12/20/sopsy-backstory.html"
category: "Open Source"
tags: ["sopsy", "sops", "age", "secrets", "security", "rust", "direnv", "yubikey", "git-worktrees"]
description: "My VPE Slacked me a .env full of production keys, and sopsy was born. Then 15 agent worktrees fired Touch ID prompts every few seconds, and version 2 was born. The backstory of a Rust CLI that keeps your team's secrets encrypted in Git, up to and including version 2.4."
heroImage: "/assets/images/posts/security/sopsy-key-flow.jpg"
heroAnimation: "https://sopsy-cli.dev/demos/diagram.webp?v=2.4"
comments: true
author: kig
draft: false
---

**The secrets can live in Git. The private keys should not.** That is the idea behind [`sopsy`](https://sopsy-cli.dev), a Rust CLI for keeping development and staging secrets encrypted in your repository, with decryption backed by Touch ID, a YubiKey, or another supported key store. Sopsy uses existing cryptography; it tries to make the human part of secrets management less terrible.

## The .env that arrived over Slack

Sopsy was written to address a very specific problem: developer secrets and API keys. When someone joins the team they get `.env` from someone over highly insecure channels: Slack, email, whatever. If the team is distributed, the most obvious solution - a USB thumb drive - is not an option. Carrier pigeons have better forward secrecy than Slack, but the onboarding time is terrible.

`sopsy` is not meant to store your production secrets in the git repo. People keep saying "don't store your secrets in git", without offering any alternative, and then DM you the secrets. Secrets and API keys are a necessary part of any app, and it's actually not such a bad idea to version control them: that makes it easy to rotate them and audit any changes. So I am 100% for storing them in git. Store them in a separate repo if you are so inclined, or on an internally hosted server; [Gitea](https://about.gitea.com/) is free and trivial to set up. The point is git is not the worst place to store your dev/staging secrets and API keys **as long as they are encrypted**. An added bonus would be having a record of who was granted access, with the important caveat that a Git history of approvals is not a log of who actually decrypted a file.

That is exactly what `sopsy` does, and [version 1.0](/2026/06/28/sopsy-secrets-in-git-secure-enclave.html) did it with the Secure Enclave: a special hardware chip in Apple Silicon Macs, where private keys are created and can never escape. Think Hotel California, but for cryptography. Linux could only decrypt in CI, with a portable key. Not great, but all our devs were on Macs, so for a while it didn't matter.

## How I got here

The project I was working on had an `.env.example` with a bunch of outdated variables, and a whole bunch of missing ones. Which is why during my onboarding the VPE Slacked me their own `.env` (git-ignored, of course. We're not animals).

This **interaction became the birthplace of `sopsy`, because I was floored: many of the variables were identical to production values.** Some vendors give you one API key and tell you to set the environment, instead of provisioning an API key per environment. Shame on them, but we have to deal with it.

I also wanted the secrets in my shell environment, not in a plaintext file. It was a monorepo with many languages, and stuffing a `dotenv` library into every single process was a pain. Conveniently, I use [`direnv`](https://direnv.net) everywhere: it loads a file called `.envrc` whenever you `cd` into a project, once you approve it with `direnv allow`. So `.envrc` would decrypt `.env.encrypted` and export the variables. **Any process started in that folder gets them, without keeping a plaintext `.env` in the repository.** They still exist in process memory and can leak through careless logging, debugging, or a compromised process.

Beautiful. One thumb press when I opened a terminal, and off I went.

## Death by a thousand thumbs

Then I began using Agentic Software Factories (including my own, [openlanes](https://openlanes.ai/)), which heavily rely on git worktrees. I taught the agents to always run `direnv allow`, and they turned out to be excellent students. With 15+ worktrees going in parallel, the laptop started asking for my thumb every few seconds. Those dialogs pop up above everything else, so there was a moment where I couldn't do anything on my computer except authorize it.

I had set out to automate my job, and had successfully been reduced to a thumb.

So I retreated: decrypt by hand into a git-ignored `.env`, and load that instead. Now every worktree needed its own copy, and every time a teammate added a key, everybody had to decrypt again. So I made `.envrc` smarter: it noticed when the encrypted file changed, decrypted it, backed up the old `.env`, and printed a diff in case you had forgotten to encrypt something. It worked. It was also about thirty lines of BASH whose main achievement was putting the secrets back on disk in plain text, which was the one thing I was trying to avoid.

When your workaround needs a backup strategy, it's time to fix the tool.

## Version 2: a key you can unplug

The solution was obvious from the start. YubiKeys provide much more flexibility in terms of caching your tap, and they work on Linux. Thus, version 2.0 was born.

Then I asked three top LLMs to look for security bugs in it. The list was impressively long. Nothing builds character like being roasted by three robots at once. Those reviews helped me find bugs, but I would not call them an independent security audit. Fixing every single one of the flagged problems, plus [a few new features](https://sopsy-cli.dev/new/), got us to 2.2.

The cure for the Touch ID storm is not to turn security off. It is to choose when the hardware asks. A YubiKey key carries two policies, fixed when the key is generated:

| Policy       | `always`         | `cached` (default)                                       | `never` |
| ------------ | ---------------- | -------------------------------------------------------- | ------- |
| PIN (`-c`)   | every decryption | once per session, usually until the YubiKey is unplugged | never   |
| Touch (`-b`) | every decryption | only when 15 seconds have passed since the last touch    | never   |

What I really wanted was "tap once, then leave me alone". The closest thing is the PIN once and no touch at all, so that's what I pick when I join a repository.

> [!NOTE]
> With `age-plugin-yubikey` 0.6.0, which is what Homebrew installs now, this makes a post-quantum key. Your teammates need `sopsy` 2.4 and age 1.4.0 before they approve it, so have everybody upgrade and run `sopsy deps` first. If you followed the earlier version of this post and pinned the plugin to 0.5.1, you can let go of it.

```bash
git switch -c sopsy/add/ada
sopsy join "Ada Lovelace" -s yubikey -c cached -b never
git add .sopsy.yml .sopsy.sha
git commit -m "join: request access for Ada"
git push -u origin sopsy/add/ada    # then open a pull request

# any active member, after reviewing the pull request:
git fetch && git switch sopsy/add/ada
sopsy approve "Ada Lovelace"
git commit -am "approve: grant access to Ada"
git push                            # then merge the pull request
```

Here is that handshake. Notice what never travels: the private key, and the secrets themselves.

```mermaid
sequenceDiagram
    participant Ada as Ada (new member)
    participant Git as Git repository
    participant Grace as Grace (active member)
    Ada->>Ada: sopsy join "Ada Lovelace"<br/>a key is created on her YubiKey
    Ada->>Git: pull request with her<br/>public key in .sopsy.yml
    Grace->>Git: reviews the pull request
    Grace->>Grace: sopsy approve "Ada Lovelace"<br/>re-wraps the data key for Ada
    Grace->>Git: commits, pushes,<br/>merges the pull request
    Git-->>Ada: git pull
    Ada->>Ada: sopsy decrypt .env.encrypted<br/>PIN once, then no prompts
```

And here is the same handshake in a terminal, with one kind of hardware each: Grace has a YubiKey, and Alan joins with the Secure Enclave of his Mac.

<picture><source srcset="https://sopsy-cli.dev/demos/terminal.png?v=2.4" media="(prefers-reduced-motion: reduce)" /><img src="https://sopsy-cli.dev/demos/terminal.gif?v=2.4" width="800" height="1120" alt="Terminal recording of sopsy 2.4: Grace sets up a repository with a YubiKey, Alan joins with a Secure Enclave key, Grace approves, and Alan uses the secret" loading="lazy" /></picture>

*A minute and a half, start to finish. The hardware is simulated for the recording.*

Already a member with a needy key? Swap it in place with `sopsy recipient rotate -s yubikey -c cached -b never`.

So what did we give up? Less than it looks. The private key still never leaves the YubiKey, and a stolen laptop without the YubiKey decrypts nothing. But while it is plugged in and unlocked, any program running as you can decrypt without asking. That is the same trust you already give your SSH agent. Unplug it when you walk away.

> [!NOTE]
> Any other app that talks to the YubiKey, such as a passkey login in your browser, [ends the PIN session](https://github.com/str4d/age-plugin-yubikey#agent-support), so the next decryption asks again. On a YubiKey 4 the PIN cache doesn't work at all.

## Version 2.3: `sopsy dotenv`

With the popups gone, my original `.envrc` could come back. There was just one problem left: the `.envrc`.

Getting a dotenv file into a shell looks like a job for one line of `sed`. The classic is `sed 's/^/export /'`, and it works right up until your file has a comment in it. Then the shell sees a bare `export`, which helpfully prints every exported variable you have, secrets included.

I was smarter than that, of course. I piped the output through direnv's own parser, and recommended it right here in this post. Then I fed it the password `pa$$word#1 with spaces`, and it gave me back `paword`. Which is, admittedly, very secure: even I couldn't log in.

So 2.3 adds two commands.

### `sopsy dotenv decrypt`

It prints one safely quoted `export NAME='value'` line per variable. Comments and blank lines are dropped, and `#`, `$` and spaces survive the trip, as long as such values are quoted in the file. It reads `.env.encrypted` unless you name another file, and this is all the `.envrc` you need:

```bash
# .envrc
watch_file .env.encrypted
sopsy_env="$(sopsy dotenv decrypt)" || exit 1
eval "$sopsy_env"; unset sopsy_env
```

Why not just `eval "$(sopsy dotenv decrypt)"`? Because if decryption fails, `eval` cheerfully evaluates nothing and reports success. Capturing the output first makes a failure an actual failure. The `watch_file` line reloads everything when a pull brings in a teammate's new key.

Thirty lines of BASH became three, and there's no plaintext on disk.

### `sopsy dotenv run`

You may not want the secrets in your shell at all. `sopsy run -- bin/dev` already covers that: it decrypts into the environment of one command. But it starts the program directly, with no shell in between, so nobody is there to expand a `$DATABASE_URL` on the command line. `sopsy dotenv run` puts a `/bin/sh` in the middle:

```bash
sopsy run -- bin/dev                          # the program reads its own environment
sopsy dotenv run -- 'psql "$DATABASE_URL"'    # the command line needs the value
```

Mind the single quotes: without them your own shell expands `$DATABASE_URL` first, finds nothing, and `psql` connects you to wherever it feels like.

Two details I'm fond of:

- **The command starts with a clean environment**: your decrypted values, plus a short allowlist from `.sopsy.yml` (`PATH`, `HOME` and friends). Your personal AWS keys are not invited. Pass `--with-current-env` if you want the rest of the crowd.
- **The values do touch the disk, for a moment**: they go through a temporary file only you can read, and the shell deletes it before your command starts. If even that bothers you, `sopsy run` writes nothing at all.

## While I was writing this post...

...the ground moved under `sopsy`. On December 1st, [age 1.4.0](https://github.com/FiloSottile/age/releases/tag/v1.4.0) shipped with the headline "post-quantum by default". Its author argues that [quantum cryptanalysis timelines have shortened](https://words.filippo.io/crqc-timeline/), so someone could store your encrypted files today and decrypt them once a big enough quantum computer shows up. Your staging Stripe key may not be worth the wait, but the principle stands.

Three of `sopsy`'s own tests went red the moment the new age landed on my machine. So the other half of 2.3 is this:

- **New software keys are post-quantum by default**: the ones in your OS keychain, the CI key, and the break-glass key you lock away for the day every laptop and YubiKey is gone. Use `--no-pq` for a classic key, or `--pq` to get an error instead of a fallback.
- **Everyone needs [`sops`](https://github.com/getsops/sops) 3.12.0 or newer** to work with files encrypted for those keys. `sopsy` checks, and offers `brew upgrade sops` if Homebrew installed yours. In a pipe or `direnv`, it only warns, unless you passed `-y`: a missing terminal is not consent.
- **Existing repositories keep working.** Classic and post-quantum keys mix freely, and nothing is migrated until you rotate a key yourself.

One honest caveat: if a file is encrypted for both classic and post-quantum recipients, the classic recipient path remains a potential future route to the data. In 2.3 the Secure Enclave and YubiKey keys were still classic: the age plugins had just learned to make post-quantum ones, and `sopsy` couldn't use them. So a team on hardware keys was protected from thieves, Slack, and me, but not from the year 20-something.

And then, three days after I published this post, that changed too :)

## Version 2.4: the hardware catches up

**New Secure Enclave and YubiKey keys are now post-quantum by default.** The Enclave needs Apple Silicon, macOS 26 and `age-plugin-se` 0.3.0; a YubiKey needs `age-plugin-yubikey` 0.6.0. `sopsy deps` installs what's missing and offers to upgrade what's too old. Keys you already have keep working, and when you're ready, `sopsy recipient rotate` swaps yours for a new one under the same name.

One thing to know: in the Enclave both halves of the new key stay inside the chip, but on a YubiKey only the classic half does, and the post-quantum half can be read off the device. So somebody would need to get hold of your YubiKey *and* own a quantum computer. If that's who is after your staging Stripe key, you have bigger problems.

What else is in 2.4? Mostly things that stop you from shooting yourself in the foot:

- **Your key can live in 1Password.** `sopsy join "Ada Lovelace" --store 1password` keeps it in your own vault, and you approve each use there. It's a software key, so `sopsy` never picks it for you.
- **The plaintext `file` store is gone.** Yes, a tool whose whole point is to keep secrets off your disk had an option to put your private key on it. Not my finest hour. Old keys still decrypt, and `sopsy doctor` tells you how to move off them.
- **CI keys never touch the disk either.** `sopsy recipient ci --pipe-to 'gh secret set SOPS_AGE_KEY'` hands the private key straight to the command that stores it.
- **`sopsy doctor` tells you when your key is the only way in.** If your laptop dies tomorrow, can anybody still open this project? Better to find out now. `sopsy doctor --all` lists the other projects on your machine too.
- **`keys.txt` gets backups.** An Enclave key is useless without its line in that file. `sopsy` saves a dated copy before every change, and `sopsy keys restore` puts back what's missing.
- **Running `sopsy init` twice is harmless.** It used to replace everybody on the member list with just you, which is a pretty rude thing to do to your team.

A few of these are breaking changes, so read [the list](https://github.com/kigster/sopsy#latest-release-backwards-compatibility) before you upgrade a team.

### Then I tried it with three YubiKeys

`sopsy` has over 1,400 automated tests, and the YubiKey tests use a fake device. I happen to own three real ones, so before the release I sat down and went through all of them by hand. You can probably guess where this is going.

I started with the Bio, the one that reads your thumb. `sopsy` said it was available. Great! Except that my model has no PIV, which is the part of a YubiKey where `age` keys live, so there was no way it could ever work. That would have been a very annoying bug for some people. Now `sopsy` checks, and tells you why it can't use it.

Next was a YubiKey 5C from 2020, which is so tiny that it's barely bigger than the USB-C plug itself. The first key worked. I made a second one, typed my PIN, waited... and got an error. HUH? It took me a while to realize that I simply forgot to touch the thing. It was sitting there blinking at me, but nothing on the screen ever said "touch the key"!

So I went looking for whose job that is, and it turns out everybody had already thought about it. The YubiKey plugin used to print a message, and then its author [took it out on purpose](https://github.com/str4d/age-plugin-yubikey/issues/44#issuecomment-1114074172), because the program that calls the plugin should be the one to say it's waiting. Fair enough, and `age` does say it, after five seconds. `sops` has the very same message in its code, but it goes to a log level that is hidden by default, so you never see it. Argh!

Now `sopsy` prints it for you, black on yellow, and blinking if your terminal still allows such things.

The last one is the YubiKey 5C NFC that I actually use, with a key I made back in November with the old plugin. That one just worked. Phew.

## Where the security boundary actually is\n\nThis is the part I would want to read before trusting any tool that handles my keys. `sopsy` is primarily for **development and staging** credentials, not a replacement for a production secrets manager. It protects encrypted files at rest and makes access changes reviewable, but it does not make an already-compromised development machine safe.\n\n| What goes wrong | What sopsy does, and does not, protect |\n| --- | --- |\n| Somebody clones or steals the Git repository | They get encrypted files and public recipients, not the private decryption keys. This assumes recipient keys remain uncompromised and the cryptography holds. |\n| A new teammate needs access | They request access with a public key; an existing member reviews and approves it in a pull request. Verify the person and key out of band. |\n| A laptop is stolen while its YubiKey is elsewhere | The hardware-held private key is not on the laptop. A software or previously exported key changes that calculation. |\n| Malicious code runs as an authorized developer | If that code can access a live decrypted environment, or use an unlocked key, sopsy cannot stop it reading the secret. Cached PIN/no-touch mode deliberately trades prompt frequency for this exposure. |\n| Someone is removed from the team | Re-keying can exclude their recipient from *future* ciphertext. It cannot revoke secrets they already copied, nor erase older Git history. Rotate the underlying service credentials when access must truly end. |\n| A secret changes | Git records changes to encrypted files and access metadata. It does **not** record every decryption or prove who read a secret. |\n| A command receives decrypted credentials | The values are exposed to that process and potentially its children, diagnostics, logs, swap, and crash reports. `sopsy dotenv run` also uses a short-lived restricted temporary file; `sopsy run` avoids that file. |\n\nThe distinction is important: hardware-backed keys reduce opportunities to *steal a private key*. They do not make a process holding plaintext magically trustworthy.\n\n## Which keys are post-quantum?\n\nThese are the combinations described here for sopsy 2.4, rather than a promise that every old key in every repository has already migrated.\n\n| Key store | New-key behavior / requirements | What remains on hardware |\n| --- | --- | --- |\n| Software keys (OS keychain, CI, recovery) | Post-quantum by default; `--no-pq` selects classic, `--pq` requires support rather than fallback. | No dedicated hardware boundary is implied by this storage choice. |\n| Apple Secure Enclave | Post-quantum with Apple Silicon, macOS 26, `age-plugin-se` 0.3.0. | Both components of the new key stay in the Enclave, per the plugin behavior described above. |\n| YubiKey | Post-quantum with `age-plugin-yubikey` 0.6.0; verify PIV support. | Classic component stays on hardware; the post-quantum component is readable from the device. |\n| Older hardware keys | Continue to work; rotate a recipient to get the new key type. | Depends on the existing key/plugin. |\n\nSOPS 3.12.0 or newer and compatible age tooling are required for the post-quantum recipients described here. Run `sopsy deps` on each machine and in CI before rotating a team. **Mixed classic and post-quantum recipients do not provide uniform post-quantum protection.** This is a compatibility summary of the documented setup, not a cryptographic audit.\n\n## A word about the Rust

How do you talk to the Secure Enclave and a YubiKey from Rust? You don't. You delegate the cryptography to people who are better at it: `sops`, `age`, [`age-plugin-se`](https://github.com/remko/age-plugin-se) and [`age-plugin-yubikey`](https://github.com/str4d/age-plugin-yubikey). `sopsy` handles the humans: keys, onboarding, approvals and re-keying.

The part that took real care was the [symlink guard](https://github.com/kigster/sopsy/issues/95). A symlink in a shared repo could send your decrypted `.env` somewhere else, so `sopsy` refuses to follow one. Checking first is not enough, because a link can be swapped in between the check and the write, so files `sopsy` writes itself are opened with `O_NOFOLLOW`, and a test swaps a link in mid-flight to prove it.

We found another one on the day of the 2.4 release. `sopsy` often prints the next command for you to copy and paste, and sometimes your teammate's name is in it. But a name is just some text from a pull request, so what happens if somebody calls themselves `grace $(rm -rf ~)`? I was putting names in double quotes, which looks perfectly safe, except that your shell will happily run whatever is inside `$(…)` even in double quotes. Now they are quoted for the shell, and there is a test that feeds the printed command to a real one. If your CLI prints commands for people to paste, go check yours, I'll wait.

## Back where I started

Here is the whole journey in one picture. It is, embarrassingly, a circle:

```mermaid
flowchart TD
    A["1. Decrypt on every cd<br/>no plaintext on disk"] -->|"a Touch ID storm<br/>across 15+ worktrees"| B["2. Decrypt by hand,<br/>load a plaintext .env"]
    B -->|"a stale .env<br/>after every pull"| C["3. Thirty lines of BASH<br/>that decrypt for you"]
    C -->|"plaintext on disk,<br/>growing complexity"| D["4. A YubiKey key:<br/>PIN once, no touch"]
    D -->|"sopsy dotenv decrypt"| E["Decrypt on every cd:<br/>no plaintext, no popups"]
```

Why use `sopsy` today:

- Your development and staging secrets live in Git, encrypted and versioned. `git log` shows repository changes, not who decrypted a secret.
- Nobody Slacks a `.env` to a new hire again. They run `sopsy join`, a teammate approves the pull request, and that's the whole onboarding.
- Hardware key stores can keep decryption key material off disk. The protection differs by store and post-quantum key type; see the compatibility table above.
- You choose how often the hardware asks for your thumb or PIN. Your thumb has other things to do.

Here is what that looks like in a terminal: Grace Hopper sets up a repository with her key on a YubiKey, and encrypts the team's secrets.

<script src="https://asciinema.org/a/IEWV1JX2Qh12mwbs.js" id="asciicast-IEWV1JX2Qh12mwbs" async="true"></script>

<noscript>

[Watch the recording on asciinema](https://asciinema.org/a/IEWV1JX2Qh12mwbs)

</noscript>

If your team still onboards with a `.env` in a DM and you want to give it a try:

```bash
brew install kigster/tap/sopsy   # or: cargo install sopsy
sopsy init
```

The docs are at [sopsy-cli.dev](https://sopsy-cli.dev), and the source is on [GitHub](https://github.com/kigster/sopsy). Issues and pull requests are welcome. Please don't Slack them to me.
