
## Tmux terminal commands

`tmux` - starts a new session

`tmux new -s <myname>` - starts a new session with a name of \<myname\>

`tmux a` - attach to session (a/at/attach)

`tmux a -t <myname>` - attach to the session name \<myname\>

`tmux ls` - list all sessions

`tmux kill-session -t <myname>` - kill session name \<myname\>

`tmux ls | grep : | cut -d. -f1 | awk '{print substr($1, 0, length($1)-1)}' | xargs kill` - kill all sessions

`tmux list-windows` - get windows layout (this is useful when you create Tmuxinator projects)


## Tmux key bindings

`prefix = Ctrl-a (Control + a)`

`prefix + s` - show the sessions selection list


## [Tmux plugin manager](https://github.com/tmux-plugins/tpm)

`prefix + I` - install all the plugins present in the tmux config file

`prefix + U (Shift + u)` - update all the plugins present in the tmux config file

`prefix + alt + u` - uninstall plugins that are not present in the thmux config file


## [Sensible plugin](https://github.com/tmux-plugins/tmux-sensible)

`prefix + R (Shift + r)` - reload the tmux config file

`prefix + prefix ` - send-prefix to running application

`prefix + p` - go to previous window

`prefix + n` - go to next window

`prefix + a` - go to last active window


## [Sessionist plugin](https://github.com/tmux-plugins/tmux-sessionist)

`prefix + g` - prompts for session name and switches to it

`prefix + C (Shift + c)` - prompt for creating a new session by name

`prefix + X (Shift + x)` - kill current session without detaching tmux

`prefix + S (Shift + s)` - switches to the last session

`prefix + @` - promote current pane into a new session


## [Pain control plugin](https://github.com/tmux-plugins/tmux-pain-control)

##### Navigation

`prefix + h` and `prefix + Ctrl-h (Control + h)` - select pane on the left

`prefix + j` and `prefix + Ctrl-j (Control + j)` - select pane below the current one

`prefix + k` and `prefix + Ctrl-k (Control + k)` - select pane above

`prefix + l` and `prefix + Ctrl-l (Control + l)` - select pane on the right

##### Resizing panes

`prefix + H (shift + h)` - resize current pane 5 cells to the left

`prefix + J (shift + j)` - resize 5 cells in the up direction

`prefix + K (shift + k)` - resize 5 cells in the down direction

`prefix + L (shift + l)` - resize 5 cells to the right

##### Splitting panes

`prefix + |` - split current pane horizontally

`prefix + -` - split current pane vertically

##### Swapping windows

`prefix + <` - moves current window one position to the left

`prefix + >` - moves current window one position to the right


## [Ressurect plugin](https://github.com/tmux-plugins/tmux-resurrect)

`prefix + Ctrl-s (Control + s)` - save session

`prefix + Ctrl-r (Control + r)` - restore session


## [Yank plugin](https://github.com/tmux-plugins/tmux-yank)

`prefix + y` - copies text from the command line to clipboard.

`y` - copy selection to system clipboard

`Y (Shift + y)` - copying a selection and pasting it to the command line


## [Copycat plugin](https://github.com/tmux-plugins/tmux-copycat)

##### Predefined searches

###### These start "copycat mode" and jump to first match.

`prefix + Ctrl-f (Control + f)` - simple file search

`prefix + Ctrl-g (Control + g)` - jumping over git status files

`prefix + Alt-h (Alt + h)` - jumping over SHA-1 hashes

`prefix + Ctrl-u (Control + u)` - url search (http, ftp and git urls)

`prefix + Ctrl-d (Control + d)` - number search (mnemonic d, as digit)

`prefix + Alt-i (Alt + i)` - ip address search

##### "Copycat mode" bindings

###### These are enabled when you search with copycat:

`n` - jumps to the next match

`N` - jumps to the previous match