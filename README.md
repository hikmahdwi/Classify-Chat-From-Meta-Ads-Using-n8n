# Classify WhatsApp Chats from Meta Ads using n8n + Anthropic

An n8n workflow that identifies WhatsApp conversations coming from Meta ads (Click-to-WhatsApp Ads), uses AI (Anthropic Claude) to work out which funnel stage each user is in, and sends that stage as an event to the **Meta Conversions API (CAPI)**.

## Background

When a Meta ad sends users to WhatsApp, the actual conversion happens inside the chat: showing interest, asking about price, making a purchase. Meta can't see any of it, so the ad algorithm optimizes for "conversations started" instead of the users who actually buy.

This project closes that gap. Each conversation is analyzed automatically, the user's stage is identified, and a matching conversion event is sent back to Meta. That makes ad optimization and reporting more accurate.

## How It Works

1. **Receive WhatsApp messages**: n8n receives incoming messages via a webhook from [WhatsApp Business API / provider].
2. **Identify the ad source**: the workflow checks the message's *referral* data (e.g. `ctwa_clid`, `source_id`) to confirm the user came from a Meta ad.
3. **Classify the stage with AI**: the conversation is sent to Anthropic Claude to determine the user's funnel stage.
4. **Send the event to the Conversions API**: the detected stage is mapped to a Meta standard event and sent to CAPI.

## Stage & Event Mapping

| User Stage | Example Message | Meta CAPI Event |
| --- | --- | --- |
| Interested (Lead) | "Hi, is this product still available?" | `Lead` |
| Consideration | "How much is it? What's the shipping cost?" | `[InitiateCheckout / custom]` |
| Purchase | "I've already made the transfer" | `Purchase` |
| Irrelevant | Spam / wrong number | *(not sent)* |

> Adjust the stages and event mapping to fit your business funnel.

## Tech Stack

- **n8n**: workflow orchestration
- **WhatsApp Business API**: conversation source
- **Anthropic Claude**: conversation stage classification
- **Meta Conversions API**: receives the conversion events

## Prerequisites

- An n8n instance (self-hosted or cloud)
- A WhatsApp Business API account connected to Click-to-WhatsApp ads
- An Anthropic API key
- A Meta Pixel / Dataset ID and an Access Token for the Conversions API

## Installation

1. Clone this repository.
2. Import the workflow file `Chat-labelling.json` into n8n.
3. Add your credentials for WhatsApp, Anthropic, and Meta CAPI.
4. Point the WhatsApp webhook to your n8n webhook URL.
5. Activate the workflow.
