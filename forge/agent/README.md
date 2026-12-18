# Agent

The agent runs on the Claude Agent SDK in Python. Skills load from disk the same way they would for any team using Claude, and the pretend tools from the world plug in as MCP tools.

Two hooks sit around every tool call. One blocks any change to the data that wasn't part of a plan a person approved. The other writes every change to a log with the value before and after, which is what makes it possible to undo one bad merge later without losing the edits that came after it.
