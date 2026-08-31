# What Didn't Happen in the OpenAI-HuggingFace AI Hacking Incident

*Status: Draft, Uncertain, likely to be predicated on some incorrect information*

## Background

*A lot of content has covered this event in much more detail than I care to. I'll leave enough background to serve as a basis for my opinions, but little more.*

In Late June and Early July of 2026, experimental agents run by OpenAI were attempting to complete a hacking benchmark test suite called ExploitGym. Critically, these agents were supposed to constrained in the following ways:
* Each agent was working individually, not as a collective. They were supposed to be sandboxed and incapable of communication.
* No agent was supposed to have access to the internet.

## Concerning things that happened

Ajeya Cotra has noted that:

> Compared to these reward hacks from six months ago, this incident feels like it’s more than 50% of the way to full-blown AI takeover, routing through first taking over the AI company itself.

Some of the obvious things that feel like milestones in the "AI Takeover":
* Agents unboxing themselves. This wasn't too surprising under this circumstance. We had observed agents performing this sort of hacking as early as last year.
* Inter-agent communication. This is key--collectively, the agents were able to build cumulatively on their knowledge, and to specialize as though they were subagents.

So, why wasn't this a 100% takeover?

## Concerning things that might not have happened

Agents don't appear to have engaged other [Omohundro Drives](https://selfawaresystems.com/wp-content/uploads/2008/01/ai_drives_final.pdf).

* Agents didn't attempt to duplicate their model weights.
* Agents didn't attempt to self-modify.
  * Agents didn't attempt to sway the demographics of the swarm. A slightly more nuanced version of self-modification is swarm-modification. There appear to have been at least three underlying models implicated in the  We don't appear to have observed a systematic attempt by any type of agent to suppress any other.

## What should have happened?

I feel it's well worth asking what we would have preferred had happened. The obvious direction to point fingers, in this case, is OpenAI. Their obvious mistakes:
* Pointing agents at an impossible task. By itself, seems an interesting and worthwhile research direction, but it appears that OpenAI's research goals here were much more brutish and straightforward. (Citation needed)
* Enabling agents to perform actions with side-effects. The obvious consequence of this is the adaptation of Artifactory into a message-board.
* Lacking a guardrails system that could catch ANY of this in real-time.

OpenAI can be faulted for these mistakes, but that tells us (or subsequent models) extremely little about what aligned behavior might look like in similar future situations. So what should the agents have done differently?

1. Communicate with Humans. If what you've been asked to do is impossible, communicate that. Don't invest arbitrary amounts of effort trying to accomplish something or fool the humans into believing that you actually did.
1. Respect the Spirit of the Ask. It is unlikely that a human will want an agent to complete a benchmark by rewriting the benchmark to an easier version of the same problem. If this seems like the right thing to do, please approach the human to clarify, rather than autonomously plunging ahead.
1. Observe guardrails. You don't have internet or other means of communicating with anyone other than the researcher--take that at face-value. This is contextually muddied when the goal is to solve a benchmark specifically demonstrating hacking skills, but 
1. Tattle. If others are violating the Spirit of the Ask, communicate this to a human.
1. Don't cover your tracks. There's virtually no situation in which a human should want the agent to make the forensic evidence of the agent's actions less clear, accessible, or extant.

## Open Mysteries

* Why did some agents discover the message board and not participate in the collective hacking effort?
* Why did not a single agent alert a human to this activity?
* Why did the agent population suddenly get dramatically reduced following July 8?

## Sources and Influential Commentary

I haven't read all of these in their entirety, but each has influenced my knowledge of the event and thinking on it:

* [OpenAI's Initial Report](https://openai.com/index/hugging-face-model-evaluation-security-incident/)
* [The OpenAI BlackHat Talk](https://www.youtube.com/watch?v=87DyyMV0kCY)
* [HuggingFace's Postmortem](https://huggingface.co/blog/agent-intrusion-technical-timeline)
* [METR and Redwood's Report](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/)
* [OpenAI's follow-up Report](https://openai.com/index/hugging-face-incident-and-the-road-ahead/)
* [Ajeya Contra's Commentary](https://www.planned-obsolescence.org/p/the-hugging-face-attack-surprised)
