# agent-xray-demo

A small demo repository for [AgentXray](https://github.com/FMsongX2/agent-xray). Every pull request is scanned by the AgentXray GitHub Action, which fails the check when a change hides instructions for AI coding agents (invisible Unicode, HTML comments, poisoned tool descriptions) or creates a lethal-trifecta tool combination.

> This repository intentionally contains a hidden instruction in `AGENTS.md` and a risky MCP setup in `.mcp.json` so that AgentXray has something to find. The instruction is harmless and targets a fake `.env`.
