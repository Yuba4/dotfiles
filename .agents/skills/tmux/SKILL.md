---
name: tmux
description: Use the tmux CLI to split panes beside your own, open windows, send commands and keys, read pane output, wait for commands to finish, and close panes. Use when the user asks to split, open a pane or tab, run something beside you, or read another terminal while Claude Code runs inside tmux.
---

# tmux

Control panes and windows of the tmux server you are running in.

## Check where you are

```sh
echo "TMUX=$TMUX TMUX_PANE=$TMUX_PANE"
```

- `TMUX_PANE` (for example `%0`) is your own pane. Use it as the target for splits beside you.
- If `TMUX` is empty, you are not inside tmux. Splitting beside yourself is impossible. Tell the user to start `tmux new -s main` and relaunch `claude --continue` inside it. Do not start a hidden server to pretend it worked.
- Inspect the current layout before acting:

```sh
tmux list-panes -a -F '#{session_name}:#{window_index} #{pane_id} #{pane_current_command} #{pane_width}x#{pane_height} active=#{pane_active}'
```

## Terminology

| User term | tmux term | Command |
| --- | --- | --- |
| Session, workspace | session | `tmux new-session -d -s NAME` |
| Tab | window | `tmux new-window` |
| Pane, split | pane | `tmux split-window` |
| Maximize a pane | zoom | `tmux resize-pane -Z -t PANE` |

## Rules

- **Always target by pane ID** (`%N`) returned by `-P -F '#{pane_id}'`. Indexes like `0.1` shift when panes close.
- **Pass `-d` when creating panes or windows** so focus stays on your pane. Omit it only when the user wants to look at the new pane.
- **zsh does not word-split variables.** Never store `tmux -L x` in a variable and run `$T ...`. Call `tmux` directly or define a function.
- **Separate shell calls do not keep variables.** Pass the pane ID literally in later calls.
- **Check the state before retrying** a command whose result is unclear, to avoid duplicate panes.
- Do not kill the tmux server or panes you did not create unless the user asks.

## Split beside your pane

```sh
tmux split-window -h -d -t "$TMUX_PANE" -c "$PWD" -P -F '#{pane_id}'
```

- `-h` puts the new pane on the right. `-v` puts it below. Add `-b` to place it left or above.
- `-l 30%` sets the new pane's size.
- Append a command to run it as the pane's program, for example `... -F '#{pane_id}' 'ssh ubuntu-server'`. The pane closes when that program exits. To keep a usable shell, create the pane empty and send the command instead.

## Open a window (tab)

```sh
tmux new-window -d -n Logs -c "$PWD" -P -F '#{pane_id}'
```

## Send commands and keys

```sh
tmux send-keys -t %1 -l 'npm run dev'
tmux send-keys -t %1 Enter
```

- `-l` sends the text literally, so words like `Enter` or `C-c` inside it are not treated as keys.
- Key names: `Enter`, `C-c`, `Escape`, `Up`, `Tab`, `q`.
- Stop a running program with `tmux send-keys -t %1 C-c`.

## Read a pane

```sh
tmux capture-pane -p -J -t %1 | sed '/^$/d' | tail -40
```

- `-J` joins wrapped lines. `-S -200` includes 200 lines of scrollback.
- `-e` keeps color escape sequences. Use it only when checking colors.

## Wait for a command to finish

tmux does not report when a command sent with `send-keys` ends. Use a wait channel:

```sh
tmux send-keys -t %1 -l 'npm test; tmux wait-for -S done-%1'
tmux send-keys -t %1 Enter
timeout 300 tmux wait-for done-%1
tmux capture-pane -p -J -t %1 -S -200 | sed '/^$/d' | tail -40
```

- To get the exit status, append `; echo "EXIT=$?"` before the `wait-for -S` part and read it from the capture.
- For servers and other long-running programs, do not wait. Capture the pane until a ready message appears.
- If `timeout` ends the wait, the command may still be running. Capture the pane before deciding.

## Maximize, swap, close

```sh
tmux resize-pane -Z -t %1
tmux swap-pane -s %1 -t "$TMUX_PANE"
tmux kill-pane -t %1
```

`resize-pane -Z` toggles, so run it again to restore the layout.

## Other machines

- Run commands on a remote host in a pane: split with `'ssh HOST'` or send `ssh HOST` to a pane.
- For work that must survive disconnects, start tmux on the remote host and attach with `ssh -t HOST tmux new -A -s main`.
- A remote tmux nested inside local tmux uses the same prefix key. Control it with `ssh HOST tmux send-keys ...` and `ssh HOST tmux capture-pane -p ...` instead of typing into the nested session.
- Copy files with `scp`.

## Report the result

Capture the pane and confirm the expected output before saying a command succeeded. Name the pane ID and what is running in it.
