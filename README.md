# MCP PowerShell Presentation

Beyond the Prompt: Leveraging MCP and PowerShell for Custom LLM Actions Presentation Materials

Monday April 13, 2026 3:00pm - 4:30pm PDT
Meydenbauer Center - B - Room 404

Large Language Models (LLMs) offer unprecedented power, but their integration into critical IT operations often requires precise, controlled execution of commands. This session addresses that challenge by demonstrating how to use MCP (Model Context Protocol) to run PowerShell, transforming LLM outputs into reliable, actionable commands. We'll move beyond simple scripting to build a robust framework together that empowers LLMs to execute specific PowerShell commands.Attendees will embark on an interactive journey to create an MCP service from scratch using PowerShell, seeing first hand how MCP works under the hood. We will explore the protocol and how it links LLM decisions to PowerShell's capabilities, enabling dynamic, AI-driven automation without allowing arbitrary PowerShell execution. We will build a real world solution together that you can use in your environments.

## Simple MCP Server Example

The SimpleMCPServer folder is a minimal implementation of a working MCP server (all in one). You can configure it in most clients like this (Might need full path to the script.)

``` json
    "weather": {
      "disabled": false,
      "timeout": 60,
      "type": "stdio",
      "command": "pwsh",
      "args": [
        "-Command",
        "SimpleMCPServer\\MCPServer.ps1",
        "-Start"
      ]
    }
```
