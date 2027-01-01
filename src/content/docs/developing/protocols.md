---
title: Protocols & Technical References
description: GMCP, MSSP, MUD standards, and other protocol documentation for MUD developers, plus some useful development tools.
---

Information on protocols and standards used by developers, plus some useful tools.

## Protocol references

Documentation for MU* protocols like GMCP, MSSP, MCP, and others:

- [ANSI avatars over Intermud-2](https://midgardmud.de/intermud/ansi.html#en) - Midgard MUD's documentation of its ANSI avatar query extension for Intermud-2
- [Last Outpost protocol archive](https://www.last-outpost.com/LO/protocols/) - Resource for MUD devs implementing protocols
- [Mudlet supported protocols](https://wiki.mudlet.org/w/Manual:Supported_Protocols) - Mudlet's documentation for the protocols it implements
- [MUDhalla protocol documentation](https://tintin.mudhalla.net/protocols/gmcp/) - Info on GMCP, MSSP, and other protocols
- [MXP specification](https://www.zuggsoft.com/zmud/mxp.htm) - The original MUD eXtension Protocol (MXP) spec from Zugg Software; public domain
- [Mudstandards.org](https://mudstandards.org/) - Collection of MUD protocols and documentation for coders
- [So you want to write a mapper...](https://mudstandards.org/howto/mapping) - How clients build room graphs from MXP, MSDP, and GMCP data, plus tilemap and inline-graphics approaches

## Tools

Miscellaneous tools useful for MU* development:

- [codemirror-lambdamoo](https://github.com/kruton/codemirror-lambdamoo) - CodeMirror language support for LambdaMOO
- [Eclipse](https://github.com/LionOps/Eclipse) - Proxy Server SDK for MUD systems (Elixir)
- [evennia-ai-memory](https://github.com/FullCircleMUD/evennia-ai-memory) - Django app adding embedding-backed lore and per-NPC interaction memory for LLM-driven NPCs in Evennia (Python)
- [evennia-archive](https://github.com/FullCircleMUD/evennia-archive) - Archives player accounts and characters to a separate database so an Evennia world can be rebuilt from source without losing player data (Python)
- [evennia-calendar](https://github.com/FullCircleMUD/evennia-calendar) - Calendar library for Evennia that turns game seconds into year, month, week, day, season, watch, hour, and minute via signals (Python)
- [evennia-contribs-staging](https://github.com/an0n-b1nary/evennia-contribs-staging) - Staging repo for contributed extensions to Evennia, the open-source MU* framework (Python)
- [evennia-database-cascade](https://github.com/FullCircleMUD/evennia-database-cascade) - Evennia library that resolves each app's database via environment variables; unpublished, with no consumer game running it yet (Python)
- [evennia-effects-conditions](https://github.com/FullCircleMUD/evennia-effects-conditions) - Conditions and timed effects library for Evennia (Python)
- [evennia-equipment](https://github.com/FullCircleMUD/evennia-equipment) - Equipment slots and carrying weight library for Evennia; early stage (Python)
- [evennia-llm-service](https://github.com/FullCircleMUD/evennia-llm-service) - Library for calling LLM providers from Evennia games (Python)
- [evennia-mob-spawner](https://github.com/FullCircleMUD/evennia-mob-spawner) - Declarative YAML-driven mob spawn system for Evennia (Python)
- [evennia-scaling](https://github.com/FullCircleMUD/evennia-scaling) - Library to move a character between independent Evennia instances that share nothing, each with its own database; early stage (Python)
- [lambdamoo-code-mode](https://github.com/kruton/lambdamoo-code-mode) - Emacs major mode for editing LambdaMOO verb code
- [libmxp](https://github.com/taranion/libmxp) - Java library implementing the MUD eXtension Protocol (MXP) (Java)
- [lpcvm](https://github.com/taedlar/lpcvm) - Sandboxed virtual machine for an LPC-like language, built on LPMud's blueprints and clones model (C++)
- [MarkupString](https://github.com/SharpMUSH/MarkupString) - Library for immutable styled text that renders one value to ANSI, HTML, Pueblo, MXP, BBCode, or plain text (C#)
- [moo-lsp-rs](https://github.com/kruton/moo-lsp-rs) - Language server for LambdaMOO
- [mudauth](https://github.com/StickMUD/mudauth) - OAuth sign-in broker for MUDs that speak the GMCP Authentication standard, so players can log in with an existing account (Python)
- [MUDBOX](https://mudbox.frenzykitty.workers.dev/) - MUD mapping and dialog tool
- [mudclarity](https://github.com/rezalas/mudclarity) - Visualization tool for MUD area files (Odin)
- [mudclient-test-server](https://github.com/Cryosphere-MUD/mudclient-test-server) - Menu-based test server for exercising MUD client protocol corner cases (Python)
- [mudderd](https://github.com/vdhome-be/mudderd) - Model-agnostic command-line bridge that lets an LLM agent play a MUD while a human approves and monitors every action (Python)
- [MUDEventQueue](https://github.com/taranion/MUDEventQueue) - Java library that reads and writes Telnet and ANSI data as event streams
- [mudlet-map-editor](https://delwing.github.io/mudlet-map-editor/) - Browser-based visual editor for Mudlet `.dat` map files; load, edit, and export maps with no install
- [MudletMCVP](https://github.com/mpconley/MudletMCVP) - Mudlet package implementing the MUD Client Vocabulary Protocol (MCVP) over GMCP (Lua)
- [MudletSTT](https://github.com/mpconley/MudletSTT) - Speech-to-text plugin for Mudlet; corrects misheard words against the game's own vocabulary (Lua)
- [mudmux](https://github.com/taedlar/mudmux) - Transport-layer host/multiplexer that sits in front of a generic MUD server
- [mush-map-editor](https://github.com/StoiaCode/mush-map-editor) - Map editor for MUSH/MU*
- [mush_windows](https://github.com/skrambelled/mush_windows) - MUSHclient plugin library providing shared window chrome (drag, resize, minimize/maximize/close, edge snapping) for other plugins to build on (Lua)
- [mushy-peas](https://github.com/ctoth/mushy-peas) - Python toolkit for reading, writing, inspecting, and round-tripping PennMUSH database files
- [nelib](https://github.com/ayder/nelib) - Library and CLI for mapping non-Euclidean MUD rooms; tracks compass and vertical connections in both directions (Go)
- [nvim-lambdamoo](https://github.com/kruton/nvim-lambdamoo) - Neovim plugin for editing LambdaMOO verbs and objects through a virtual filesystem, works with any LambdaMOO instance over WebDAV
- [pachimudeditor](https://github.com/ellethee/pachimudeditor) - Web editor for pachimud worlds and, via adapters, other MUDs such as basedmud and dikumod; docs in Italian (Python)
- [tree-sitter-lambdamoo](https://github.com/kruton/tree-sitter-lambdamoo) - Tree-sitter grammar and parser for the LambdaMOO scripting language
- [ttyscan](https://github.com/jquast/ttyscan) - Queries a terminal emulator for its type, size, and capabilities via XTGETTCAP
- [vscode-lambdamoo](https://github.com/kruton/vscode-lambdamoo) - VS Code language support extension for LambdaMOO

## References

- [Awesome MUDs](https://github.com/maldorne/awesome-muds) - Curated list of MUD codebases, libraries, and other links
- [Improving Heuristics](https://www.redblobgames.com/pathfinding/heuristics/differential.html) - Amit Patel's interactive Red Blob Games tutorial on speeding up A* pathfinding with landmark-based differential heuristics; handy for speedwalking and NPC movement over room graphs
- [LambdaMOO Programmers' Manual source](https://github.com/wrog/lmoo_progman) - Source for the LambdaMOO Programmers' Manual, built with a Makefile; useful for anyone writing MOO code
- [The Skotos Proximity System](https://www.skotos.net/articles/proximitysystem.html) - Design spec for sub-room spatial positioning; potentially useful for other devs looking to do something similar
