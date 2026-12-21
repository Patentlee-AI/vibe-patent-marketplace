# Vibe Patent

Turn your code into a U.S. provisional patent application, and request review and filing by a registered patent attorney.

[Vibe Patent](https://vibepatent.ai) turns a conversation, technical document, or code repository into a U.S. provisional patent application. It works in the web app, as a connector in Claude, in Grok Build (formerly Cursor), Google Antigravity and other MCP clients, and through a developer API, all on one account.

This repository holds the Vibe Patent plugins for Grok Build (formerly Cursor), the Grok Build CLI and Google Antigravity.

## Connect

All clients connect to the same MCP server and sign in with a free Vibe Patent account:

```
https://api.vibepatent.ai/functions/v1/api-v1-mcp-server
```

Setup guides for Claude, Grok Build, Antigravity and other MCP clients: https://vibepatent.ai/docs

## Plugins

Each plugin connects the client to Vibe Patent and adds a `code-to-patent` skill. Your coding agent prepares a software specification from your repository and adds it to your Vibe Patent disclosure.

| Plugin | Client |
| --- | --- |
| [`plugins/vibe-patent-cursor`](plugins/vibe-patent-cursor) | Grok Build (formerly Cursor) and Grok Bot |
| [`plugins/vibe-patent-grok-build`](plugins/vibe-patent-grok-build) | Grok Build CLI |
| [`plugins/vibe-patent-antigravity`](plugins/vibe-patent-antigravity) | Google Antigravity |

After installing, open your project and ask the agent:

> Prepare a patent disclosure from this repo with Vibe Patent.

## Pricing

AI analysis and drafting are free during the pilot program, subject to daily usage limits. Attorney review, patent application filing, and government fees are separate and are shown at checkout on vibepatent.ai.

AI outputs are preliminary drafts for information only and for the purpose of seeking further legal advice from a registered patent practitioner. Use of Vibe Patent does not create an attorney-client relationship.

## About

Vibe Patent is a service of Patrick IP Law, 134 N 4th St, Brooklyn, NY 11249. Responsible attorney: Christopher R. Patrick, Esq.

Support: support@vibepatent.ai

## License

The plugin configuration and skill files in this repository are licensed under the [Apache License 2.0](LICENSE). The license covers only these files. It does not cover the Vibe Patent service, its server software, or its content, and it grants no rights in the Vibe Patent name, logo or other trademarks, which remain the property of Patentlee AI Technologies Corp. (see [NOTICE](NOTICE)). Use of the Vibe Patent service is governed by the [Terms of Service](https://vibepatent.ai/terms) and [Privacy Policy](https://vibepatent.ai/privacy).
