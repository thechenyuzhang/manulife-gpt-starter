# Manulife GPT • Guided conversation prototype

This hackathon starter explores a chat interface that asks follow-up questions about insurance product needs. Its main design decision is which information the assistant should gather before responding.

## How it works

Open [App.js](src/App.js) to inspect the system message, the conversation state and `onSubmit`. [The entry point](src/index.js) mounts the client. A [sample PDF](public/demo.pdf) is also included.

Inspect the form with synthetic details. Keep real policy data and model credentials out of browser builds. The historical client calls a hosted model and requires a protected backend before real-world use.

## Local setup

```sh
npm ci && npm start
```

## What you can inspect

The available implementation demonstrates a prompt-driven exchange. The PDF alone does not establish document retrieval or a verified answer against policy language.

Local verification covered syntax in 4 JavaScript or TypeScript files. The command above is a setup path. A complete application build remains unverified.
