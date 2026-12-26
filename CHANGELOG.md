# Changelog

## 2.1.0

- changed package `Anthropic.v2`
- personal data sent by operation `messages.create`: MessageParam.content to the address its connection gives
- personal data sent by operation `messages.create`: MessageRequest.system to the address its connection gives
- personal data sent by operation `messages.stream`: StreamedMessageRequest.system to the address its connection gives

Jadpo 0.7 asks a provider package to say, for every field it sends, whether
the field can hold personal data. Message content and the system prompt are
now labelled as personal data, since a prompt holds whatever an app puts in
it, so an app's personal-data report lists them as sent to Anthropic. The
other fields sent are labelled as never holding any. What is sent hasn't
changed. The labels need Jadpo 0.7.

## 2.0.0

- first release

Each public type checked against Anthropic's API reference for the
Messages API and its streamed events: every field's name, whether it is
optional, and its type match what Anthropic sends and accepts. A stream's
`error` event is now named among its event types. Message content and the
system prompt are marked as deliberately not counted as personal data
here, because Jadpo checks what an app sends a model where the app writes
it.

A request, streamed or not, now takes at most 100,000 messages, the limit
Anthropic's API reference gives for one request, so one Anthropic would
refuse is refused before it is sent. Narrowing what a request takes is a
breaking change, so the package is `Anthropic.v2`: an app moves to it by
changing its package.

## 1.0.0

- first release

Fills the `ai` capability through Anthropic's Messages API: `ai.generate`
with its structured outputs (`output_config.format`), and `ai.stream` as
its streamed events. Anthropic has no embeddings endpoint, so `ai.embed`
isn't mapped. Each model's context window and price are as Anthropic's
pages gave them on 2026-10-20.
