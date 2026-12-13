---
title: "System Design-1"
date: 2026-12-13T00:00:00+13:00
categories:
  - blog
tags:
  - system-design
---

I failed a technical interview because of system design, so I've started studying it properly.

**Summary:** System design comes down to four steps: requirements, scale estimation, architecture design, and finding bottlenecks.
{: .notice--info}

## Background
I had an interview at Halter and failed at the technical stage. Because it was a junior role, I didn't think system design would come up, so I hadn't prepared for it. I felt ashamed, but it also showed me how important system design is.

## Main topic
First, I need to work out what the system has to do by asking questions. Then I estimate the scale of the system and design an architecture for it. Once the design is there, I can look for the bottlenecks.

### Point 1: Requirements
What am I building? What does the user flow look like? What does the system need to cover, and what is out of scope?

### Point 2: Scale
Once I know what I need to build, I can estimate how many users there are and how much each user uses the system per day. From the daily numbers I can work out requests per second (QPS). From the QPS, I can estimate how many database servers I need and whether I need a load balancer, and so on. Response latency matters a lot here too. This step tells me how big the project is and how much physical server capacity it needs.

### Point 3: Design Architecture
Based on the scale, I can choose between design options and weigh their pros and cons.

#### Trade-offs
A user wants to watch new reels from the people they follow. If the system builds the feed when the user opens it, it has to fetch posts from many shards every time, which is slow and expensive.

However, a feed only changes when someone the user follows posts something. So the system can build the feed at write time instead: when a user posts a reel, the system adds it to each follower's feed, which is stored in a cache. When followers open the app, the system reads their feed from the cache in a single lookup, without touching the shards.

The trade-off is that the cost moves from reads to writes. If a user has one billion followers, a single post means one billion feed updates.

So the system uses a hybrid approach based on follower count:
- Regular users: their posts are pushed to followers' feeds at write time.
- Influencers (e.g. more than 1 million followers): their posts are not pushed. Instead, when a user opens the feed, the system fetches recent posts from the influencers they follow and merges them with the precomputed feed.

### Point 4: Bottlenecks
A bottleneck is the part of the system that hits its limit first as traffic grows. To find one, I go back to the numbers from Point 2 and check each component in the design against them: can this part handle the expected QPS, data size, and latency?

In the reels feed example, these are the parts I would check:

- **Database:** Reads usually far outnumber writes. Read replicas spread the read load, and sharding spreads both data and writes across servers. Even with sharding, one very popular user can turn a single shard into a hot spot.
- **Cache:** The feed cache takes most of the reads, so it must hold every active user's feed in memory. If the cache goes down or many entries expire at once, all of those requests fall through to the database at the same moment.
- **Fan-out on write:** Pushing a post to millions of feeds can't finish inside the user's request. The post goes into a message queue and background workers update the feeds. If posting spikes, the queue backs up and followers see new reels late.
- **Single points of failure:** If there is only one load balancer, database primary, or cache node, losing it takes the whole feature down. Each critical part needs a replica or a failover plan.

**Tip:** In an interview, after drawing the design, walk through it and say where it breaks first as traffic grows ten times, and how you would fix that part.
{: .notice--warning}

## Wrap-up
System design is not about drawing the perfect diagram. 
It is more like a process: clarify the requirements, estimate the scale, design for that scale, and then find where the design breaks first. Failing the Halter interview showed me that even junior roles expect this way of thinking.

## References
https://www.youtube.com/watch?v=I_6GI4mAt5M&list=PLlX7ON8DklZ4sJQxMaBj9FFcyBZEpOyKr
