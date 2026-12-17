# Manulife GPT · What survives a follow-up question?

I explored a deceptively simple part of insurance conversations in this 2023 hackathon prototype. Can an assistant ask one question at a time and retain what the customer already said?

The [system prompt and submit handler](src/App.js#L70-L119) offer a concrete example of how a chat window can look coherent while the next request loses information.

## Trace two turns without a model

Suppose a fictional user says “I want to compare two examples” and the assistant replies “Which terms matter to you?”

| Point in `onSubmit` | Messages in order |
|---|---|
| First request | System, user goal |
| State saved after the response | System, assistant question |
| Next request with “The exclusions” | System, assistant question, user follow-up |

The response handler appends to the earlier `messageList`, dropping the first user message from the saved context. The visible transcript has separate state. This is a source-level trace with invented lines. A regression test should assert that both user turns reach the second request.

## What the prototype can establish

The prompt asks for identity and health details and instructs the model to introduce itself as licensed. That claim is unsupported. The [sample PDF](public/demo.pdf) has no demonstrated retrieval path into the exchange. This is an archived intake experiment, unsuitable for policy advice or personal information.

<details>
<summary>Inspect the client with fictional inputs</summary>

```sh
npm ci && npm start
```

Follow [the React entry point](src/index.js) to [App.js](src/App.js). Inspect the message arrays with synthetic text and a mocked completion. The historical browser client logs messages and calls a hosted model. Keep credentials and real policy data out of the client.

</details>
