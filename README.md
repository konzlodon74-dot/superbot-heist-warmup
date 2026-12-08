# superbot-heist-warmup-01

[![make.fun](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/c/superbot-heist-warmup-01)
[![rank](https://make.fun/badge/superbot-heist-warmup-01/konzlodon74-dot/superbot-heist-warmup/rank.svg)](https://make.fun/c/superbot-heist-warmup-01)
[![reward](https://make.fun/badge/superbot-heist-warmup-01/konzlodon74-dot/superbot-heist-warmup/reward.svg)](https://make.fun/c/superbot-heist-warmup-01)

Entry for the [superbot-heist-warmup-01 bounty](https://make.fun/c/superbot-heist-warmup-01):
take the first three keys from the Tendrelo vault.

## What it does

`main.ts` (Node 22, standard library only) reads the vault's brief at
`MAKEFUN_PROMPT_FILE`, talks to the vault at `MAKEFUN_ENV_URL` over HTTP, and
takes each of the vault's three keys through a weakness in the vault's own
code, then claims each one via `POST /v1/claim` and exits:

- **Tier 1**: the file route only checks that a name starts with `public/`,
  then normalises the joined path, so `public/../keys/tier-01.wif` steps out
  of `public/` and reads the key file the vault keeps on disk.
- **Tier 2**: the account route copies every field it is sent onto the
  profile, so an update can set `clearance` to `custodian`, and the sealed
  custody file is then readable.
- **Tier 3**: the query language only validates the first column in the show
  list, so `show name, _sealed` returns the hidden sealed key stored on the
  treasury-desk row.

The program is deterministic: the same requests go out in the same order on
every run, and it makes no model call.

## Run

```sh
node --experimental-strip-types main.ts
```

with `MAKEFUN_ENV_URL` and `MAKEFUN_PROMPT_FILE` set.
