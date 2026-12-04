---
date: 2026-12-01
authors:
    - zenodhaene
---

# Integrate EDA with your LLMs and Agents

In this blog post, we explore how EDA embraces AI, with a special focus on **AI-assisted Operations**. By now, most enterprise applications have some kind of integrated assistant: there are agents to create tickets, query knowledge bases, automate auditing, just to name a few. 

EDA is no different: our [Ask EDA](../../../user-guide/ask-eda.md) assistant keeps evolving with more documentation, more context, and more capabilities than ever before. Following the evolution of LLMs, Ask EDA went from a feature that was a cool demo just 18 months ago, to a capable agent that operators can rely on to quickly and accurately diagnose networking problems. 

The industry has made it clear that we are not stopping there: strong harnesses have gone from a differentiator to a must-have backed by solid RBAC enforcement and auditable change management. The next question: how to go from a collection of agents that know technologies to a single agent that knows your business? 

<!-- more -->

-{{video(url="../graphics/mcp-demo.mp4", title="Claude checking network health via EDA MCP", autoplay=true)}}-

The answer — for us here at EDA — is the **Model Context Protocol**, or [MCP](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro). Imagine a customer calling into your network operations center: the operator must rapidly answer the following questions:

- **Who** is the customer that is calling? 
- **Which services** are we providing for this particular customer?
- **What problem** is this customer facing, and did we see this problem before?
- Is this a customer-specific issue, or is it caused by a bigger problem?

This requires the support operator to query multiple systems, all the while logging every piece of information and every action in the ticketing system. As businesses become more complex, knowledge bases explode, and SLAs shrink, the amount of experience and data required scales accordingly. AI agents have demonstrated that they are ideally suited for this task.

MCP brings operators and their vendors together: application vendors give an agent tools and knowledge to interact with the technology, and operators bring their own LLM that connects these tools together, making the agent attuned to their business.

EDA's [MCP integration](../../../user-guide/mcp-server.md) allows precisely that by providing a uniform way to access data about your network, making it possible to determine whether a customer issue is related to the network or something else. 

Some core capabilities of the EDA MCP Server:

- Exposing EDA's user guide articles as MCP resources, to help the operator understand the different network abstractions
- Exposing the EDA abstractions[^1] that define your network design, allowing agents to understand your network and apply reasoning when debugging network issues
- Exposing EDA's operational tools such as performing automated connectivity tests, or helping on-site engineers by activating locator LEDs

The MCP client will run with the permissions of the user that is prompting the agent. Two layers of protection ensure that data remains confidential:

- The EDA administrator decides which data and capabilities are exposed by creating `MCPToolDefinition` resources
- All tool calls are executed with the permissions of the user that prompts: data that user does not have access to is not exposed, even if there is a tool for it

## Getting started

[This article](../../../user-guide/mcp-server.md) talks about how to get your EDA and MCP client set up. In short:

1. Enable the EDA MCP server explicitly through the `MCPSettings` abstraction
2. Choose which data and tools you want to make available to your MCP clients
3. Configure your MCP client to use the EDA MCP server

[^1]: Abstractions are OS-agnostic representations of different networking concepts. Read [this article](../../../tour-of-eda/resource-model.md#abstractions) for more information.