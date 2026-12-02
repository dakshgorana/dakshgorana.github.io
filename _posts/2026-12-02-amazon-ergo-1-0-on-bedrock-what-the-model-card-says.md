---
layout: post
title: "Amazon Ergo-1.0 on Bedrock: What the Model Card Says"
date: 2026-12-02 07:57:26 +0000
description: "A plain reading of the Ergo-1.0 model card: price, limits, routing and the trade-offs for engineers running coding agents."
excerpt: "A plain reading of the Ergo-1.0 model card: price, limits, routing and the trade-offs for engineers running coding agents."
draft: "ergo"
read_minutes: 7
linkedin_url: "https://www.linkedin.com/feed/update/urn:li:ugcPost:7533762021838905345/"
tags: ["amazon-bedrock", "ergo", "open-weights", "coding-agents", "llm-inference"]
tldr:
  - "Ergo-1.0 is an open-weight mixture-of-experts model: 1.1 trillion total parameters, 55 billion active per token."
  - "On Bedrock Global inference it costs $1.00 per million input and $3.00 per million output tokens."
  - "Context window is 1M tokens, max output is 128K tokens, and the weights are listed on Hugging Face."
  - "Only US Geo and Global cross-Region inference are supported; In-Region is not."
key_takeaway: "Ergo-1.0 gives you a priced, managed endpoint and downloadable weights, so the hosting decision becomes yours to make."
sources:
  - title: "Amazon Ergo-1.0 model card (Amazon Bedrock User Guide)"
    url: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html"
  - title: "Amazon Ergo open weight foundation model now on Amazon Bedrock (What's New)"
    url: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/"
---
{% raw %}
## What it is

**Amazon Ergo-1.0** is an open-weight model built for agentic coding and professional work. The model card says it is designed for complex, long-running tasks. AWS launched it on Amazon Bedrock on December 1, 2026, and the What's New post describes it as aimed at software engineering and agentic AI tasks.

The card describes a mixture-of-experts transformer with 1.1 trillion total parameters and 55 billion active for each token. The context window is 1M tokens. Max output is 128K tokens (131,072). The knowledge cutoff is May 2026. Input and output are both text.

The card says the weights are available on Hugging Face for self-hosting, under the Amazon Ergo Open-Weights License. It also says you can customize the model with your own data. The What's New post adds that you can fine-tune it on SageMaker AI with ready-made recipes or your own.

## How it works

On Bedrock you reach the model through the `bedrock-runtime` endpoint. The card lists four supported APIs: Responses, Chat Completions, Converse and InvokeModel. The model ID is `amazon.ergo-1.0`, with `us.amazon.ergo-1.0` for US Geo inference and `global.amazon.ergo-1.0` for Global inference.

In-Region inference is not supported. You use US Geo or Global cross-Region inference only. According to the What's New post, US routing stays among US East (N. Virginia), US West (Oregon), US West (N. California) and US East (Ohio). Global routing can go to any Region where the model is enabled, including EU and Asia Pacific Regions. The post also says Ergo is not available in China.

The card says the primary use cases are software engineering and agentic workflows, where an agent reasons through a problem, plans its actions, calls tools and checks its own results. It lists compatibility with Claude Code (which requires a LiteLLM proxy), Codex, Kiro and OpenCode.

Supported Bedrock features include response streaming, implicit and explicit prompt caching, client-side tool use, server-side web search, structured outputs, system prompts, invocation logs, Guardrails, summarized reasoning, batch inference and application inference profiles. Knowledge Bases, intelligent prompt routing, count tokens and watermarking are not supported.

The card also says that on Bedrock the model runs with zero data retention and zero operator access.


<figure class="diagram"><span class="fig-label">Calling Ergo-1.0 on Bedrock</span>
<ol class="flow">
  <li><strong>Pick an API</strong><span>Responses, Chat Completions, Converse or InvokeModel</span></li>
  <li><strong>Pick a profile</strong><span>us.amazon.ergo-1.0 or global.amazon.ergo-1.0</span></li>
  <li><strong>Send to bedrock-runtime</strong><span>In-Region inference is not supported</span></li>
  <li><strong>Routed cross-Region</strong><span>US Geo stays in US Regions; Global can route widely</span></li>
  <li><strong>Billed per token</strong><span>Input, output and cache reads priced separately</span></li>
</ol></figure>





The on-demand prices per 1 million tokens, from the card, are below. Global is $1.00 input, $3.00 output, $0.03 cache read and $1.25 cache write (30 minute TTL). US is $1.10, $3.30, $0.033 and $1.375. The card says the Standard, Flex and Batch tiers are available at the same rate.

The snippet below turns that table into a quick estimate for one agent task.



```python
# $ per 1M tokens: input, output, cache read (model card)
P = {"global": (1.00, 3.00, 0.03), "us": (1.10, 3.30, 0.033)}

def cost(route, inp, out, cached=0):
    i, o, c = P[route]
    fresh = inp - cached
    return (fresh * i + out * o + cached * c) / 1e6

for r in P:
    a = cost(r, 200_000, 10_000)
    b = cost(r, 200_000, 10_000, cached=150_000)
    print(f"{r}: no cache ${a:.4f}, cached ${b:.4f}")
```

<p class="output-label">Output</p>

```text
global: no cache $0.2300, cached $0.0845
us: no cache $0.2530, cached $0.0930
```


## How I tested it

I read the model card and the What's New announcement. I checked the arithmetic in the snippet above by hand against the price table; I did not run it against Bedrock. I did not call the model, I did not benchmark it, and I did not download the Hugging Face weights. Everything below about the model comes from the two AWS pages, not from my own measurements.

## What works and what to watch

### What works

- A listed price for input, output, cache reads and cache writes, so you can estimate a task before you build.
- A 1M token context window and 128K max output, per the card.
- Four API shapes, including Chat Completions and Responses through an OpenAI-compatible base URL, as the card's sample code shows.
- Documented compatibility with Claude Code (through a LiteLLM proxy), Codex, Kiro and OpenCode.
- Prompt caching, Guardrails, structured outputs and batch inference are supported.
- The card states zero data retention and zero operator access on Bedrock.

### What to watch

- In-Region inference is not supported, so strict single-Region requirements are a blocker.
- Global routing can send requests to Regions in the EU and Asia Pacific. If you have residency rules, use the US Geo profile.
- Count tokens and Knowledge Bases are not supported.
- The card's sample code for Chat Completions notes that reasoning effort "none" returns a 400 and that reasoning uses part of the output budget, so it suggests keeping max_completion_tokens at 8192 or more.
- The card says Bedrock output runs at over 400 tokens per second. That is a vendor figure and I did not measure it.
- The self-hosting path is governed by the Amazon Ergo Open-Weights License. Read it before you plan around the weights.

> **Heads up:** The card does not say whether the model served on Bedrock is identical to the release on Hugging Face. Do not assume the two behave the same until you have tested both.

## Where it fits in production

| Option | What the sources say | Good to know |
| --- | --- | --- |
| Bedrock Global CRIS | $1.00 input, $3.00 output per 1M tokens | Routes to any enabled Region |
| Bedrock US CRIS | $1.10 input, $3.30 output per 1M tokens | Routes within US Regions |
| Self-host from Hugging Face | Weights listed for self-hosting | Governed by the Open-Weights License |
| Fine-tune on SageMaker AI | Recipes or your own | Per the What's New post |

If you already run agents on Bedrock, the practical question is routing. Global is cheaper per token on the card, and US Geo costs 10 percent more at the listed rates. That is the price of keeping requests in US Regions. Since In-Region is not offered, teams with single-Region rules cannot use the managed endpoint at all.

The weights change the other side of the decision. A model you can host yourself means you can choose where the data lives, at the cost of running a 1.1 trillion parameter model. The card does not give hardware requirements, so I cannot say what that costs. Estimate one real task with the managed price first, then decide whether self-hosting is worth exploring.

## Takeaways

- Ergo-1.0 is a 1.1 trillion parameter mixture-of-experts model with 55 billion active parameters per token.
- Bedrock pricing is $1.00 input and $3.00 output per million tokens on Global, with cache reads at $0.03.
- Context is 1M tokens and max output is 128K tokens.
- Only US Geo and Global cross-Region inference are supported, and it is not available in China.
- Weights are listed on Hugging Face, but the card does not say the Bedrock model matches them. Test both before relying on either.
- Estimate one real agent task from the price table before committing.

{% endraw %}
