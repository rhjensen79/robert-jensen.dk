---
title: "From DeskDive to MCPUI: Letting Claude Code Control My Mac, My Way"
serpTitle: "MCPUI: Let Claude Code Control Your Mac"
date: 2026-12-20T12:00:00+01:00
draft: true
description: "OpenAI launched computer control, DeskDive cloned it in Rust within hours, and I built MCPUI, a signed macOS menu-bar app, in about 20 minutes with Claude Code."
tags: ["ai", "claude", "rust", "macos", "mcp", "side-project"]
slug: "mcpui-claude-code-controls-my-mac"
toc: true
categories: ["Projects"]
---

## Intro

If you've been on LinkedIn (or any other social media) the last few days, you can't have missed it. OpenAI launched the ability to let your agent see your screen and control your computer, and my feed has been flooded with it ever since.

It looks great. It also requires a subscription.

What impressed me more, was what happened next. Just a few hours after the launch, a developer had built his own open source version of it, in Rust. That's [DeskDive](https://github.com/lymvista/DeskDive), and it's a pretty impressive piece of work. One small binary, works on Linux, Windows and macOS, works with any model, and it can be used from Claude Code, Codex, Cursor etc. over MCP.

So of course I had to try it.

## Trying DeskDive

DeskDive is installed with a `curl | sh` script or `cargo install`, and then you start it and connect it to your agent from the terminal.

And it works. But it just didn't feel right to me. Saying it's clunky is probably a bit too harsh, but that's more or less how it felt. I'm on a Mac, and on a Mac I expect an app. Something I drag into Applications, something that sits in the menu bar, and something I can turn on and off with a click. Especially when the thing we're talking about can move my mouse and type on my keyboard.

That's not a criticism of DeskDive. It's built to run everywhere, and it does a lot more than I need. It just wasn't built for me.

So I thought: okay, I think I can make this fit me better.

## Fork the idea, not the code

I started a new Claude Code session, pointed it at the DeskDive repo, and asked it to help me write an architecture that described everything I wanted to make better and more usable for me.

We went through it as an interview. Claude asked, I answered, and the decisions ended up in a `CLAUDE.md` in a new repo. The important ones were:

- **Built for Claude Code on the same Mac.** Nothing else. No remote agents, no other clients.
- **A menu-bar app with a Run and Stop switch.** It always starts in Stop. Stop closes the port completely, and a global hotkey (⌃⌥⌘S) stops it too.
- **Local only.** MCP over HTTP on `127.0.0.1`, protected with a token that lives in the macOS Keychain.
- **I stay in charge.** If I touch the mouse or keyboard, the agent is paused. If it hasn't done anything for 15 minutes, control turns itself off. Every action is logged, but never what it types.
- **A real Mac app.** Signed with my Developer ID, notarized, and shipped as a DMG.

That last one turned out to be more than a nice-to-have. macOS gives the Accessibility and Screen Recording permissions to the signed app that makes the calls. If Claude Code started a command line binary, macOS would give the permissions to the terminal instead. So doing it as a proper signed app isn't just about it looking nice, it's actually the right way to do it on macOS.

The result is also a lot smaller than DeskDive. No model router, no overlays, just a menu-bar switch in front of a small set of MCP tools: screenshot, mouse, keyboard, apps, windows, open and clipboard.

## 20 minutes later

Then I let it build. Still Rust, like DeskDive.

About 20 minutes later, I had something that was actually working. And because I have an Apple developer license, I could even sign and notarize it, so what came out was a DMG that installs just like any other native macOS app.

A bit more time went into the boring stuff afterwards, like a `make test` and a `make release` that bumps the version, builds, notarizes and publishes a GitHub release. But the app itself was working in about 20 minutes, from an empty repo.

I still find that a bit crazy.

## How it works

You install it like any other Mac app:

1. Open the DMG and drag MCPUI to Applications.
2. Start it, and allow **Accessibility** and **Screen Recording** when macOS asks.
3. Click **Copy Claude Code setup command** in the menu, and paste it in a terminal. You only do this once.
4. Press **Run**. The icon turns red while Claude is allowed to control the Mac.

When you're done, press **Stop**, use the hotkey, or just quit the app. That's it.

It's exactly how I wanted it to work. I decide when Claude can use my Mac, I can see when it's on, and I can stop it instantly.

## The end result

[MCPUI](https://github.com/12fdk/mcpui) is open source, and you can download the signed DMG from the [releases page](https://github.com/12fdk/mcpui/releases). It's macOS only and built for Claude Code, so if you need Linux, Windows or other agents, go and use [DeskDive](https://github.com/lymvista/DeskDive) instead. Credit where credit is due, it was the inspiration for all of this.

I'm honestly quite impressed with the result. Not because it's a big or complicated app, because it isn't. But because the whole loop, from "this doesn't feel right to me" to a signed, native app I actually want to use, took less time than my lunch break.

I've [written before](/posts/2025/vibe-coding-is-the-new-frontpage-and-thats-not-necessarily-bad/) about how AI tooling lowers the cost of building software. This is a good example of what that means in practice. A big company launches a feature behind a subscription. A few hours later someone has built an open source version. And a few hours after that, I have my own version, built exactly the way I like it.

That's a pretty amazing time to be building things.
