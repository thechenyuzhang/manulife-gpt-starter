# Manulife GPT · Guided conversation prototype

This hackathon starter explores a chat interface that asks follow-up questions about insurance product needs. Its main design decision is which information the assistant should gather before responding.

## A conversation with a missing detail

Imagine a fictional customer opening with “I want to understand the available options.” The useful first response is a question that narrows the request. A possible exchange for reviewing the interface is shown below.

> **Customer** · I want to compare options for my household.
>
> **Assistant** · Which part of the comparison would you like to understand first?
>
> **Customer** · I am trying to understand which terms differ between the two examples.

Now inspect the conversation state. The next request should carry forward the customer's stated goal without inventing details about their household. These lines are an illustrative script, with no policy recommendation or recorded model output.

## Implementation

Open [App.js](src/App.js) to inspect the system message, the conversation state and `onSubmit`. [The entry point](src/index.js) mounts the client. A [sample PDF](public/demo.pdf) is also included.

Inspect the form with synthetic details. Keep real policy data and model credentials out of browser builds. The historical client calls a hosted model and requires a protected backend before real-world use.

## Run locally

```sh
npm ci && npm start
```

## Prototype scope

The available implementation demonstrates a prompt-driven exchange. The PDF alone does not establish document retrieval or a verified answer against policy language.

## Review criteria

Look for unnecessary requests for personal information, repeated questions and specific claims without a source. A future document-grounded version would need to point to the exact passage behind each answer and make missing coverage explicit. For a hackathon walkthrough, the most informative evidence is the sequence of questions the interface preserves.
