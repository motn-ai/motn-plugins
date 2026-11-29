# Motn for Claude

AI motion designer. Make video ads in Claude: one prompt in, a canvas and a finished ad out. This plugin connects Claude to your [Motn](https://www.motn.ai) account and teaches it how to work there: Claude builds images, video clips and motion design on your canvas, looks at the frames before it says anything is done, fixes what is wrong, adapts the ad to other sizes and languages, and renders the MP4.

## Our secret sauce: Code Motion

Describe the motion and Motn writes it as code. Type stays sharp at every size, every number becomes a slider, and a new language or format is a re-render, not a redo. That is why "Adapt it to square and 16:9, add German, render them all" comes back as finished ads.

## What is in it

- **The Motn connector** (`https://www.motn.ai/api/mcp`): the tools Claude uses in your account. You sign in to Motn in your browser and choose what Claude may do: read, create, or also remove and share.
- **A skill**, `make-video-ads`: the working loop. Reuse what is in your Library first, start jobs together, look at every result, fix one thing at a time.

Where Claude can show a panel, your canvas opens beside the conversation and fills in as the work lands.

## Install

In Claude Code:

```
claude plugin marketplace add motn-ai/motn-plugins
claude plugin install motn@motn
```

Then run `/mcp`, choose `motn` and sign in.

In Claude on the web or desktop: Customize, Plugins, Add, Add marketplace, and enter `motn-ai/motn-plugins`.

## What you need

A Motn account. Reading your projects and Library works on any account. Generating images, video and motion spends credits from your Motn balance, as it does in the app; Claude tells you what a batch will cost before it starts, and you can cap what one connection may spend in Motn under Settings, Connections.

## Try

- "Make a 15-second 9:16 ad for my game from the gameplay clips in my Motn Library."
- "Take the final ad in my Spring sale project and make 1:1 and 16:9 versions, then German and Japanese."
- "Look at the ad in my latest project and tell me what you would fix."

## Privacy and support

Claude sees what you ask it to work on: your projects, your Library, the frames it looks at. You can remove the connection at any time in Motn under Settings, Connections. Privacy policy: https://www.motn.ai/privacy. Help: https://www.motn.ai/connect.
