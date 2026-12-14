# Termix CLI reference

Verified against `@termix-ssh/cli` 1.4.0 talking to Termix 2.9.2.

## Install and authenticate

```bash
npm install -g @termix-ssh/cli      # standalone binaries are also on the
                                    # GitHub releases page of Termix-SSH/CLI
termix login --url https://termix.example.com
termix login --url URL --username U --password-stdin --totp 123456   # scripted
termix whoami                        # user + session expiry
termix logout
```

Config lives in `~/.config/termix/config.json` (url + username only; the session
token is not stored there in plain form).

For unattended use set `TERMIX_URL` and `TERMIX_API_KEY` instead of logging in.

## Global options

`--url` · `--api-key` · `--json` / `--no-json` · `-q` (ids only) · `--no-color` ·
`--insecure` (skip TLS verification) · `--ca-file <path>` (env `TERMIX_CA_FILE`,
trust extra roots from a PEM file) · `-V`

Output is a table on a TTY and JSON when piped. `-q` prints one id per line, which
is what you want for scripting loops.

## Server plugins

Termix 2.8+ moved the terminal, file manager, docker, tunnels, fleets, snippets
and alerts into server plugins. The CLI reaches them under
`/plugin-api/<pluginId>/...`, and the terminal WebSocket lives at
`/plugin-ws/ssh-terminal/terminal`. Plugin ids are `ssh-terminal`,
`file-manager`, `docker`, `tunnels`, `fleets`, `snippets` (snippets and exec),
and `alerts`. Run `termix plugins` to see which are enabled and which CLI
commands each one adds.

## Commands

| Group | Subcommands |
|---|---|
| `login` | `login [options]` |
| `logout` | `logout` |
| `whoami` | `whoami` |
| `hosts` | `list` `get` `create` `update` `delete` `export` `import` `enroll` |
| `credentials` | `list` `get` `create` `update` `delete` |
| `exec` | `exec <hostId> <command...>` |
| `ssh` | `ssh <hostId>` |
| `files` | `ls` `cat` `get` `put` `mkdir` `rm` |
| `tunnel` | `list` `show` `add` `edit` `remove` `gateway` `start` `stop` |
| `docker` | `ps` `logs` `start` `stop` `restart` `pause` `unpause` |
| `fleets` | `list` `members` `create` `delete` `add-host` `remove-host` `exec` |
| `snippets` | `list` `create` `update` `delete` `run` |
| `sessions` | `list` `revoke` `revoke-all` |
| `users` | `list` `disable` `enable` `invites` |
| `api-keys` | `list` `create` `revoke` (admin only) |
| `alerts` | `list` `dismiss` `undismiss` `delete` |
| `audit-logs` | — (admin only) |
| `access-review` | — (admin only) |
| `version` | — |
| `status` | `status [hostId]` |
| `plugins` | `list` |
| `ops\|actions` | `list` `describe` `run` `runs` `status` `approvals` `approve` `reject` `cancel` |
| `api` | `api [options] <method> <path>` |
| `inject` | `inject [options] [targets...] -- <command...>` |

## hosts create / update / enroll

```
--name <name>
--ip <ip>
--port <port>                     default 22
--username <username>
--auth-type password|key|credential|agent|none   --credential-id implies credential
--key-file <path>
--password <p>                    prefer TERMIX_HOST_PASSWORD (argv is visible)
--key-password <passphrase>       prefer TERMIX_HOST_KEY_PASSWORD
--credential-id <id>
--no-credential                  unbind the saved credential; pass --auth-type
                                 unless --password or --key-file implies it
--folder <folder>
--tags <tags>
--enable-terminal --enable-file-manager --enable-docker --enable-tunnel
```

`--ip` and `--username` are required, plus `--auth-type` or one of
`--password`, `--key-file` or `--credential-id` to infer it. Passing
`--credential-id` alone no longer needs `--auth-type key`: the old HTTP 500
was fixed in CLI 1.1.2.

`hosts update` changes only the fields you pass. `hosts enroll` registers a host
for automated provisioning and requires an API key.

## hosts list / export / import

```
hosts list   --folder <f> --tag <t>
hosts export --output <path> --share
hosts import <file> --overwrite
```

`export` contains **decrypted credentials**. `--share` strips personal fields.
`import` accepts up to 100 hosts per call.

## credentials create / update

```
--name --description --folder --tags
--auth-type password|key --username
--key-file <path> | --password <p>
--key-password <passphrase>
```

`credentials get <id>` returns metadata plus the **derived public key**,
`detectedKeyType`, `hasKey`, `hasKeyPassword`, `usageCount`. Private material is
never printed. Prefer `TERMIX_CREDENTIAL_PASSWORD` /
`TERMIX_CREDENTIAL_KEY_PASSWORD` over flags.

## exec / ssh / files

```
termix exec <hostId> <command...>        # remote exit code; 255 = CLI/API error
termix ssh  <hostId> --command <c> --path <dir> --tmux <session>
termix files ls|cat|mkdir  <hostId>:/path
termix files get <hostId>:/path [local]
termix files put <local> <hostId>:/path
termix files rm  <hostId>:/path [-r]
```

`ssh` opens a WebSocket and therefore needs a **session token**; API keys cannot
open it. `exec`, `files` and `docker` work with an API key.

## snippets / fleets / api-keys

```
snippets create --name --content | --content-file --description --folder
snippets run <id> --host <hostId> --input NAME=VALUE   # repeatable
fleets create --name --description
fleets exec <fleetId> <command...>       # non-zero if ANY host failed
api-keys create --name --user <userId> --expires-at <ISO date>
```

An API key token is displayed **once** and cannot be retrieved again.

## Known issues (2.9.2 / CLI 1.4.0)

- CLI 1.0.1 against a 2.8+ server: `exec`, `files` and `docker` fail with
  HTTP 405 and `ssh` with "Unexpected server response: 200", because the old
  `/ssh/*` and `/docker/*` routes no longer exist. Fix: install
  `@termix-ssh/cli` 1.4.0 or later. `termix version` shows both versions.
- `usageCount` on a credential does not increment for CLI `exec`. Do not use it to
  decide whether a credential works.
- The CLI has **no Proxmox import**. Proxmox discovery and import exist only in
  the web UI.
- `npm install -g` skips the `keytar` install script unless allowed; the session
  still works, but if login stops persisting, check that first.
