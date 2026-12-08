---
layout: post
title: "An AI leaderboard gives you a shortlist, not a winner"
date: 2026-12-08
---

> **Disclaimer.** AI models did the research for this post, and Claude models wrote it. Claude is one of the models ranked here, so that is a bias risk.
>
> Every score, price and rank here comes from 7 December 2026, unless I give another date. Arena's text ranks come from a snapshot of 22 November, and its WebDev and Agent ranks from 4 December.

On [Artificial Analysis](https://artificialanalysis.ai/leaderboards/models), a website that ranks AI models by test scores, GPT-6.2 Astra is the second-best model. On [Arena](https://arena.ai/leaderboard/chat/text), a website that ranks models by people's votes, it is 57th of 427.

Both ranks are real. The two websites measure different things, and many top scores are too close to separate. So a leaderboard can give you a shortlist of models to try. To find a winner, you need a small test on your own tasks.

## The basics

An AI model is the program that writes the answers in a chatbot. A lab is a company that builds models: Anthropic builds Claude, OpenAI builds GPT and Google builds Gemini. An open-weight model is one that anyone can download and run, such as Kimi K3.1 Pro from the Chinese lab Moonshot.

A benchmark is a fixed set of questions or tasks that every model attempts. [SimpleQA Verified](https://arxiv.org/abs/2509.07968), for example, asks fact questions that models answer without searching the web. Claude Fable 5.2 answers 94.0% of them correctly, and GPT-6.2 Astra 78.5%.

A leaderboard, or board for short, ranks models by their scores. A site publishes leaderboards. Artificial Analysis, Arena and [Epoch AI](https://epoch.ai/benchmarks?view=table) are sites. Artificial Analysis and Epoch also combine many benchmarks into one number, called an index.

A score depends on more than the model. The effort setting tells a model how much to think before it answers. Claude's levels run from low to max. The Artificial Analysis index gives Claude Sonnet 5.5 a score of 54.7 at max effort, and 41.5 at its default effort, called high. Leaderboards usually show the highest effort, so the score you read may not be the score you get.

Tools matter too. Tools are the software that lets a model act, such as running commands. On a benchmark of command-line work, Kimi K3.1 Pro beats Fable 5.2 with Artificial Analysis's tools, 68.2% to 61.6%. On the [Terminal-Bench site](https://www.tbench.ai/leaderboard), where Kimi runs in Anthropic's coding tool, Fable 5.2 scores higher, 65.8% to 59.7%, though the site's error ranges overlap. So a score belongs to a setup: the model, the effort, the prompt, the tools and the provider. The prompt is the instructions you give the model, and the provider is the company that runs the model for you.

A score is also an estimate. An interval is the range where the true score probably lies. A 90% interval is meant to hold it with 90% probability. I call two scores a tie when their intervals overlap.

## The top is a tie

On Epoch's index, Claude Fable 5.2 scores 172.9, with a 90% interval of 169.5 to 176.5. Gemini 4 Neon scores 171.6 and GPT-6.2 Astra 171.4, and their intervals overlap the one for Fable 5.2. So do the intervals of seven more models.

A tie means the leaderboard can't separate the models. With other questions, or another run, the order could change. That's why tied models change order from one leaderboard to the next. So don't choose a model because it leads by a few points.

The best open-weight model, Kimi K3.1 Pro, scores 160.9. Its interval, 158.7 to 163.3, stays below the top group.

![Epoch AI index scores with intervals](/assets/img/posts/how-to-choose-an-ai-model/chartA-top-is-a-tie.png)
_The top three models on Epoch AI's index with their 90% intervals, and the best open-weight model. Seven more models overlap the leader's interval but are not shown. Source: Epoch AI, read 7 December 2026._

## Votes and tasks disagree

Ties are one reason sites disagree. The other is what they measure. Artificial Analysis and Epoch check whether a model completes a task correctly. Arena asks people which of two answers they prefer.

Arena shows two rankings: raw votes, and a default ranking that adjusts the votes for answer style, such as length. Arena calls the default ranking style-controlled. GPT-6.2 Astra is in the top three on both indexes, but 57th on Arena's default ranking and 142nd on raw votes. Claude Fable 5.2 has the top score on both indexes, but ranks 8th and 27th on Arena.

Preference isn't correctness. [A study of format bias](https://arxiv.org/html/2409.11704) in older Arena votes found that people preferred longer answers with more formatting. Winning answers averaged 191.64 words, against 159.77 for the others. I'd use votes to judge which answers people like to read, not which model is right.

![Ranks of two models in four rankings](/assets/img/posts/how-to-choose-an-ai-model/chartB-votes-vs-tasks.png)
_Ranks of Claude Fable 5.2 and GPT-6.2 Astra in four rankings. The rank axis is a log scale, so 1, 10 and 100 are equally spaced. Sources: Artificial Analysis and Epoch AI, read 7 December 2026. Arena, snapshot of 22 November 2026._

## List price is not cost

Labs charge by the token, a short piece of text. Claude Fable 5.2 and GPT-6.2 Astra both list at $8 per million tokens you send and $40 per million tokens the model writes. You can check the prices on [Anthropic's model page](https://platform.claude.com/docs/en/about-claude/models/overview) and [OpenAI's model page](https://developers.openai.com/api/docs/models).

Yet on Artificial Analysis, one of its test tasks costs [$26.54 with Fable 5.2](https://artificialanalysis.ai/models/claude-fable-5-2) and [$4.00 with Astra](https://artificialanalysis.ai/models/gpt-6-2-astra): 6.6 times as much, for an index score of 65 against 62. The price per token is the same, so the gap comes from how many tokens each model writes. The index has no interval, so I wouldn't call that 3-point gap a lead.

What matters for you is the cost per accepted task: the model charges plus the cost of your review and rework time, divided by the results you keep.

![Index score against cost per task](/assets/img/posts/how-to-choose-an-ai-model/chartC-score-vs-cost.png)
_Artificial Analysis index score against cost per task. Anthropic, OpenAI and Google models are in color, and other labs in gray. The cost axis is a log scale, so $0.10, $1 and $10 are equally spaced. Source: Artificial Analysis, read 7 December 2026._

## How to read a benchmark site

Before the lab profiles, check how far to trust the sites behind them. For this post, OpenAI's Codex model audited 47 sites against ten criteria. None earned high trust for a broad comparison of current models. The 3 high ratings each cover a narrow scope, such as math.

Six questions from the audit work on any site:

1. Who runs it: an independent group, a lab, or a company that sells to labs?
2. Who pays for it, and who saw the benchmark early?
3. Does every model get the same setup?
4. Does it repeat runs and publish intervals?
5. Are the questions fresh or private, or are they public?
6. Which model version, benchmark version and run date does it show?

For example, Artificial Analysis and Arena both sell services to labs, and OpenAI commissioned Epoch's FrontierMath benchmark. A link between a site and a lab isn't proof of bias. It's a reason to look for a second source.

No single site answers every question, so start from your question:

| Your question | Where to look | Watch for |
|---|---|---|
| Which models should I try first? | [Artificial Analysis](https://artificialanalysis.ai/leaderboards/models), [Epoch AI](https://epoch.ai/benchmarks?view=table) | Epoch shows intervals. Artificial Analysis's main page doesn't |
| What does it cost, and how fast is it? | Artificial Analysis, [Vals AI](https://www.vals.ai/benchmarks/vals_index) | One estimates time, the other times its runs, and they disagree |
| Which answers do people like? | [Arena text](https://arena.ai/leaderboard/chat/text) | Votes favor long, formatted answers, not correct ones |
| Which model builds web apps best? | [Arena WebDev](https://arena.ai/leaderboard/webdev) | A sub-board for plain web pages has different leaders |
| Which model does coding and agent work best? | [Arena Agent](https://arena.ai/leaderboard/agent), [Terminal-Bench](https://www.tbench.ai/leaderboard), Epoch | The sites disagree, and scores depend on the tools |
| Which model is best at math? | [MathArena](https://matharena.ai/), Epoch's FrontierMath | The newest models came out after MathArena's contests |
| Which model gets facts right? | [SimpleQA Verified](https://arxiv.org/abs/2509.07968), [Artificial Analysis's fact benchmark](https://artificialanalysis.ai/evaluations/omniscience) | A model can give fewer wrong answers just by declining more |

## Each lab has a profile

No lab leads every kind of work. The chart shows where each group of models stands.

![Kinds of work by group of models](/assets/img/posts/how-to-choose-an-ai-model/chartD-lab-profiles.png)
_Where each group of models stands, by kind of work. Leads: first place, held by that group alone. Tie for lead: in the top tie. Mixed: the group's models differ, or the leaderboards disagree. Sources: the leaderboards named in each row, read 7 December 2026, except Arena WebDev and Agent (4 December) and Arena text (22 November)._

I rate my confidence in each claim below with the same rules for every lab. High: two or more sites agree, and a site with intervals separates the leaders. Medium: one site with intervals, or sites that partly agree. Low: one site without intervals, old data, or sites that disagree.

Most results use each model's highest effort, so check the effort you will use.

**Anthropic (Claude)**

- Strong at front-end work, such as building web apps. Opus 5.5 and Fable 5.2 tie for first on [Arena WebDev](https://arena.ai/leaderboard/webdev) (confidence: high).
- Strong at fact questions without web search. Fable 5.2 answers 94.0% correctly on SimpleQA Verified (confidence: high).
- Strong at agent work in real user sessions on [Arena Agent](https://arena.ai/leaderboard/agent). In agent work, a model takes many steps on its own. But Fable 5.2 is only 9th on Epoch's SpireClimb, a long agent simulation (confidence: low).
- Weak on cost. Fable 5.2 costs the most per task on three of the four sites that list cost (confidence: high).
- Weak on speed. On each speed site, the slowest model is a Claude model (confidence: medium).
- Takes only text and images as input.

**OpenAI (GPT)**

- Strong on score per dollar. GPT-6.2 Sol scores 57.3 on the Artificial Analysis index at $1.01 per task (confidence: high).
- Weak on chat votes. Astra is 57th on Arena (confidence: medium).
- Mixed on office work. Astra trails the leaders on [GDPval-AA](https://artificialanalysis.ai/evaluations/gdpval-aa), Artificial Analysis's office benchmark. But it is the best general model on Harvey's legal benchmark (confidence: low).

**Google (Gemini)**

- Strong on chat votes. Gemini models hold the top three places on Arena's raw votes (confidence: medium).
- Strong at visual reasoning. On [Humanity's Sixth Sense](https://labs.scale.com/leaderboard/hss), a Scale benchmark of image and video tasks, Neon scores 75.86 against 59.50 for Fable 5.2 (confidence: medium).
- Strong at long agent simulations. Neon ties Astra for first on SpireClimb (confidence: medium).
- Fewest wrong answers. On [Artificial Analysis's fact benchmark](https://artificialanalysis.ai/evaluations/omniscience), Carbon at high effort answers about 5% of questions wrongly, against 12% for Fable 5.2. But it declines more often, so it also answers fewer correctly: 58% against 79% (confidence: medium).
- Weak at front-end work and at agent work in real user sessions, where the Claude leaders are ahead (confidence: high and medium).
- Takes audio as input, as well as text, images and video.

**Speed and math.** Two sites measure speed in different ways, and they don't agree on a winner. Artificial Analysis estimates GPT-6.2 Sol fastest and Claude Fable 5.2 slowest. Vals AI, which times its runs, finds Gemini 4 Neon fastest, and Claude Opus 5.5 and Sonnet 5.5 slowest. On math, the top models tie on Epoch's FrontierMath. [MathArena](https://matharena.ai/), the one math site the audit rated high, can't rank the newest models. They came out after its contests, so they may have seen the questions in training.

**Others.** Meta's Muse Wonder Full and Moonshot's Kimi K3.1 Pro tie for first on GDPval-AA, but score lower on the Artificial Analysis index (49.9 and 46.6). xAI's Grok 4.7 often declines a question instead of answering it wrongly, but scores 35.4 on the index at $7.77 per task.

## Tips that last

Today's names will be out of date soon. Labs released a new model every one to two months from September to November. These tips come from how benchmarks work, not from any one model, so I expect them to last.

1. **Use a ranking as a shortlist, not a verdict.** The top is usually a tie, so take the three or four models near the top, not only the first one. Include the model you use now.
2. **Read the board for your kind of work.** No lab leads every kind of work. Astra is 2nd on Artificial Analysis and 57th on Arena. The table in "How to read a benchmark site" shows where to look for each question.
3. **Try the shortlist on your own work.** Give each model the same few real tasks, side by side, at the effort you will use. Judge the finished work, not how the session felt. In [a trial by METR](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), developers believed AI made them 20% faster, but they took 19% longer. Try each task twice, because [the same model can give a different answer](https://arxiv.org/html/2512.07795) the next time.
4. **Pick the cheapest model that is good enough.** For routine work, compare cost per task, not list price. Pay for the top model only where a mistake costs more than the price difference.
5. **Try again when something changes.** A new model, a new price or a new prompt can change the answer. Run the same side-by-side try again, with the same tasks.

The research found no study showing that picking a model by public rank leads to better work, and nobody has tested these tips as a whole. I think they are reasonable, but I haven't proven them.
