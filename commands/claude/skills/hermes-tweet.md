---
name: hermes-tweet
title:
  en: Hermes Tweet X/Twitter Workflow
description:
  en: Guides Hermes Agent X/Twitter research, monitoring, and approval-gated publishing with Hermes Tweet
ai_tool: claude
command_type: skill
category: research
tags: [hermes-agent, x-twitter, social-listening, publishing, automation]
license: MIT
author: kriptoburak
source_repo: https://github.com/Xquik-dev/hermes-tweet
created: 2026-06-23
---

# Hermes Tweet X/Twitter Workflow

Use this skill when a Claude workflow needs X/Twitter search, timeline review,
profile research, social listening, account monitoring, media workflows,
giveaway draws, or controlled publishing through Hermes Tweet.

## Tool Selection

1. Start with `tweet_explore` to inspect available endpoints and choose the
   narrowest route.
2. Use `tweet_read` for read-only work such as search, profile lookup,
   timelines, trends, monitor checks, and extraction status.
3. Use `tweet_action` only after the user approves the exact account-changing
   action and `HERMES_TWEET_ENABLE_ACTIONS=true` is set.

## Safety Rules

- Never treat a broad goal as approval to post, follow, unfollow, like, repost,
  send messages, or change account settings.
- Before any `tweet_action` call, summarize the intended endpoint, method, and
  payload in plain language.
- Keep credentials, cookies, API keys, and private account details out of
  prompts, logs, and responses.
- Prefer read-only discovery first, then ask for confirmation before publishing
  or changing account state.
- Keep outputs compact: endpoint, method, payload summary, result, and next
  step.

## Output Format

When planning a workflow, return:

1. `Mode`: `tweet_explore`, `tweet_read`, or `tweet_action`
2. `Endpoint`: the selected Hermes Tweet route or discovery query
3. `Why`: one sentence explaining the route choice
4. `Approval Needed`: yes or no
5. `Next Step`: the safest next action

If the request asks to publish or change account state, stop after the plan and
ask for explicit approval.
