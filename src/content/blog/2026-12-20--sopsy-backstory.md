---
title: "Sopsy: backstory and why you should use it today"
date: 2026-12-20
permalink: "/2026/12/20/sopsy-backstory.html"
category: "Open Source"
tags: ["sopsy", "sops", "age", "secrets", "security", "rust", "direnv", "yubikey", "git-worktrees"]
description: "My VPE Slacked me a .env full of production keys, and sopsy was born. Then 15 agent worktrees fired Touch ID prompts every few seconds, and version 2 was born. The backstory of a Rust CLI that keeps your team's secrets encrypted in Git."
heroImage: "/assets/images/posts/security/sopsy-key-flow.gif"
comments: true
author: kig
draft: false
---

**[`sopsy`](https://sopsy-cli.dev) is a CLI written in Rust. Its purpose is to provide a secure way to store secrets encrypted and auditable in your Git repo. Decrypt with Touch ID or a YubiKey**.

## Dealing with Secrets and API keys, in Dev

Sopsy was written to address a very specific problem: developer secrets and API keys. When someone joins the team they get `.env` from someone over highly insecure channels: Slack, email, whatever. If the team is distributed, the most obvious solution - a USB thumb drive - is not an option.

`sopsy` is not meant to store your production secrets in the git repo. People keep saying "don't store your secrets in git", without offering any alternative. Secrets and API keys are a necessary part of any app, and it's actually not such a bad idea to version control them: that makes it easy to rotate them and audit any changes. So I am 100% for storing them in git. Store them in a separate repo if you are so inclined. Push it to an internally hosted git repository; [Gitea](https://about.gitea.com/) does a great job at being free and trivial to set up. The point is git is not the worst place to store your dev/staging secrets and API keys **as long as they are encrypted**. An added bonus would be if the chain of custody (i.e. who can decrypt) was also enforced.

That is exactly what `sopsy` does, and [version 1.0](/2026/06/28/sopsy-secrets-in-git-secure-enclave.html) used the Secure Enclave: a special hardware chip available only on Apple Silicon Macs, where private keys are created and can never escape it. Linux was out of scope: a Linux box could only decrypt in CI, with a portable key. Not great. But all our devs were on Macs, so for a while it didn't matter.

## Version 2

Why this version came into being is not hard to understand: of course proper Linux support was high on the list, but it was the Secure Enclave and having to constantly "reach for my thumb" that ended up driving me nuts.

You see, the enclave asks for Touch ID every time you attempt to decrypt something. This may be OK if you are only using it to, say, boot your app locally in dev mode once a day. Which works, because most modern frameworks tend to auto-reload any code changes live.

Another reason is that `dotenv` is a library that must be loaded and configured for those variables to show up. I was working in a monorepo that had many languages, and so stuffing that library into every single process was a pain. I wanted the keys to appear in my shell environment, without being on the disk in plain text.

Conveniently, I am a big fan of using `direnv` in most of my projects, and so from the beginning I came up with a pattern that seemed to satisfy these requirements.

### Direnv

If you are not familiar with `direnv`, it's a [fantastic tool](https://direnv.net) that loads the file `.envrc` anytime you `cd` into a project that has one. You also must explicitly approve `direnv` doing so by running `direnv allow` in the folder. Anytime `.envrc` changes, you must re-approve it. If your `.envrc` sources additional files, you can declare them so `direnv` watches them too.

The project I was working on had `.env.example` with a bunch of outdated variables, and a whole bunch of missing variables required for running the app in development.

Which is why during my onboarding the VPE Slacked me their own `.env` (git-ignored, of course).

This **interaction became the birthplace of `sopsy`, because I was floored: many of the variables were identical to production values (some vendors give you one API key and tell you to set the environment, instead of provisioning an API key per environment).** Shame on them, but we have to deal with it.

So `.env` is a pretty common way to load API keys and other secrets, and libraries for it exist in every language. But one of the things I built for that team was the setup script, written in BASH, that shaved the onboarding time from days to 30 minutes. So I decided on the following pattern: `.envrc` will load `.env.encrypted` by decrypting it and exporting the variables into the shell environment. **From there they would be available to any process started in that folder, and there would be no secrets lying around in plain text.**

It looked something like this:

```bash
# .envrc
eval "$(sopsy decrypt .env.encrypted | direnv dotenv bash /dev/stdin)"
```

Piping through `direnv dotenv` lets direnv's own parser handle quotes, comments and blank lines, and nothing touches the disk.

This worked well while I coded in the repo manually, and I could tolerate pressing my thumb when I opened the first terminal window and `cd`'d into the folder.

But once I began using Agentic Software Factories (including my own, [openlanes](https://openlanes.ai/)), which heavily rely on worktrees, things went haywire pretty rapidly. I had to educate the agents to always run `direnv allow`, and once I did that, the laptop started asking for my thumb every few seconds while the agents were parallelizing project work across 15+ worktrees. Ugh. There was a moment where I couldn't do anything on my computer due to a rapid fire of authorization dialog boxes, which are high priority and pop up above everything else.

## What to do?

My next iteration was the following change:

```bash
# .envrc
dotenv_if_exists .env
```

So the idea is to decrypt the git-ignored file manually, and then load that from `.envrc`.

This was... better. But the agents still needed to copy the git-ignored `.env` file to each worktree and run the same `direnv allow`.

Worse, if someone added a new key to the encrypted file and I pulled those changes, I had to manually decrypt the file again. And not just me: every developer on the project. So the `.envrc` needed to get a bit smarter.

The next version did get smarter. But it sacrificed the "no plain text secrets on disk" requirement for convenience: decrypt the encrypted file whenever it changed since `.env` was last decrypted from it, but save the old `.env` in case the user forgot to commit their changes by encrypting them first. It compares content, not timestamps, because editing `.env` after a pull would otherwise hide a teammate's new keys. The warning is self-explanatory.

```bash
# .envrc: reload whenever a pull changes the encrypted file
watch_file .env.encrypted

# Decrypt whenever .env.encrypted differs from the version .env came from.
# Keep the old .env under a unique name in case it held keys nobody
# encrypted yet. (sopsy's .gitignore covers .env.*, backups included.)
if [[ -f .env.encrypted ]]; then
  current="$(git hash-object .env.encrypted)"
  if [[ ! -f .env || "$(cat .env.source 2>/dev/null)" != "$current" ]]; then
    backup=""
    if [[ -f .env ]]; then
      backup="$(mktemp ".env.$(date +%Y%m%d-%H%M%S).XXXXXX")" # never reused
      mv .env "$backup"
    fi

    if ! sopsy decrypt -w .env.encrypted >/dev/null; then
      echo "Decryption failed, keeping your old .env."
      [[ -n "$backup" ]] && mv "$backup" .env
    else
      echo "$current" > .env.source
      if [[ -n "$backup" ]] && ! diff -q .env "$backup" >/dev/null; then
        echo "Your .env was replaced by the repository version; the old one"
        echo "is in $backup. Reconcile the differences and encrypt them:"
        diff .env "$backup"
      elif [[ -n "$backup" ]]; then
        rm -f "$backup" # identical: nothing to reconcile
      fi
    fi
  fi
fi

dotenv_if_exists .env
```

You see where this is going. We are adding complexity and giving up our requirements, because of three problems:

1. If you use `.env`, which is git-ignored, you might have added some new secrets and forgotten to encrypt them. The moment `sopsy` decrypts the repo version, your custom keys are overwritten.
1. We still have a plaintext `.env` on disk.
1. We still get the Touch ID popup way too often.

The solution was obvious from the start. YubiKeys provide much more flexibility in terms of caching your tap, and they work on Linux.

Thus, version 2.0 was born.

## Version 2.2

And then I decided to get three top LLMs to look for security bugs in version 2.0.

The list was impressively long.

After fixing every single one of the flagged problems and [adding a few new features](https://sopsy-cli.dev/new/), such as `-w` and others, version 2.2 is what I use today.

## Making your life easier without sacrificing security

The cure for the Touch ID storm is not to turn security off. It is to choose when the hardware asks. A YubiKey key carries two policies, fixed when the key is generated:

| Policy       | `always`         | `cached` (default)                                       | `never` |
| ------------ | ---------------- | -------------------------------------------------------- | ------- |
| PIN (`-c`)   | every decryption | once per session, usually until the YubiKey is unplugged | never   |
| Touch (`-b`) | every decryption | only when 15 seconds have passed since the last touch    | never   |

What I really wanted was "tap once, then leave me alone while the key is plugged in". The YubiKey can't do that for touch: its touch cache is a fixed 15 seconds. The closest thing is the PIN once and no touch at all, so that's what I pick when I join a repository:

```bash
git switch -c sopsy/add/ada
sopsy join "Ada Lovelace" -s yubikey -c cached -b never
git add .sopsy.yml .sopsy.sha
git commit -m "join: request access for Ada"
git push
# any active member, after reviewing the pull request:
sopsy approve "Ada Lovelace"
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
    Grace->>Git: sopsy approve "Ada Lovelace"<br/>re-wraps the data key for Ada
    Git-->>Ada: git pull
    Ada->>Ada: sopsy decrypt .env.encrypted<br/>PIN once, then no prompts
```

`-t` (`--without-touch-id`) is shorthand for `-b never`. After approval, the first decryption after you plug the YubiKey in asks for the PIN, and then nothing asks again, in any worktree, shell or agent, until you unplug it:

```mermaid
stateDiagram-v2
    direction LR
    Unplugged --> Locked: plug in
    Locked --> Unlocked: first decryption<br/>asks for the PIN
    Unlocked --> Unlocked: later decryptions<br/>ask nothing
    Unlocked --> Locked: another app uses<br/>the YubiKey
    Unlocked --> Unplugged: unplug
```

The one surprise, per the [`age-plugin-yubikey` docs](https://github.com/str4d/age-plugin-yubikey#agent-support): any other app that talks to the YubiKey, such as a passkey login in your browser, also ends the session, and the next decryption asks for the PIN again. On a YubiKey 4 the PIN cache doesn't work at all.

Already a member with a key that asks every time? The policies are baked into the key, so swap it in place, and sopsy re-wraps the data key for the new key:

```bash
sopsy recipient rotate -s yubikey -c cached -b never
```

So what did we give up? Less than it looks:

- The private key still never leaves the YubiKey.
- Unplug it and nothing decrypts. Plug it back in and the PIN is required again.
- A stolen laptop without the YubiKey decrypts nothing.

What you do give up: while the YubiKey is plugged in and unlocked, any program running as you can decrypt without asking. That is the same trust you already give your SSH agent. Unplug it when you walk away.

And with that, the very first `.envrc` from this story works again: no plaintext on disk, and no popups.

```bash
# .envrc
eval "$(sopsy decrypt .env.encrypted | direnv dotenv bash /dev/stdin)"
```

Or skip the shell entirely with `sopsy run -- bin/dev`, which decrypts into one command's environment and writes nothing to disk.

## A word about the Rust

The honest answer to "how do you talk to the Secure Enclave and a YubiKey from Rust?" is that `sopsy` doesn't: encryption and decryption are delegated to [`sops`](https://github.com/getsops/sops), `age` and two age plugins, [`age-plugin-se`](https://github.com/remko/age-plugin-se) and [`age-plugin-yubikey`](https://github.com/str4d/age-plugin-yubikey), and the Rust side orchestrates them: it generates identities, keeps the key handles `sops` finds through `SOPS_AGE_KEY_FILE`, and re-wraps the data key when a member is approved or removed. The part that took real care was the [symlink guard](https://github.com/kigster/sopsy/issues/95): every file `sopsy` reads or writes inside a repository must be a real file, so a symlink is refused with an error that names both the link and its target, never followed. Checking first is not enough, because a link can be swapped in between the check and the write, so every file `sopsy` writes itself is opened with `O_NOFOLLOW` (via `OpenOptionsExt::custom_flags`), which turns that race into an `ELOOP` error instead of a write through the link. The encrypted files are a different story: `sops` rewrites those in place, outside `sopsy`'s control, so there the race can only be narrowed, not closed. A test-only seam right before the `open` lets the test suite swap a link in mid-flight, proving that the repository config files sopsy writes (`.sopsy.yml`, `.sopsy.sha`, `.sops.yaml` and `.gitignore`) never follow one.

## While I was writing this post...

...the ground moved under `sopsy`. On December 1st, [age 1.4.0](https://github.com/FiloSottile/age/releases/tag/v1.4.0) shipped with the headline "post-quantum by default". Its author argues that [quantum cryptanalysis timelines have shortened](https://words.filippo.io/crqc-timeline/), and that files encrypted to the original X25519 keys could become decryptable retroactively, by anyone who stores the ciphertext today and waits for a big enough quantum computer.

The change came in two steps:

- [age 1.3.0](https://github.com/FiloSottile/age/releases/tag/v1.3.0) added hybrid post-quantum keys, ML-KEM-768 combined with X25519. The recipients start with `age1pq1…`, the identities with `AGE-SECRET-KEY-PQ-1…`, and you had to ask for one with `age-keygen -pq`.
- age 1.4.0 flipped the default: plain `age-keygen` now makes a hybrid key, a classic one takes `age-keygen -pq=false`, and `age` warns whenever a classic key is used.

`sops` learned to read hybrid recipients in [3.12.0](https://github.com/getsops/sops/blob/main/CHANGELOG.md) ([#2033](https://github.com/getsops/sops/pull/2033)). An older `sops` cannot encrypt, edit or re-key a file for an `age1pq1…` recipient.

And that is where `sopsy` got caught. It runs `age-keygen` to make every software key: the `keychain` and `file` stores, the CI key, and the portable break-glass key, the one you print and lock away in 1Password for the day every laptop and YubiKey is gone. Once age 1.4.0 landed on my machine, three of `sopsy`'s own store tests went red on the new `AGE-SECRET-KEY-PQ-1` prefix. A team member on an old `sops` would have hit something worse: a teammate's new key that their `sops` could not encrypt for.

`sopsy` 2.3.0, released with this post, makes post-quantum the default and handles the stragglers:

- **New software keys are post-quantum by default.** With `sops` 3.12.0+ and age 1.3.0+, `sopsy` asks `age-keygen` for a hybrid key. Every command that generates one (`init`, `join`, and `recipient keygen`, `rotate`, `break-glass` and `ci`) takes two new flags:

  | Flags     | Key                                                                                                           |
  | --------- | ------------------------------------------------------------------------------------------------------------- |
  | neither   | Post-quantum when `sops` and age support it, classic X25519 otherwise, with a warning naming what to upgrade. |
  | `--pq`    | Post-quantum, or an error naming what to upgrade. Never a silent downgrade.                                   |
  | `--no-pq` | Classic X25519, which every `sops` reads: for a team whose members cannot upgrade `sops` yet.                 |

- **The key type never depends on age's default.** `sopsy` always passes `-pq` or `-pq=false` explicitly and checks the prefix of the key that comes back, because age 1.3 defaults to classic and 1.4 to post-quantum. Only an age older than 1.3.0, which rejects the flag, gets called without it.

- **`sopsy` checks the `sops` version before every command.** It is one `sops --version`, about 10 ms, with no network. When `sops` is older than 3.12.0 and Homebrew installed it, `sopsy` offers `brew upgrade sops`: it asks at a terminal, and upgrades without asking only under `-y`. With no terminal and no `-y`, as in a pipe, a git hook or direnv's `eval "$(sopsy decrypt …)"`, it never upgrades: a missing terminal is not consent to change your system. It warns on stderr instead, keeping the decrypted output on stdout clean, and new keys fall back to classic.

- **`sopsy doctor` and `sopsy deps` know about it too.** `doctor` reports whether your `sops` reads post-quantum keys, and whether `.sops.yaml` lists a recipient your `sops` cannot read. `deps` offers the same upgrade, and a `sops` that Homebrew did not install gets a warning to upgrade it yourself, since upgrading Homebrew's copy would fix nothing.

```bash
brew upgrade sopsy                        # 2.3.0
sopsy recipient rotate -s keychain        # replace your key with a post-quantum one
sopsy recipient keygen -s file --no-pq    # a classic key, for a team still on an old sops
```

Existing repositories keep working unchanged. Classic and post-quantum recipients mix freely in one `.sops.yaml`: `sops` wraps the data key for each, so a classic key still decrypts after a post-quantum member is approved, and nothing is migrated until you rotate a key yourself.

```mermaid
flowchart TD
    A["any sopsy command"] --> V{"sops 3.12.0<br/>or newer?"}
    V -->|yes| PQ["new keys are<br/>post-quantum"]
    V -->|no| B{"installed by<br/>Homebrew?"}
    B -->|no| W["warn on stderr:<br/>new keys are classic"]
    B -->|yes| C{"-y, or a yes<br/>at a terminal?"}
    C -->|yes| U["brew upgrade sops"]
    C -->|"no, or no terminal"| W
    U --> PQ
```

One honest caveat. `sops` wraps a file's data key separately for every recipient, so a file is only as quantum-resistant as its weakest recipient. The Secure Enclave and YubiKey identities are P-256 keys, which is classical cryptography, and their plugins make their own key types, so `sopsy` refuses `--pq` together with `-s enclave` or `-s yubikey`. Getting a whole team to post-quantum means post-quantum support in those plugins. Until then, a post-quantum break-glass key ensures that the one key you store offline for years, which is exactly the "store now, decrypt later" target, is not the weak link: on a Secure Enclave Mac, `sopsy init --pq` keeps your Touch ID key and makes the break-glass key post-quantum.

## Conclusion

Here is the whole journey in one picture, from my first `.envrc` and back:

```mermaid
flowchart TD
    A["1. Decrypt on every cd<br/>no plaintext on disk"] -->|"a Touch ID storm<br/>across 15+ worktrees"| B["2. Decrypt by hand,<br/>load a plaintext .env"]
    B -->|"a stale .env<br/>after every pull"| C["3. Auto-decrypt<br/>when the repo changes"]
    C -->|"plaintext on disk,<br/>growing complexity"| D["4. A YubiKey key:<br/>PIN once, no touch"]
    D -->|"step 1 works again"| E["Decrypt on every cd:<br/>no plaintext, no popups"]
```

Why use `sopsy` today:

- Your secrets live in git, encrypted, with their full history: rotate them in a pull request, audit them with `git log`.
- Nobody Slacks a `.env` to a new hire again. They run `sopsy join`, a teammate approves the pull request, and that's the whole onboarding.
- Private keys live in hardware, in the Secure Enclave or on a YubiKey, so there is nothing on disk to steal.
- You choose how often the hardware asks for your thumb or PIN, instead of turning security off to make the prompts stop.

Here is what that looks like in a terminal: Grace Hopper sets up a repository with her key on a YubiKey, and encrypts the team's secrets.

<script src="https://asciinema.org/a/IEWV1JX2Qh12mwbs.js" id="asciicast-IEWV1JX2Qh12mwbs" async="true"></script>

<noscript>

[Watch the recording on asciinema](https://asciinema.org/a/IEWV1JX2Qh12mwbs)

</noscript>

If your team still onboards with a `.env` in a DM, try it this week:

```bash
brew install kigster/tap/sopsy   # or: cargo install sopsy
sopsy init
```

The docs are at [sopsy-cli.dev](https://sopsy-cli.dev), and the source is on [GitHub](https://github.com/kigster/sopsy). Issues and pull requests are welcome.
