# Swarm Test — TODO App

A minimal TODO application used to test the [dev-team](https://github.com/ccmcomputing/dev-team) AI swarm orchestrator.

## Purpose

This repo exists as a **test target** for the AI Dev Swarm. Issues placed in `.issues/` are picked up by the orchestrator, dispatched to dev agents, and implemented automatically.

## Tech Stack

- HTML / CSS / JavaScript (vanilla — no frameworks)
- Single `index.html` file

## How It Works

The swarm's PM agent scans `.issues/` for open issue files and spawns dev agents to implement them.
