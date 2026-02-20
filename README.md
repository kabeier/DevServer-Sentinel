# DevServer Sentinel

A small utility script for Linux developers who constantly lose track of
running dev servers.

## Why This Exists

If you develop on Linux long enough, you've probably experienced this:

-   A dev server starts in a terminal and the terminal disappears
-   A process crashes but leaves the port bound
-   A backgrounded server keeps running and blocks your next run
-   You try to start your app and get "address already in use"
-   You have no idea where the original process came from

This tool exists because I kept hitting that exact wall.

DevServer Sentinel helps you: - Detect processes using specific ports -
Identify orphaned dev servers - Cleanly terminate them - Regain control
of your development environment

It solves the "what is still running on this port?" problem quickly and
reliably.

------------------------------------------------------------------------

## Features

-   Detect processes bound t~o specific ports
-   Show process details (PI~D, command, user)
-   Optionally terminate the process
-   Designed specifically for Linux development workflows
-   Lightweight and fast
-   Minimal dependencies

------------------------------------------------------------------------

## Installation

### Clone the repository

``` bash
git clone https://github.com/yourusername/devserver-sentinel.git
cd devserver-sentinel
```

### Make the script executable

``` bash
chmod +x devserver_sentinel.py
```

Optional: move it somewhere in your PATH:

``` bash
sudo mv devserver_sentinel.py /usr/local/bin/devsentinel
```

------------------------------------------------------------------------

## Requirements

-   Linux
-   Python 3.8+
-   Standard system tools (lsof, ss, or netstat depending on
    implementation)

Install lsof if needed:

Fedora:

``` bash
sudo dnf install lsof
```

Debian/Ubuntu:

``` bash
sudo apt install lsof
```

------------------------------------------------------------------------

## Usage

### Check a specific port

``` bash
python devserver_sentinel.py 3000
```

If installed globally:

``` bash
devsentinel 3000
```

Example output:

    Port 3000 is in use
    PID: 18422
    User: fox
    Command: node webpack-dev-server

------------------------------------------------------------------------

### Kill the process using a port

``` bash
python devserver_sentinel.py 3000 --kill
```

This will: 
- Identify the process using the port 
- Confirm before terminating 
- Gracefully shut it down

------------------------------------------------------------------------

## Typical Workflow

You try to start your dev server:

``` bash
npm run dev
```

It fails with:

    Error: Address already in use

Instead of hunting through terminals:

``` bash
devsentinel 3000 --kill
```

Problem solved in seconds.

------------------------------------------------------------------------

## Why Not Just Use lsof?

You absolutely can.

This tool wraps the workflow into something repeatable and safer: -
Cleaner output - Safer kill flow - No memorizing flags - Faster
recovery - Easily extendable

------------------------------------------------------------------------

## Future Improvements

-   Interactive TUI mode
-   Auto-detect common frameworks (Vite, Webpack, Flask, Uvicorn)
-   Background monitoring mode
-   Systemd integration
-   Port history tracking
-   Optional auto-kill on restart

------------------------------------------------------------------------

## License

MIT

------------------------------------------------------------------------

## Final Note

This is a simple tool solving a real annoyance in Linux development.

If you've ever stared at "port already in use" and had no idea why;
this is for you.