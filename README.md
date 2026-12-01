# Hubble

WLTH's one application for growth and content.

The source is private. This repo is the public description. Sign-in is restricted to the team.

## What it is

Hubble puts a growth engine and a content engine on one shared core, as a single Next.js App Router application on Cloudflare Workers. Heavy rendering runs in Cloudflare Containers, not inside a web request.

What is in the app today: Home (the Growth Agent), Create tools (news, writing, carousels, video and more), Review, a calendar with publishing, Measure (search and AI visibility, social, sales), Notes, the Design and Brand Guide, Build, and MCP for outside agents.

Not built yet: the campaign engine, some tools still listed as later work, and the cutover from the earlier separate systems.

## Problem it solves

Growth measurement and content production used to live in two applications. People switched tools to get from a number to a post, and the two sides did not share one identity, one review path, or one data model.

Hubble rebuilds both on one core: one address, one sign-in, one sidebar named after the job being done, and one approval path. Agents can draft and propose. They cannot approve, schedule, publish or delete.

## How it works

```mermaid
flowchart TD
  Person[Signed-in teammate] --> App[Next.js app on a Cloudflare Worker]
  Outside[Outside agents over MCP] --> App
  App --> Core[Shared core: identity, data, review, design]
  App --> Growth[Growth engine]
  App --> Content[Content engine]
  Core --> Data[D1, R2 and KV]
  Content --> Job[Render workflow]
  Job --> Box[Container: Remotion and ffmpeg]
  Box --> Media[R2 media]
  Cron[Scheduled jobs] --> Growth
```

A person signs in, then works in groups named after the job: Create, Review, Calendar, Measure, Notes and Settings. Home is the Growth Agent.

Create tools save drafts and can park work on the calendar. Scheduling and publishing are a person-only path. Measurement reads search, AI visibility, social and sales into one place. Review is a single inbox over the gates in the app.

Video and other heavy media are queued. A workflow starts a container, the container writes the file to R2, and the app records progress in D1.

## Stack

| Layer | What is in use |
| --- | --- |
| App | TypeScript, Next.js App Router |
| Platform | Cloudflare Workers, D1, R2, KV, Workflows, Queues, cron |
| Rendering | Cloudflare Containers, Remotion, ffmpeg |
| Checks | Vitest, a production build check, and phone-width walks of the navigation |

## Status

Private repository `Fyuturevizion/hubble`. In progress, at the "next slices" stage of its build order. Last push observed 30 Nov 2026.

It is a team application, not an open sign-up product.
