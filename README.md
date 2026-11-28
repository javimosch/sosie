# sosie

<p align="center"><img src="docs/icon.svg" width="112" alt="sosie icon: a chip with a shell prompt and its lookalike"></p>

An rv64ima emulator written in [machin](https://github.com/javimosch/machin) that boots Linux,
natively, under Node and in a browser. All of `/` can be saved in the browser, and machines in
two tabs of one browser can SSH into each other.

**Experimental.** Tested only in headless Chrome and Node on Linux x86-64. The guest has no
internet access. The browser's saved disk is not a backup.

**Try it: https://sosie.intrane.fr/**

![The fx agent running inside the machine, recorded on a local build](docs/demo-agent.gif)

*A preview, not yet in the public demo: the fx agent in the machine on a local build, with the
model at OpenRouter reached through the page. Recording sped up 3×.*

**This repository holds the documentation only: the source code is not public yet.** The demo
offers the source of the Linux kernel and BusyBox it ships.

Read it at **https://javimosch.github.io/sosie/** ([for agents](https://javimosch.github.io/sosie/llms.txt)).

The documentation here is MIT licensed.
