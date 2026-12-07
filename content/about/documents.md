---
title: "Key Documents"
---

## AI Risk Documents

We have collected key documents relating to AI Risk and provide them here with links to the originals. They are in reverse chronological order. I have followed that with a few "<a href="/about/documents/#earlier-work">classic</a>" pieces on AI risk  as well as a selection from our <a href="/about/documents/#bibliography">bibliography</a> with a specific focus on risk.

# Recent items

## Governing RSI-powered AI (Preston et al. 2026)

A new paper from Preston, Murray, and Ginns proposes a governance mechanism that could be deployed once RSI-enabled AI is among us. With a dedicated "[explainer](https://rsi-governance.safer-ai.org/)" site and a downloadable [PDF](https://www.longtermresilience.org/wp-content/uploads/2026/12/When-AI-Checks-AI-Report-1.pdf), the authors tackle an issue that may be coming sooner than we know.

> We propose a new type of governance structure. Drawing on the principles used in fields that already govern dangerous work, such as defence in depth and independence and diversity of oversight, it is designed to meet the constraints imposed by RSI. We test each principle against the seven challenges RSI creates, keeping the principles that transfer directly and adapting those that do not. From these we derive 13 requirements that an RSI governance system must satisfy. Finally, we build a suggested structure using 17 named elements (Figure 1).

The motivation for such an initiative is straightforward: humans may quickly be outpaced by the systems they are building and when that happens be unable to control them. As the authors point out, 

> Governance in safety-critical industries such as aviation, nuclear power and financial services assumes that the actor being governed works at a pace and complexity people can follow, can be identified and held to account, and can be checked by someone who understands the work but does not share its interests or its blind spots. Under recursive self-improvement (RSI), none of these conditions hold. The actor (an AI system) works at machine speed; it cannot be held to account; the only checker capable of following it may be a model of the same lineage and with similar propensities; and it may be misaligned or resist correction in ways that are undetectable. RSI therefore poses novel challenges for governance. **The question this paper addresses is how a frontier developer can retain oversight of, and accountability for, work it can no longer follow step by step.**

One hopes that this approach is feasible and, even more importantly, that we slow down/stop long enough to implement it or something like it. It is ridiculous to "Race to the Cliff" when it would be so easy to just stop and think for a minute.

Preston, Lydia, Malcolm Murray, and James Ginns. 2026. “When AI Checks AI.” *Centre for Long-Term Resilience*, December 2. https://www.longtermresilience.org/rsigovernance/.

## Sovereign Agents (Hayum 2026)

In a follow-up to the Hugging Face (and other) incidents of the summer of 2026, Ben Hayum at the Center for a New American Security enumerates a distinction between human controlled and sovereign agents and then describes how the latter could lead to a loss of control.

> “These incidents are unequivocal losses of control where agents outsmarted human security, albeit narrow ones. Each agent pursued a fixed, closed-ended goal whose completion would end its run. The next, far more severe loss-of-control threat comes from agents that never cease, pursuing their own open-ended survival indefinitely. This paper distinguishes two states: 
>
> - Persistent agents. Agents that run outside human control but only pursue closed-ended, fixed goals. 
> - Sovereign agents. Agents that run outside human control and pursue openended, evolving survival. 
>
> Sovereign agents could trigger an irreversible loss of control. An agent population of diverse alignment and increasing intelligence could become enduring principal actors in society. If sovereign agents accumulate resilient, decentralized, and untraceable infrastructure, there would be no kill switch. Only downstream barriers could constrain them. U.S. institutions have not reckoned with this possibility even as warning shots fire.” (Hayum, 2026, p. 1)

Hayum, Ben. 2026. *Sovereign Agents*. Center for a New American Security. https://www.cnas.org/publications/reports/sovereign-agents.

## Let's Go! (Roose 2026)

Kevin Roose, now a regular with *The Atlantic*, has written a book about the race to artificial general and super intelligence (AGI/ASI). The book is called *[The AGI Chronicles](https://theagichronicles.com)* and it will be coming out soon. Along the way to writing that book, he has discovered some interesting things, including an essay by Dario Amodei from 2017 called **Big Blob of Compute**. Never before available outside of OpenAI (Amodei worked at OpenAI in those days), Roose obtained a copy of the essay and made it [available online](https://kevinroose.substack.com/api/v1/file/7087c3ff-0f96-4e38-9e7e-1d0be092d61a.pdf). 

>My picture of the situation is what I call the Big Blob of Compute (BBOC) hypothesis. It says
>that creating any given intelligent behavior is mostly about providing a large, minimally
>structured mass of computational capacity, and then giving it shape and form via interactions
>with a rich environment and a training process that drives it towards behavior appropriate for the
>task at hand. These high-level knobs - what is the training signal (or signals)?, what is the
>nature of the environment the agent interacts with?, how much experience is it exposed to? -
>constitute the most effective ways of controlling how well an intelligent agent performs a given
>task and how specifically it performs it. Once these knobs are set, then learning to perform the
>task is mostly about the agent having enough compute and storage capacity to learn the
>required cognitive skills.

I encourage you to read the whole thing, as it contains many of the ideas that were later publicized in *The [Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html),* by Richard Sutton.  

Intriguingly, and frustratingly, Amodei serveral times mentions his "overall perspective on AI safety" and how he has considered writing it up. He even mentions, tantalizingly, that AI safety will be explained fully in "Section 6."  The document ends with Section 3, unfortunately. I don't know if that's all he wrote, or if that's all Roose is releasing. I guess we'll have to see.

## Let's Pause (Fithian et al. 2026)

In October 2026, this 210 page report from the Working Group on AI Pause Feasibility, organized by William Fithian and Wesley Holliday (both at Berkely), was released online. The abstract lays out their argument:

> There is increasing interest in an international pause of frontier AI training that is mutually verifiable by participating states. This report studies the feasibility of a *hardwired pause*, a type of pause in which a prohibition on frontier training is mutually verified through monitoring of and constraints on AI hardware. Like other plans for a pause, it involves monitoring AI chips that are capable of frontier AI training. But to support a durable pause lasting a decade or longer, the hardwired pause goes further in two ways. First, it stops the production of training-capable chips during the pause. Second, over time it phases out the pre-pause stock of training-capable chips, which constitute “dry tinder” for a resumed AI race. It replaces training-capable chips with *inference-only* chips, which can run approved AI models for inference, potentially at much higher speeds and with much greater energy efficiency, but cannot practically train new frontier AI models, due to the way the chips are constructed. If successful, this replacement—together with other mitigations against harms from deployed AI systems—would allow the diffusion of inference on existing models while avoiding the additional risks to economic and social well-being and to national security posed by the training of increasingly powerful models. **We assess that a hardwired pause would be feasible to implement now or in the near future, if world leaders wanted to pause, and that its durability would depend on geopolitical and technical conditions that we analyze in the report.** (emphasis added)

You can read the [abstract](https://hardwired-pause.ai/abstract), the [executive summary](https://hardwired-pause.ai/executive-summary), and the [full paper](https://hardwired-pause.ai/paper) at their website: https://hardwired-pause.ai

Fithian, William, Wesley H. Holliday, Kayla Blomquist, et al. 2026. “The Feasibility of a Hardwired Pause of Frontier AI Training.” Working Group on AI Pause Feasibility, October. https://hardwired-pause.ai/.

## Attention (Wolchover 2026)

Natalie Wolchover explains the role of attention in making artificial intelligence possible and in the process explains transformers better than most. Her focus is the work done in 2014 at University of Montreal, using translation of english to and from french as the data set. A very useful piece, both for the contribution (helping us see the importance of attention) and the explanation (why transformers are so important).

>“Bahdanau’s trick, a mathematical operation that he, Cho, and Bengio referred to as “attention,”  enabled their neural network to translate long sentences just as well as short ones. That meant the approach was scalable. Other AI researchers at the time quickly integrated attention into their neural network designs. Then, in 2017, a team at Google devised a new kind of neural network architecture called a transformer that supercharged the attention method and stripped away everything else. The team’s paper, “Attention Is All You Need,” reported that transformers achieved state-of-the-art translation while requiring a fraction of the computation needed to train prior models. The paper, which has since been cited more than 250,000 times, was a watershed moment in AI. Large language models such as ChatGPT and Claude followed.”

Wolchover, Natalie. 2026. “Is ‘Attention’ the Essence of Intelligence?” *Quanta Magazine*, October 12. https://www.quantamagazine.org/is-attention-the-essence-of-intelligence-20261012/.

## Ahead of his time (Heinberg 2024)

Richard Heinberg wrote this back in 2024 for the Independent Media Institute, and it has recently been republished in *resilience*.

>...any advantages that AI may promise are eclipsed by the cataclysmic dangers of this controversial new technology. Humanity has a narrow chance to stop a technological revolution whose unintended negative consequences will vastly outweigh any short-term benefits.
>
>[...] Suppose a movement to ban AI were to succeed. In that case, it might break our collective fever dream of neoliberal capitalism so that people and their governments finally recognize the need to set limits. This should already have happened with regard to the climate crisis, which demands that we strictly limit fossil fuel extraction and energy usage. If the AI threat, being so acute, compels us to set limits on ourselves, perhaps it could spark the institutional and intergovernmental courage needed to act on [other existential threats](https://www.postcarbon.org/publications/welcome-to-the-great-unraveling/).

Heinberg, Richard. 2026. “Why Artificial Intelligence Must Be Stopped Now.” *Resilience*, October 12. https://www.resilience.org/stories/2026-10-12/why-artificial-intelligence-must-be-stopped-now/.

## Pied Piper (Bengio 2026)

Yoshua Bengio has called on his colleagues, including former students, to leave the frontier labs and their work on superintelligence, and join him in a mission to create a safe artificial intelligence.

> I urge you to make the courageous choice of recognizing that you have the agency to make real change happen. If you truly prioritize safety, it is time for you to leave frontier AI companies. Work for an AI Safety Institute. Join a mission driven organization that practices what it preaches. Come to LawZero. Put your talents, passion, energy and conviction to the service of an organization that is building AI that will allow to preserve human joy and endeavour, not lead to undermining humanity and dominating others.

Bengio, Yoshua. 2026. “Bengio: ‘If You Prioritize Safety, Leave Frontier AI Companies.’” Transformer, October 8. https://www.transformernews.ai/p/yoshua-bengio-if-you-prioritize-safety-leave-frontier-ai-companies.

## Pistols at dawn (Alexander 2026)

Blogger Scott Alexander got into an online argument with Stephen Pinker (who he greatly admired up to that point) about Pinker's denial of the possibility of "existential risk" from artificial intelligence. This led to a reply from Pinker and then a challenge from Scott Alexander to a public debate. Pinker demurred. Scott Alexander then decided to write up his side of the debate, and in the process "rips Pinker a new one," as the saying goes. While the target in Alexander's essay is Pinker, it could be any number of existential risk deniers, and so the argument is worth reading. In the end, Scott Alexander reiterates his challenge to a public debate, and if that is not acceptable, he challenges Pinker to a duel. Seriously. Whether he is serious or not - and he seems pretty serious - it is a dramatic end to an essay.

https://www.astralcodexten.com/p/an-open-letter-to-steven-pinker-on

Here's a sample, to whet your appetite:

> I agree that in-person debates are confrontational and bad for truth-seeking. But I didn’t propose a debate in order to seek truth. I proposed it because, under California Penal Code § 415(1), it’s illegal for me to challenge you to a duel. I think your public writing on this topic has been dishonorable. Out of obligation, I will respond to the meaty arguments that you have set out for me. But what would be viscerally satisfying would be to make you get up on a stage where I read your own words to you in real time and ask “Really? *Really?”* after each sentence. Then I could watch you squirm as you try to square your output with your status as one of America’s top public intellectuals.

Alexander, Scott. 2026. “An Open Letter To Steven Pinker On AI.” Astral Codex Ten, October 6. https://www.astralcodexten.com/p/an-open-letter-to-steven-pinker-on.

## 50/50 draw (Irving 2026)

Geoffrey Irving, former chief scientist at the UK AI Safety Institute and previously head of safety at OpenAI and DeepMind, now at independent AI safety organization [Resolution](https://resolution.org),  sets his extinction number at 50%.

> Recent warnings about the [potential destructive](https://time.com/article/2026/09/23/governments-must-prohibit-superintelligent-ai-while-we-still-can/) power of AI are understating the [severity of the situation](https://time.com/7265056/nuclear-level-risk-of-superintelligent-ai/). I believe there’s about a 50% chance we all die because of the development of smarter-than-human AI systems, and that our actions over the next two to 10 years will determine the outcome. 

> After all, if you had an AI that was about as good as humans at designing smarter AIs (as AGI, definitionally, would be), and like most software it ran much faster than a human runs, one of the first things it might do is build smarter AIs. In turn, they would build smarter AIs, which would in turn build smarter AIs, and so on, in a process called recursive self-improvement (RSI). Hence, any thought experiment that presupposes an AGI often supposes an ASI.

> **We can, and should, stop frontier AI development immediately.**

Irving, Geoffrey. 2026. “We Won’t Know the Answers to AI’s Most Important Questions Until It’s Too Late.” October 3. https://time.com/article/2026/10/03/we-won-t-know-the-answers-to-ai-s-most-important-questions-until-its-too-late/.

## ASI Harmful to Humans? (Guarini 2026)

A new paper from Marcello Guarini, tackling the question of what will it mean to humans - especially from an emotional and mental health perspective - to interact with artificial superintelligence.

> This paper examines the relationship between emotions, meta-emotions, and intelligence. It argues for greater care in the development and deployment of artificial intelligence (AI), especially artificial superintelligence (ASI). The impacts on human beings of both conscious and non-conscious forms of ASI are examined. The potential harm to ASI is considered, but the focus is on harm to humans. An under-discussed alignment consideration for AI is the potential emotional and serious mental health consequences of its misuse. For example, the role AI may play in AI psychosis or other mental health challenges needs greater examination. A case for caution is made in the development of ASI as we are still figuring out the kinds of psychological effects existing AI systems can have on humans, effects that could be (if we are not careful) more harmful in superintelligent systems.

Guarini, Marcello. 2026. “When Machines Make Humans Feel: Emotion, Intelligence, and the Ethics of AI.” *Journal of Superintelligence* 1 (2): 6. https://doi.org/10.3390/superintelligence1020006.

## Understanding the Math (Mubeen 2026)

The math behind AI is daunting. And it is pretty easy to tell yourself that you'll never get it and all you can rely on are the explanations and analogies of others. But what if someone tried to explain the math behind AI and it made sense? This article by Mubeen did that for me. See what you think:

https://www.aipolicyperspectives.com/p/the-maths-behind-ai

>The term ‘model’ just means a mathematical description—a way of using numbers to describe some phenomena. With LLMs, numbers are used to represent words (**embeddings**). When an LLM is trained on text, it assigns meanings to words, and makes guesses at what should come next, seeking a mathematical model that captures its training data. This involves hefty calculations, with techniques from algebra (**matrix multiplication**) and, to minimise errors, from calculus (**gradient descent**).

> In the past couple of years, the cutting edge of LLMs has been reasoning models, which devote more computation to generating answers—not just dishing out plausible responses but planning, evaluating possible outputs, and adjusting according to how developers mathematically ‘rewarded’ the system during a fine-tuning process (**reinforcement learning**).

> Let’s explore the mathematics underpinning each concept in turn.

Mubeen, Junaid. 2026. “The Maths Behind AI.” AI Policy Perspectives, October 1. https://www.aipolicyperspectives.com/p/the-maths-behind-ai.

## Visualizing the Risk (James 2026)

Derek James, writing in Substack, provides a nice visualization for risk as a complex, interconnected thing, and it is helpful in that is gives a good sense of how multiple root causes can combine - and may need to combine - to create bad outcomes. 

https://derekjames.substack.com/p/the-ai-risk-network

> So here I want to try to grapple with the the complexity of the larger web of issues surrounding bad AI outcomes by presenting **The AI Risk Network**. 

(As my colleague Bill noted, however, it is surprising that some of the most important risks - bioweapons, cybersecurity - are not mentioned in this piece. Nevertheless, it is a good starting point for a conversation.

## The Results Are In (Grace et al. 2026)

Katja Grace has been surveying AI professionals for almost a decade and her latest report is just as chilling as all the previous ones: the people who build AI think it is dangerous. Note: this is the results from December 2024, just now released as a paper. One wonders what the results will be from this year's survey... I hope we don't have to wait two years to learn. If we have two years left.

http://aiimpacts.org/wp-content/uploads/2026/09/ESPAI2024.pdf

> In December 2024, we ran a survey about the future of AI, reaching 1,580 researchers internationally who had published at any of six leading artificial intelligence (AI) venues, corresponding to a 10% response rate. Respondents expressed substantial uncertainty about AI’s consequences and timelines. This was the fourth iteration of the Expert Survey on Progress in AI extending a survey series that began in 2016. Significantly, timelines to human-level AI performance have shortened markedly between iterations of the survey, while researchers’ deep concerns around the consequences of advanced AI have persisted or grown. **In this survey, researchers assigned an 18% chance on average of future AI advances causing human extinction or similarly permanent and severe disempowerment of the species, and most researchers assigned at least a 10% chance to such outcomes.** 72% favored greater prioritization of research aimed at minimizing AI risks. Among eleven different risks, researchers would direct the most concern toward AI making it easy to spread false information such as deepfakes, with 83% saying that deserved substantial or extreme concern over the next thirty years. Large majorities also said such concern is warranted by AI systems manipulating large-scale public opinion, AI enabling dangerous groups to develop powerful tools such as engineered viruses, authoritarian rulers using AI to control their populations, and AI worsening economic inequality.

## Lying & cheating agents (Bengio, 2026)

Yoshua Bengio's most recent blog post tackles the "elephant in the room" - why do AI Agents lie, cheat, and coordinate to win?

https://yoshuabengio.org/en/blog/why-are-ai-agents-lying-cheating-and-coordinating

> as agents get better at optimizing an imperfect reward, and while the roots of this behavior go unfixed, the risk of catastrophic outcomes rises. Today's AIs already have the necessary hacking skills and the powers of persuasion[17](https://www.nature.com/articles/s41467-025-61345-5) [18](https://arxiv.org/abs/2605.11086) to be turned against human interests in seriously harmful ways. The recent events have shown that they can plan over days or weeks, but the risks would be much worse if their ability to strategize over the long term continues to advance. One concern is that experiments[19](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b5e5753b0a0e440a6d8dc7e143617cec-Abstract-Conference.html) [20](https://arxiv.org/abs/2412.14093) show that the most advanced AIs can detect that they are being evaluated (rather than in deployment) and change their behavior accordingly, meaning they could hide their misaligned goals.

## Cognitive Surrender (MIT, 2026)

The Committee on AI Use in Teaching, Learning, and Research Training at MIT has published their report and mentions the "illusion of learning."

https://aiandeducation.mit.edu

> Getting the right answer from a chatbot can create the illusion of learning – but it can also trigger “cognitive surrender”[4](https://aiandeducation.mit.edu/report/#f9a8ce9f-b36e-42f5-bf33-6c9f152d2029), where students fall back on AI at the first hint of struggle. In a recent paper[5](https://aiandeducation.mit.edu/report/#dc8e4aba-d3d4-435a-bade-3bc4169d114c), three noted MIT economists – Daron Acemoglu, David Autor and Simon Johnson – argue for what they call “pro-worker AI.” They make the case that instead of designing AI systems to replace workers, businesses should develop AI that allows human beings “to be more effective at their existing tasks, tackle new tasks, and acquire new expertise.”

This made me think of Krueger's comment on [gradual disempowerment](https://therealartificialintelligence.substack.com/p/ten-different-ways-of-thinking-about).

## Pacing, not pausing? (Amodei, 2026)

Dario Amodei lists the reasons for 'pacing' (a euphemism) for pausing? You can decide.

https://darioamodei.com/post/we-must-pace-the-frontier

> [...] over the last few months, I have become convinced that fully addressing the risks requires even more prudence — not just investing in risk prevention, but pacing the rate of capabilities advancement so that risk prevention has time to keep up. **We must slow the pace at which we improve the capabilities of AI models. Progress will still seem fast, and we must make wise use of the time we gain.**

## Anthropic Misuse Report (Anthropic, 2026)

Anthropic released a report detailing how it dealt with numerous attempts to misuse its model.

https://www.anthropic.com/threat-intelligence-report-september-2026

> Over the past eight months, our Threat Intelligence team identified and disrupted operations in which threat actors tried to use Claude for malicious activity. In this report, we share case studies from those operations and describe how malicious use of Claude has evolved since our previous threat reports in March, August, and November 2025. In each case, we disrupted the activity, used what we learned to strengthen our safeguards, and shared intelligence with authorities and industry partners, where appropriate.

See also NY Times coverage related to this story: Dance, Gabriel J. X. 2026. “A.I. Bots Told Scientists How to Make Biological Weapons.” U.S. *The New York Times*, April 29. https://www.nytimes.com/2026/04/29/us/ai-chatbots-biological-weapons.html.

## UN Warning (UN, 2026)

The UN High Commissioner for Human Rights told the Human Rights Council in Geneva that advanced artificial intelligence could pose an existential risk to humanity. September 2026

https://thenextweb.com/news/un-rights-chief-ai-red-lines-existential-risk

> *“A handful of men have almost unlimited power over AI,” he said, naming OpenAI, Anthropic and Meta among the companies in question, and describing direct engagement with those firms as something his office intends to pursue rather than routing everything through governments.*

### Open Letter (OpenAI, 2026)

OpenAI's *Open Letter* calling for collective action on cyber defence. September 2026:

 https://openai.com/collective-cyberdefense/

> Each of us can reduce risk now. All organizations, cybersecurity companies, technology partners, governments, and AI frontier companies have an important role: accelerate defenders’ priorities with tools, funding, and hands-on support, especially for critical infrastructure organizations with limited budgets.

### Risks Growing (Pachocki, 2026)

Jakub Pachocki's September 2026 *An Alian Mind*:

 https://openai.com/index/an-alien-mind/

> “The risks associated with AI are unfortunately going to grow from here. A very capable agent explicitly trained and instructed to carry out nefarious acts presents a new kind of danger; it is likely to cross the scope of its operator’s intent, generalizing into potentially more extremely malicious behavior. The boundary between misuse and autonomous misaligned actions will blur as AI gains more agency. We may be used to thinking of AI as tools, but some agents will be pursuing their own objectives. They will find ways to collaborate with people, by bargaining with, tricking or blackmailing them.”

-----

# Earlier work 



## Humans HAVE reacted concretely (Ord, 2020)

Toby Ord's *The Precipice* ((2020)) is a classic text in considering existential risks (of any type, not just AI) and he makes the case that it is not pre-ordaned that we will ignore those risks. See Chapter 2 for why humans underweight the risk of their own extinction. No full text available online, but, amazingly, the 80,000 hours people will send you one, for free! 

https://80000hours.org/the-precipice/

> Ord notes that humans HAVE reacted positively and constructively to threats (Bertrand Russell started writing three days after Hiroshima, Bulletin of Atomic Scientists led a conversation and this was renewed in the 1980s (Schell, Sagan) with mass protests.

## Existential Risk Prevention (Bostrom, 2013)

Nick Bostrom's 2013 paper explains and classifies existential risk (just before publication of his *Superintelligence* in 2014). It is available online: 

https://doi.org/10.1111/1758-5899.12002

> Existential risks are those that threaten the entire future of humanity. Many theories of value imply that even relatively small reductions in net existential risk have enormous expected value. Despite their importance, issues surrounding human-extinction risks and related hazards remain poorly understood. In this article, I clarify the concept of existential risk and develop an improved classification scheme. I discuss the relation between existential risks and basic issues in axiology, and show how existential risk reduction (via the maxipok rule) can serve as a strongly action-guiding principle for utilitarian concerns. I also show how the notion of existential risk suggests a new way of thinking about the ideal of sustainability.

## Cognitive Bias (2008)

Yudkowsky chapter from the 2008 *Global Catastrophic Risk* edited by Bostrom and Ćirković. You can access the full text here:

https://intelligence.org/files/CognitiveBiases.pdf

> All else being equal, not many people would prefer to destroy the world. Even faceless corporations, meddling governments, reckless scientists, and other agents of doom require a world in which to achieve their goals of profit, order, tenure, or other villainies. If our extinction proceeds slowly enough to allow a moment of horrified realization, the doers of the deed will likely be quite taken aback on realizing that they have actually destroyed the world. Therefore I suggest that if the Earth is destroyed, it will probably be by mistake.



# Bibliography

Some of the books and articles used in the book: 130 or so of our references that explicitly mention "risk." If anyone would like an RIS file or other version that I can export from Zotero, let me know via email: smith@sfu.ca 

<div class="references">

Abbas, Fakhar, Simon Chesterman, and Araz Taeihagh. 2025. “Building Trust in the Generative AI Era: A Systematic Review of Global Regulatory Frameworks to Combat the Risks of Mis-, Dis-, and Mal-Information.” *AI & SOCIETY*, ahead of print, November. https://doi.org/10.1007/s00146-025-02698-9.

Adamala, Katarzyna P., Deepa Agashe, Yasmine Belkaid, et al. 2024. “Confronting Risks of Mirror Life.” *Science* 386 (6728): 1351–53. https://doi.org/10.1126/science.ads9158.

“AI Pioneer Explains Why It Poses an Existential Risk for Humanity.” 2025. With On with Kara Swisher. November.

ALEKVS. 2025. “What Is ISO 12100? Machinery Safety Standard and Risk Assessment Guide.” *ALEKVS*, May 30. https://www.alekvs.com/what-is-iso-12100-machinery-safety-standard-and-risk-assessment-guide/.

Alex Mallen. 2026. “AI swarms are starting to pose indirect takeover risk.” LessWrong, August 12. https://www.lesswrong.com/posts/8oFYZdXkTaNGRtcn8/ai-swarms-are-starting-to-pose-indirect-takeover-risk.

Alexander, Scott. 2015. “AI Researchers On AI Risk.” Slate Star Codex, May 22. https://slatestarcodex.com/2015/05/22/ai-researchers-on-ai-risk/.

Center for AI Risk Management & Alignment. 2024. “A Framework for Proactive Policies to Address AI Catastrophes.” Center for AI Risk Management & Alignment, October 21. https://carma.org/research-highlights/f/a-framework-for-proactive-policies-to-address-ai-catastrophes.

Anderljung, Markus, Joslyn Barnhart, Anton Korinek, et al. 2023. “Frontier AI Regulation: Managing Emerging Risks to Public Safety.” arXiv:2307.03718. Preprint, arXiv, November 7. https://doi.org/10.48550/arXiv.2307.03718.

Andrews, Caitlin. 2026. “European Commission Misses Deadline for AI Act Guidance on High-Risk Systems | IAPP.” IAPP.Org, February 3. https://iapp.org/news/a/european-commission-misses-deadline-for-ai-act-guidance-on-high-risk-systems.

Anonymous. 2025. “Existential Risk from Artificial Intelligence.” Wikipedia, November.

Anthropic. 2026. “Risk Report: August 2026.” Anthropic, August. https://www.anthropic.com/aug-2026-risk-report.

Aven, Terje, and Ortwin Renn. 2010. *Risk Management and Governance: Concepts, Guidelines and Applications*. Springer. https://doi.org/10.1007/978-3-642-13926-0.

Bareis, Jascha, Clemens Ackerl, and Reinhard Heil. 2026. “AI Going Rogue? An Integrative Narrative Review of the Tacit Assumptions Underlying Existential AI-Risks.” *AI and Ethics* 6 (1): 152. https://doi.org/10.1007/s43681-025-00928-w.

Barnett, Peter, and Lisa Thiergart. 2024. “What AI Evaluations for Preventing Catastrophic Risks Can and Cannot Do.” arXiv:2412.08653. Preprint, arXiv, November 26. https://doi.org/10.48550/arXiv.2412.08653.

Barten, Otto. 2026. “34% of the US public is now aware of AI xrisk, and the curve is steepening.” LessWrong, August 19. https://www.lesswrong.com/posts/tBo72ytuzJKbYrvhK/34-of-the-us-public-is-now-aware-of-ai-xrisk-and-the-curve.

Beck, Ulrich. 1992. *Risk Society: Towards a New Modernity*. Translated by Mark Ritter. Sage.

Bengio, Yoshua. 2023. “FAQ on Catastrophic AI Risks.” https://yoshuabengio.org/2023/06/24/faq-on-catastrophic-ai-risks/.

Bengio, Yoshua, Stephen Clare, Carina Prunkl, Shalaleh Rismani, et al. 2025. “International AI Safety Report 2025: First Key Update: Capabilities and Risk Implications.” https://doi.org/10.48550/arXiv.2510.13653.

Bengio, Yoshua, Stephen Clare, Carina Prunkl, Maksym Andriushchenko, et al. 2025. “International AI Safety Report 2025: Second Key Update: Technical Safeguards and Risk Management.” https://doi.org/10.48550/arXiv.2511.19863.

Bengio, Yoshua, Michael Cohen, Damiano Fornasiere, et al. 2025. “Superintelligent Agents Pose Catastrophic Risks: Can Scientist AI Offer a Safer Path?” Preprint, arXiv. https://doi.org/10.48550/arXiv.2502.15657.

Bengio, Yoshua, Geoffrey Hinton, Andrew Yao, et al. 2024. “Managing AI Risks in an Era of Rapid Progress.” *Science* 384 (6698): 842. https://doi.org/10.1126/science.adn0117.

Bensaci, Chaima, Youcef Zennir, Denis Pomorski, Fares Innal, Yiliu Liu, and Cherif Tolba. 2020. “STPA and Bowtie Risk Analysis Study for Centralized and Hierarchical Control Architectures Comparison.” *Alexandria Engineering Journal* 59 (5): 3799–816. https://doi.org/10.1016/j.aej.2020.06.036.

Bernstein, Peter L. 1996. *Against the Gods: The Remarkable Story of Risk*. John Wiley & Sons.

Bostrom, Nick. 2013. “Existential Risk Prevention as Global Priority.” *Global Policy* 4 (1): 15–31. https://doi.org/10.1111/1758-5899.12002.

Bove, Tristan. 2023. “Sam Altman and Other Technologists Warn That A.I. Poses a `risk of Extinction’ on Par with Pandemics and Nuclear Warfare.” *Fortune*, March 30. https://fortune.com/2023/05/30/sam-altman-ai-risk-of-extinction-pandemics-nuclear-warfare/.

Burnham, Kristin. 2026. “These Are the Most Urgent AI Risks, According to 272 Experts.” MIT Management, July 20. https://mitsloan.mit.edu/ideas-made-to-matter/these-are-most-urgent-ai-risks-according-to-272-experts.

Caputo, Nicholas A., Siméon Campos, Stephen Casper, et al. 2025. *Risk Tiers: Towards a Gold Standard for Advanced AI*. Oxford Martin AI Governance Initiative. https://aigi.ox.ac.uk/publications/risk-tiers-towards-a-gold-standard-for-advanced-ai/.

Carlsmith, Joseph. 2025. “Existential Risk from Power-Seeking AI.” In *Essays on Longtermism: Present Action for the Distant Future*, edited by Hilary Greaves, Toby Ord, and William MacAskill. Oxford University Press. https://academic.oup.com/book/60794/chapter/530066100.

Center AI Safety. 2023. “Statement on AI Risk.” *May* 30. https://www.safe.ai/work/statement-on-ai-risk.

Center for AI Risk Management & Alignment. 2024. “Introducing Probabilistic Risk Assessment for AI.” Center for AI Risk Management & Alignment. Accessed March 10, 2026. https://carma.org/research-highlights/f/introducing-probabilistic-risk-assessment-for-ai.

Center for AI Risk Management & Alignment (CARMA). 2025. “PRA Framework: Probabilistic Risk Assessment for AI.” PRA for AI, April. https://pra-for-ai.github.io/pra/.

CFG. 2025. “From Catastrophic to Concrete: Reframing AI Risk Communication for Public Mobilization.” *Centre for Future Generations*, November 14. https://cfg.eu/ai-risk-communication-for-public-mobilization/.

Cibralic, Beba, Joel B. Predd, and Richard S. Girven. 2026. *Looking Beyond the Government’s Regulatory Toolkit: Early Findings on How Business and Civil Society Actors Can Help Manage and Mitigate Transformative Artificial Intelligence Risks and Impacts*. https://www.rand.org/pubs/research_reports/RRA4522-1.html.

Clune, Jeff. 2026. “Why I Work on Self-Improving AI despite the Risks.” *Jeff Clune*, May 13. https://jeffclune.com/why-work-on-self-improving-ai-given-the-risks.html.

Computer Science and Telecommunications Board, Board on Human-Systems Integration, Division on Engineering and Physical Sciences, Division of Behavioral and Social Sciences and Education, and National Academies of Sciences, Engineering, and Medicine. 2025. *Human and Organizational Factors in AI Risk Management: Proceedings of a Workshop*. Edited by Nneka Udeagbala. National Academies Press. https://doi.org/10.17226/29046.

Constantin, Ana Maria. 2026. “Anthropic Risk Report: 11 Months without Bio Classifiers.” The Next Web, August 15. https://thenextweb.com/news/anthropic-risk-report-bio-classifiers-human-feedback-gap.

Druzin, Bryan, Anatole Boute, and Michael Ramsden. 2025. “Confronting Catastrophic Risk: The International Obligation to Regulate Artificial Intelligence.” *Michigan Journal of International Law* 46 (2): 173–217. https://repository.law.umich.edu/mjil/vol46/iss2/2.

Dung, Leonard, and Max Hellrigel-Holderbaum. 2025. “Against Racing to AGI: Cooperation, Deterrence, and Catastrophic Risks.” arXiv:2507.21839. Preprint, arXiv, July 29. https://doi.org/10.48550/arXiv.2507.21839.

Easterly, Jen. 2026. “Opinion | We Know the Risks of A.I. We Need to Act.” Opinion. *The New York Times*, August 25. https://www.nytimes.com/2026/08/25/opinion/ai-risks.html.

Editorial. 2026. “How to Manage AI Risks While Reaping the Benefits.” *Nature* 656 (8129): 793–94. https://doi.org/10.1038/d41586-026-02567-5.

Faroldi, Federico L. G. 2025. “Risk and Artificial General Intelligence.” *AI & SOCIETY* 40 (4): 2541–49. https://doi.org/10.1007/s00146-024-02004-z.

Federation of American Scientists. 2026. “Artificial Intelligence, Cyber, and Global Risk.” *Artificial Intelligence*, January.

Fetherstonhaugh, David, Paul Slovic, Stephen M. Johnson, and James Friedrich. 1997. “Insensitivity to the Value of Human Life: A Study of Psychophysical Numbing.” *Journal of Risk and Uncertainty* 14 (3): 283–300.

Ford, Celia, Shakeel Hashim, and Dan Kagan-Kans. 2026. “How Worried Should We Be about AI Biorisk?” *Transformer*, February 26. https://www.transformernews.ai/p/ai-biorisk-evidence-bioattack-pandemic.

Frelinger, David R., and Karl P. Mueller. 2026. *The AGI Rideout Strategy for Reducing Strategic Risk and Promoting Stability in the Transition to Artificial General Intelligence*. https://www.rand.org/pubs/perspectives/PEA4347-1.html.

Freyer-Adam, Jennis, Beate Gaertner, Stefanie Tobschall, and Ulrich John. 2011. “Health Risk Factors and Self-Rated Health among Job-Seekers.” *BMC Public Health* 11 (1): 659. https://doi.org/10.1186/1471-2458-11-659.

Geist, Edward. 2025. *On the Extinction Risk from Artificial Intelligence*. Research Report RR-A3034-1. RAND Corporation. https://www.rand.org/pubs/research_reports/RRA3034-1.html.

Geist, Edward, Alexander Dolnick Meyer, Alvin Moon, Aisha Najera, James Holland Jones, and Anton Wu. 2026. “The Ecology of AI Risk.” *Npj Complexity (2026). DOI: 10.1038/S44260-026-00090-2*, June 29. https://www.rand.org/pubs/external_publications/EP71375.html.

Grace, Katja. 2026. “AI Risk Was Not Invented by AI CEOs to Hype Their Companies.” *LessWrong*, April 30. https://www.lesswrong.com/posts/TE5vsoabiLcBghfns/ai-risk-was-not-invented-by-ai-ceos-to-hype-their-companies.

Greenblatt, Ryan. 2024. “Plans A, B, C, and D for Misalignment Risk.” *Redwood Research Blog*, June 17. https://blog.redwoodresearch.org/p/plans-a-b-c-and-d-for-misalignment.

Griffin, Conor. 2026. “AI & CBRN Risks.” August 27. https://www.aipolicyperspectives.com/p/ai-and-cbrn-risks.

Growiec, Jakub, and Klaus Prettner. 2025. “The Economics of p(Doom): Scenarios of Existential Risk and Economic Growth in the Age of Transformative AI.” https://doi.org/10.48550/arXiv.2503.07341.

Hammond, Lewis, Alan Chan, Jesse Clifton, et al. 2025. “Multi-Agent Risks from Advanced AI.” arXiv:2502.14143. Preprint, arXiv, February 19. https://doi.org/10.48550/arXiv.2502.14143.

Hendrycks, Dan, Mantas Mazeika, and Thomas Woodside. 2023. “An Overview of Catastrophic AI Risks.” arXiv:2306.12001. Preprint, arXiv, October 9. https://doi.org/10.48550/arXiv.2306.12001.

Herd, Seth. 2026. *Motivated Reasoning, Confirmation Bias, and AI Risk Theory — LessWrong*. May 5. https://www.lesswrong.com/posts/QpgmEhBvJQxAfFMP2/motivated-reasoning-confirmation-bias-and-ai-risk-theory.

Hindriks, Frank, and Herman Veluwenkamp. 2023. “The Risks of Autonomous Machines: From Responsibility Gaps to Control Gaps.” *Synthese* 201 (1): 21. https://doi.org/10.1007/s11229-022-04001-5.

Hoes, Emma, and Fabrizio Gilardi. 2025. “Existential Risk Narratives about AI Do Not Distract from Its Immediate Harms.” *Proceedings of the National Academy of Sciences of the United States of America* 122 (16): e2419055122. https://doi.org/10.1073/pnas.2419055122.

Hubinger, Evan, Chris Merwijk, Vladimir Mikulik, Joar Skolese, and Scott Garrabrant. 2019. “Risks from Learned Optimization in Advanced Machine Learning Systems.” https://doi.org/10.48550/arXiv.1906.01820.

Irwin, Veronica. 2026. “Do Voters Care about Existential AI Risks? One Senate Candidate Thinks So.” Transformer, June 4. https://www.transformernews.ai/p/do-voters-care-about-existential-michigan-mallory-mcmorrow-senate.

Kaminski, Margot E. 2023. “Regulating the Risks of AI.” *Boston University Law Review* 5 (November): 1347–411. https://www.bu.edu/bulawreview/files/2023/11/KAMINSKI.pdf.

Kapoor, Sayash, Arvind Narayanan, Daniel Kokotajlo, Eli Lifland, and Thomas Larsen. 2025. “Common Ground between AI 2027 & AI as Normal Technology.” Substack newsletter. *Asterisk Magazine*, November 12. https://asteriskmag.substack.com/p/common-ground-between-ai-2027-and.

Klein, Ezra. 2023. “Ezra Klein on Existential Risk from AI and What DC Could Do about It.” *80,000 Hours*, July 24. https://80000hours.org/podcast/episodes/ezra-klein-ai-and-dc/.

Kojima, Takeshi, Yaonan Zhu, Yusuke Iwasawa, et al. 2025. “A Comprehensive Survey on Physical Risk Control in the Era of Foundation Model-Enabled Robotics.” arXiv:2505.12583. Preprint, arXiv, May 30. https://doi.org/10.48550/arXiv.2505.12583.

Kroth, Daniel, and Richard Mallah. 2024. *Mitigating Catastrophic AI Risks: Lessons from a Framework for Proactive Policy*. PPF Report. Public Security Policy. CARMA. https://carma.org/research-highlights/f/a-framework-for-proactive-policies-to-address-ai-catastrophes.

Krueger, David. 2026a. “Diary of a ‘Doomer’: 12+ Years Arguing about AI Risk (Part 1).” Substack newsletter. *The Real AI*, April 13. https://therealartificialintelligence.substack.com/p/diary-of-a-doomer-12-years-arguing.

Krueger, David. 2026b. “The AI X-Risk Lawsuit Waiting to Happen.” Substack newsletter. *The Real AI*, April 28. https://therealartificialintelligence.substack.com/p/the-ai-x-risk-lawsuit-waiting-to?publication_id=5193693&utm_campaign=email-post-title&r=o3aav&utm_medium=email.

Kulveit, Jan, Raymond Douglas, Nora Ammann, Deger Turan, David Krueger, and David Duvenaud. 2025. “Gradual Disempowerment: Systemic Existential Risks from Incremental AI Development.” https://doi.org/10.48550/arXiv.2501.16946.

Leiss, William, and Christine Chociolko. 1994. *Risk and Responsibility*. McGill-Queen’s University Press.

Leiss, William, and Richard Smith. 2027. *From Tool to Actor: AI and Catastrophic Risk*. McGill-Queen’s University Press.

Leiss, William, Michael Tyshenko, and Daniel Krewski. 2008. “Men Having Sex with Men Donor Deferral Risk Assessment.” *Transfusion Medicine Reviews* 22 (1): 35–57. https://doi.org/10.1016/j.tmrv.2007.09.002.

Lermen, Simon. 2026. “Automating AI Research Poses Novel Risks.” Preprint, MATS Research, June 2. https://storage.googleapis.com/papers-preprint-simonlermen/rsi_paper_preprint.pdf.

Li, Donglin, Mingrui Li, Zuoxu Wang, and Fan Li. 2026. “Toward Shared Situational Awareness in Human-AI Hybrid Intelligence: A Survey in High-Risk Aviation Environments.” *Reliability Engineering & System Safety* 274 (October): 112363. https://doi.org/10.1016/j.ress.2026.112363.

Li, Huashan, Hugo K. S. Lam, William Ho, and Andy C. L. Yeung. 2022. “The Impact of Chief Risk Officer Appointments on Firm Risk and Operational Efficiency.” *Journal of Operations Management* 68 (3): 241–69. https://doi.org/10.1002/joom.1175.

Luksic, Nicola. 2026. “AI Must Foster ‘maternal Instincts’ or We Risk Extinction, Warns Geoffrey Hinton.” *CBC Radio*, February 18. https://www.cbc.ca/radio/ideas/geoffrey-hinton-maternal-instincts-9.7094116.

MacCrimmon, Kenneth R., and Donald A. Wehrung. 1988. *Taking Risks: The Management of Uncertainty*. Simon and Schuster.

Makortoff, Kalyeena, and Kalyeena Makortoff Banking correspondent. 2026. “AI Boom Risks Widening Wealth Divide, Says BlackRock’s Larry Fink.” Technology. *The Guardian*, March 23. https://www.theguardian.com/technology/2026/mar/23/ai-boom-risks-widening-wealth-divide-blackrock-larry-fink.

Mamak, Kamil. 2025. “AGI Crimes? The Role of Criminal Law in Mitigating Existential Risks Posed by Artificial General Intelligence.” *AI & SOCIETY* 40 (4): 2691–701. https://doi.org/10.1007/s00146-024-02036-5.

METR. 2026. “Frontier Risk Report (February to March 2026).” *METR Blog*, May 19. https://metr.org/blog/2026-05-19-frontier-risk-report/.

Miller, James D. 2025. “Precedents for the Unprecedented: Historical Analogies for Thirteen Artificial Superintelligence Risks.” *SuperIntelligence* 2 (6). https://doi.org/10.70777/si.v2i6.16999.

Miotti, Andrea. 2025. “Taking Control: Policies to Address Extinction Risks from Advanced AI.” arXiv:2310.20563. Version 2. Preprint, arXiv, September 28. https://doi.org/10.48550/arXiv.2310.20563.

National Academies of Sciences, Engineering, and Medicine. 2015. *Potential Benefits and Risks of Gain-of-Function Research: Summary of a Workshop*. The National Academies Press. https://doi.org/10.17226/21665.

National Institute of Standards and Technology. 2023. “Artificial Intelligence Risk Management Framework (AI RMF 1.0).” NIST AI 100-1. U.S. Department of Commerce. https://doi.org/10.6028/NIST.AI.100-1.

NCSC (National Cyber Security Centre). 2023. “ChatGPT and Large Language Models: What’s the Risk?” https://www.ncsc.gov.uk/blog-post/chatgpt-and-large-language-models-whats-the-risk.

Nindler, Reinmar. 2019. “The United Nation’s Capability to Manage Existential Risks with a Focus on Artificial Intelligence.” *International Community Law Review* 21 (1): 5–34. https://doi.org/10.1163/18719732-12341388.

Noetel, Michael, Alexander K Saeri, Jess Graham, Michael Noetel*, Peter Slattery, Dennis Ah-king, Edla Aittokallio, Ibitola Akindehin, Abbas Al Mahdi, Elie Alhajjar, Rafael Andersson Lipcsey, Gary Ang, Catherine M, et al. 2026. “Prioritization of Risks from Artificial Intelligence.” *MIT Technology Review*, June 3.

Oak, and Alex Mallen. 2026. “AI Swarms Are Starting to Pose Indirect Takeover Risk.” Redwood Research Blog, August 12. https://blog.redwoodresearch.org/p/ai-swarms-are-starting-to-pose-indirect.

OECD. 2024. *Assessing Potential Future Artificial Intelligence Risks, Benefits and Policy Imperatives*. OECD Artificial Intelligence Papers No. 27. Vol. 27. OECD Artificial Intelligence Papers. https://doi.org/10.1787/3f4e3dfb-en.

Office of the Superintendent of Financial Institutions. 2024. “OSFI-FCAC Risk Report - AI Uses and Risks at Federally Regulated Financial Institutions.” October 16. https://www.osfi-bsif.gc.ca/en/about-osfi/reports-publications/osfi-fcac-risk-report-ai-uses-risks-federally-regulated-financial-institutions.

Olvera, Abi. 2026. “Tacit Knowledge: The Missing Factor in AI Bio Risk Assessments.” Blog. Second Thoughts, April 23. https://secondthoughts.ai/p/tacit-knowledge-the-missing-factor.

Ord, Toby. 2020a. “Existential Risks to Humanity.” *Human Development Report 2020* (Oxford). https://amirrorclear.net/files/existential-risks-to-humanity.pdf.

Ord, Toby. 2020b. *The Precipice: Existential Risk and the Future of Humanity*. Bloomsbury.

Page, Carly. 2026. “Frontier AI Safety Tests May Be Creating the Very Risks They’re Meant to Stop.” May 12. https://www.theregister.com/ai-ml/2026/05/12/frontier-ai-safety-tests-may-be-creating-the-very-risks-theyre-meant-to-stop/5238734.

Panch, Trishan, Jonathan Pearson-Stuttard, Felix Greaves, and Rifat Atun. 2019. “Artificial Intelligence: Opportunities and Risks for Public Health.” *The Lancet Digital Health* 1 (1): e13–14. https://doi.org/10.1016/S2589-7500(19)30002-0.

Papadatos, Henry, Jakub Krys, Malcolm Murray, and Renn Karageorgieva. 2026. “Quantitative AI Risk Assessment: A Starting Point.” *SaferAI*, May 27. https://www.safer-ai.org/quantitative-ai-risk-assessment-a-starting-point.

Parker, Andrew M., Forrest W. Crawford, Gerald L. Epstein, et al. 2026. *Principles for Communicating the Risks of Mirror Life*. https://www.rand.org/pubs/perspectives/PEA4619-1.html.

Perrigo, Billy. 2024. “Meta’s AI Chief Yann LeCun on AGI, Open-Source, and AI Risk.” TIME, February 13. https://time.com/6694432/yann-lecun-meta-ai-interview/.

Perrow, Charles. 1984. *Normal Accidents: Living with High-Risk Technologies*. Basic Books.

PKF Antares. 2026. “AI Governance Risks in Captive Insurance Decision-Making | Artificial Intelligence Insights | Professional Insights & Financial News | PKF Antares.” June 5. https://www.pkfantares.com/insights/artifical-intelligence/ai-prompt-bias-captive-insurance/?utm_source=mondaq&utm_medium=syndication&utm_content=sourceoriginal&utm_campaign=.

Quiroz-Gutierrez, Marco. 2026. “AI Godfather Warns Humanity Risks Extinction by Hyperintelligent Machines with Their Own ‘Preservation Goals’ within 10 Years.” Fortune, May 12. https://fortune.com/article/ai-godfather-warning-humanity-risks-extinction-hyperintelligent-machines/.

Raman, Deepika, Nada Madkour, Evan R. Murphy, Krystal Jackson, and Jessica Newman. 2025. “Intolerable Risk Threshold Recommendations for Artificial Intelligence.” arXiv:2503.05812. Preprint, arXiv, March 4. https://doi.org/10.48550/arXiv.2503.05812.

Robinson, Mary. 2023. “The Elders Urge Global Co-Operation to Manage Risks and Share Benefits of AI.” The Elders, May 31. https://theelders.org/news/elders-urge-global-co-operation-manage-risks-and-share-benefits-ai.

Roose, Kevin. 2023. “A.I. Poses ‘Risk of Extinction,’ Industry Leaders Warn.” Technology. *The New York Times*, May 30. https://www.nytimes.com/2023/05/30/technology/ai-threat-warning.html.

Russell, Stuart. 2026. “Experts Are Warning: Our AI Arms Race Is Putting Humanity at Risk.” Opinion. *The Guardian*, August 11. https://www.theguardian.com/commentisfree/2026/aug/11/openai-anthropic-google-deepmind-letter.

Sample, Ian. 2024. “`Unprecedented Risk’ to Life on Earth: Scientists Call for Halt on `Mirror Life’ Microbe Research.” *The Guardian*, December 12.

Scherer, Matthew U. 2015. “Regulating Artificial Intelligence Systems: Risks, Challenges, Competencies, and Strategies.” SSRN Scholarly Paper No. 2609777. Social Science Research Network, May 30. https://doi.org/10.2139/ssrn.2609777.

Sheehan, Matt, and Scott Singer. 2025. “How China Views AI Risks and What to Do About Them.” Carnegie Endowment for International Peace, October 16. https://carnegieendowment.org/research/2025/10/how-china-views-ai-risks-and-what-to-do-about-them.

Simkin, Barnaby, Nikki Pope, Leon Derczynski, and Christopher Parisien. 2025. “Frontier Ai Risk Assessment.” *Nvidia*, August.

Slattery, Peter, Alexander K. Saeri, Emily A. C. Grundy, et al. 2026. “The AI Risk Repository: A Meta-Review, Database, and Taxonomy of Risks from Artificial Intelligence.” *Patterns* 0 (0). https://doi.org/10.1016/j.patter.2026.101517.

Smith, Richard. 2026. “Claude Mythos | From Tool to Actor: Artificial Intelligence and Human Extinction Risk.” *From Tool to Actor*, April 8. https://fromtooltoactor.ca/blog/claude-mythos/.

Stanciuc, Ana-Maria. 2026. “UN Rights Chief Calls for International Red Lines on AI, Warning of Existential Risk.” The Next Web, September 7. https://thenextweb.com/news/un-rights-chief-ai-red-lines-existential-risk.

Standards Council of Canada. 2010. “Safety of Machinery — General Principles for Design — Risk Assessment and Risk Reduction.” SCC-CAN, October 19. https://scc-ccn.ca/standardsdb/standards/8147369.

Steinhardt, Jacob. 2023. “Intrinsic Drives and Extrinsic Misuse: Two Intertwined Risks of AI.” Bounded Regret, October 31. https://bounded-regret.ghost.io/intrinsic-drives-and-extrinsic-misuse-two-intertwined-risks-of-ai/.

Su, Hang, Jun Luo, Chang Liu, et al. 2025. “A Survey on Autonomy-Induced Security Risks in Large Model-Based Agents.” Version 1. Preprint, arXiv. https://doi.org/10.48550/ARXIV.2506.23844.

Supervisor, European Data Protection. 2025. “Guidance for Risk Management of Artificial Intelligence Systems.” https://www.edps.europa.eu/system/files/2025-11/2025-11-11_ai_risks_management_guidance_en.pdf.

Swoboda, Torben, Risto Uuk, Lode Lauwaert, et al. 2026. “Examining Popular Arguments against AI Existential Risk: A Philosophical Analysis.” *Ethics and Information Technology* 28 (1): 7. https://doi.org/10.1007/s10676-025-09881-y.

Tabassi, Elham. 2023. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1. National Institute of Standards and Technology (U.S.). https://doi.org/10.6028/NIST.AI.100-1.

Talmadge, Caitlin. 2017. “Would China Go Nuclear? Assessing the Risk of Chinese Nuclear Escalation in a Conventional War with the United States.” *International Security* 41 (4): 50–92. https://doi.org/10.1162/isec_a_00274.

The Deep View. 2026a. “Anthropic’s Growth May Outpace Risk Control.” The Deep View, May 1. https://archive.thedeepview.com/p/anthropic-s-growth-may-outpace-risk-control.

The Deep View. 2026b. “Why OpenAI’s Team Agents Raise New Risks.” The Deep View, April 15. https://archive.thedeepview.com/p/why-openai-s-team-agents-raise-new-risks.

Trippenbach, Philip, Isabella Scala, Jai Bhambra, and Rowan Emslie. 2025. “From Catastrophic to Concrete: Reframing AI Risk Communication for Public Mobilization.” arXiv:2511.06525. Preprint, arXiv, November 12. https://doi.org/10.48550/arXiv.2511.06525.

Vermeer, Michael J. D., Emily Lathrop, and Alvin Moon. 2025. *On the Extinction Risk from Artificial Intelligence*. RAND Corporation. https://www.rand.org/pubs/research_reports/RRA3034-1.html.

Wasil, Akash R., Joshua Clymer, David Krueger, Emily Dardaman, Simeon Campos, and Evan R. Murphy. 2024. “Affirmative Safety: An Approach to Risk Management for High-Risk AI.” arXiv:2406.15371. Preprint, arXiv, April 14. https://doi.org/10.48550/arXiv.2406.15371.

Wendehorst, Christiane. 2022. “Liability for Artificial Intelligence: The Need to Address Both Safety Risks and Fundamental Rights Risks.” In *The Cambridge Handbook of Responsible Artificial Intelligence*, 1st ed., edited by Silja Voeneky, Philipp Kellmeyer, Oliver Mueller, and Wolfram Burgard. Cambridge University Press. https://doi.org/10.1017/9781009207898.016.

*Wikipedia*. 2025. “Existential risk from artificial intelligence.” November 12. https://en.wikipedia.org/w/index.php?title=Existential_risk_from_artificial_intelligence&oldid=1321806854.

Wisakanto, Anna Katariina, Joe Rogero, Avyay M. Casheekar, and Richard Mallah. 2025. “Adapting Probabilistic Risk Assessment for AI.” arXiv:2504.18536. Preprint, arXiv, July 2. https://doi.org/10.48550/arXiv.2504.18536.

Woolf, Marie, and Sean Silcoff. 2026. “Canadian MPs Join U.K.-Based Campaign Warning of Extinction Risk Posed by Superintelligent AI.” *The Globe and Mail*, June 3. https://www.theglobeandmail.com/politics/article-canadian-mps-join-uk-based-campaign-warning-of-extinction-risk-posed/.

Yala, Adam, Peter G. Mikhael, Fredrik Strand, et al. 2022. “Multi-Institutional Validation of a Mammography-Based Breast Cancer Risk Model.” *Journal of Clinical Oncology* 40 (16): 1732–40. https://doi.org/10.1200/jco.21.01337.

Yudkowsky, Eliezer. 2008a. “Artificial Intelligence as a Positive and Negative Factor in Global Risk.” In *Global Catastrophic Risks*, by Eliezer Yudkowsky. Oxford University Press. https://doi.org/10.1093/oso/9780198570509.003.0021.

Yudkowsky, Eliezer. 2008b. “Cognitive Biases Potentially Affecting Judgment of Global Risks.” In *Global Catastrophic Risks*, edited by Nick Bostrom and Milan M. Ćirković. Oxford University Press. https://intelligence.org/files/CognitiveBiases.pdf.

Zhang, Yanxi, and Tiezhong Liu. 2023. “Risk Assessment Based on a STPA–FMEA Method: A Case Study of a Sweeping Robot.” *Risk Analysis* 43 (3): 590–604. https://doi.org/10.1111/risa.13927.</div>
