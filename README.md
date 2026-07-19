# Code Compiler and Executor

A client and server tool written in C: clients send source code to a server that compiles and runs it, then returns the output or the errors as a log file.

## Features

- Remote compilation and execution over TCP, using a custom binary protocol.
- Multi-language support configured in `server.cfg` (18 languages, including C, C++, Python, Java, Go and Rust).
- Multithreaded server (a worker pool with per-worker libuv event loops).
- Per-request limits: time (SIGKILL on timeout) and memory (`ulimit -v`).
- User authentication and an ncurses admin client.
- Dockerfile included.

## Tech

C, POSIX sockets, pthreads, libuv, libconfig, ncurses, Docker.

## Run

```
sudo apt install build-essential libncurses-dev libconfig-dev libuv1-dev
make
bin/server server.cfg      # start the server
bin/client_inet            # or: python3 clients/client_inet.py
```
