### Exercise 1: The "Never lose your work" scenario
**Goal:** Understand the primary benefit of tmux: detaching and reattaching to long-running tasks.

1. **Start a new named session:**
```bash
tmux new -s download_session
```

2. **Simulate a long task:** Start a simple continuous process
```bash
ping google.com
```

3. **Detach**: Press your `Prefix` + `d`
You are now back at your normal terminal prompt, but the ping command is still running inside the session.

4. **Verify its running:**
```bash
tmux ls
```
5. **Reattach**
```bash
tmux attach -t download_session
```

6. **End the session:** Stop the ping (`Ctrl+c`), then type `exit` to close the last window, which closes the session.

### Exercise 2: The "Multi-Tasking" window
**Goal:** Learn how to switch between different workspaces (windows/tabs) within one session.

1. **Start a session:** `tmux`
2. **Open two new windows:**
    * `Prefix` + `c`
    * `Prefix` + `c`
3. **Rename the windows:**
    * Go to window 1 (`Prefix` + `1`)
    * Prefix `Prefix` + `,` and name it `development`
    * Go to window 2 (`Prefix` + `2`)
    * Press `Prefix` + `,` and name it `logging`
4. **Switch between them:**
    * Jump to development: `Prefix` + `1`
    * Jump to `logging`: `Prefix` + `2`
    * Cycle to the next window: `Prefix` + `n`
5. **Close the logging window**: Go to that window and press `Prefix` + `&` (and confirm with `y`)

## Intermediate Exercises: Panes and Layouts
These exercises focus on spliting your screen (panes) for viewing multiple outputs simultaneously.

### Exercise 3: The "Split Screen Monitoring" Layout
**Goal**: Monitoring logs on one side while working on a file on the other.

1. **Start a session:** `tmux`
2. **Split the window vertically:** `Prefix` + `%` (You now have a left and right pane)
3. **Navigate to the right pane:** `Prefix` + `Right Arrow`
4. **Split the right pane horizontally:** `Prefix` + `"` (you now have top right and bottom right pane)
5. **Work in different panes:**
    1. Left pane: Run a process (eg. `htop` or `ls -R /`)
    2. Top Right Pane: Run `ping google.com`
    3. Bottom Right Pane: Remain available for typinng commands
6. **Resize the pane**: Hold the `Prefix` and drag the boundary line with your mouse (if enabled) or hold `Prefix` and press `Ctrl` + `Arrow key` to move the boundary
7. **Maximize a pane:** Go to one pane and press `Prefix` + `z` to zoom in. Press `Prefix` + `z` again to unzoom.

## Advanced Exercises: Customization and Copy Mode
These exercises require customization or advanced movement.

### Exercise 4: The "Configurator" challenge
**Goal**: Master customization of your `~/.tmux.conf` file and instantly apply changes.

1. **Open your config file:** `vim ~/.tmux.conf`
2. **Add a new keybinding:** Add a line to easily restart your config with one keypress (eg., `r`)
```bash
bind r source-file ~/.tmux.conf \; display-message "Config reloaded"
```
3. **Save and exit** the editor
4. **Apply the changes immediately (without restarting tmux):**
```bash
tmux source-file ~/.tmux.conf
```
5. **Test your new binding:** Press `Prefix` + `r`. You should see "Config reloaded" in the status bar at the bottom

### Exercise 5: "The Scrollback Clipboard"
**Goal:** Learn how to copy text from the buffer without using a mouse.

1. **Clear the screen** and run a command with lots of output: `ls -R /etc`
2. **Enter Copy Mode:** `Prefix` + `[`
3. **Scroll up:** Use arrow keys or `Page up`
4. **Start selection:** Move cursor to the starting point and press `Spacebar`
5. **Select text:** Move the cursor using the arrow keys until you highlight the desired text.
6. **Copy text:** Press `Enter`. This also exists copy mode.
7. **Paste text:** Move to a new command line and press `Prefix` + `]`