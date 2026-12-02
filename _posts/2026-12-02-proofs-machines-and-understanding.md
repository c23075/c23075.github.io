---
layout: post
title: "Proofs, Machines and Understanding: AI's Role in Mathematical Discovery"
date: 2026-12-02 12:00:00 +0800
updated: true
description: "AI already speeds up the parts of mathematical research that are search, checking and formalisation. It has found striking new objects, but has not yet shown it can create the new concepts, questions and understanding that other mathematicians take up."
tags: [AI, mathematics, review]
disclosure: "Written with Claude as a research and drafting assistant."
pdf: /assets/papers/proofs-machines-and-understanding.pdf
---

<details class="toc" id="contents" markdown="1">
<summary>Contents</summary>

* TOC
{:toc}

</details>

## Abstract

This review asks what AI changes in mathematical research. Most research recombines existing knowledge, and a smaller but significant part creates new objects, concepts, questions and frameworks that can reorganise a field for decades. That second part may need a conceptual leap that current agents cannot yet make; so far the evidence shows only that no agent has been seen to make one, not that none can. By late 2026, AI systems had sped up the first part: searching the literature, exploring many lines of attack, formalising proofs in Lean and finding errors. No AI result had yet been shown to create a new concept, question or framework that other mathematicians then take up and use. AI has found striking new objects, such as a counterexample to the Jacobian conjecture, but these are instances of existing concepts. The largest claims, including a proof of the Riemann hypothesis, are machine-checked but not yet understood by any person. The review sets out four signs of genuine novelty, how agent workflows are built, where they fail, principles for publishable AI-assisted work from question to publication, the rules institutions are writing, and what researchers, referees, departments, funders and labs should do. Fast-moving claims are stated as of 26 November 2026.

AI already speeds up the parts of mathematical research that are search, checking and formalisation. It has found striking new objects, but has not yet shown it can create the new concepts, questions and understanding that other mathematicians take up.

The question became pressing in 2026. OpenAI's October proof of the quasi-Riemann hypothesis was described by experts as a surprising synthesis of well-known ideas ([Quanta](https://quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019)). On 20 November, Anthropic's Levent Alpöge claimed a proof of the Riemann hypothesis for the zeta function and Dirichlet L-functions, made with Claude and released mainly as Lean code ([Al Jazeera](https://www.aljazeera.com/news/2026/11/21/riemann-hypothesis-has-the-worlds-most-famous-maths-problem-been-cracked); [Nature](https://www.nature.com/articles/d41586-026-03812-7)). Wider versions, such as the one for Dedekind zeta functions, remain open.

**A note on sources.** Many results here were announced by the companies that built the models: Anthropic, OpenAI, Google DeepMind, Harmonic and Math, Inc. Levent Alpöge, who claims the Riemann proof, works at Anthropic. Independent checks, such as the Lean community's certification, are noted where they exist, and the [Notable AI-assisted maths results](#appendix-notable-ai-assisted-maths-results) appendix tags each result by who checked it. Secondary reports are marked in Sources. This review was drafted with Claude, an Anthropic model, so claims about Claude deserve the same scrutiny as any developer's claim about its own product.

**What "AI" means here.** Machine-learning systems, chiefly large language models, used directly, as agents that plan and call tools, or trained specifically for formal proof, together with search systems driven by such models. Proof assistants such as Lean, classic automated theorem provers, SAT solvers and computer algebra are treated as tools these systems use, not as AI themselves; where a result relied only on such tools, the review says so.

## What mathematical research produces, and how

Most research builds on existing knowledge. Pólya's classic account of mathematical method tells the solver to look first for "a problem related to yours and solved before" and reuse its result or method ([Pólya, How to Solve It](https://legacy-www.math.harvard.edu/~knill/teaching/math22a2018/lit/PolyaHowToSolveIt.pdf)). In the natural sciences, Kuhn described most research as "normal science": puzzle-solving inside an accepted framework, with revolutionary change only occasional ([Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/archives/win2023/entries/thomas-kuhn/); [Synthese](https://link.springer.com/article/10.1007/s11229-024-04527-w)). His cases come from the natural sciences; whether the picture fits mathematics is taken up under Revolutions in mathematics, below. A smaller, decisive part creates new mathematics: new objects, concepts, questions and frameworks, as the examples below show. "New mathematics" in this review is a working definition chosen for it, not a standard term; the section What counts as new mathematics, below, sets out the definition and its alternatives. No large study measures this split for mathematics, but the small mathematics-specific measures that exist agree (below).

**What the numbers say.** Three small mathematics-specific measures and several science-wide citation studies point the same way:

- **About one paper in 20 defines something new.** In a blind sample of 113 recent arXiv mathematics papers, 6 (5.3%, 95% CI 2.5–11.1%) introduced a notable new definition. Applied to 719 of the 722 papers in OpenAI's October release, the same protocol found 2 (0.3%). AI models did the judging, with little human checking, so treat it as an estimate ([Holmes, Leiden](https://www.davidholmes.nl/odds-and-ends/openai-definitions/)).
- **Definitions are a small share of research text.** In one annotated research-mathematics dataset, 7.53% of sentences were definitions; the authors note that new results are more common than new concepts ([definition-extraction study](https://arxiv.org/abs/2406.13827)).
- **New subject areas appear slowly.** The 2020 revision of the Mathematics Subject Classification, after a decade, added 486 and retired 113 of its 6,006 finest classes, and added nine mid-level classes ([EMS Newsletter](https://ems.press/doi/pdf/10.4171/NEWS/115/2)). That is about 8% new fine-grained topics a decade, though some reflect relabelling rather than new mathematics.
- **Most work is conventional.** Across 17.9 million papers in all fields, only about 3% were unconventional overall (3.54% in the 1980s, 2.67% in the 1990s), meaning they drew mainly on unusual pairings of prior work. About 41% added a noticeable share of unusual pairings to an otherwise familiar base; the other 59% had few or none. Papers that combined a conventional base with some unusual pairings reached the top 5% of citations 9.11 times per 100, nearly double the 5% base rate, while papers low on both reached it 2.05 times per 100. These are pairings of cited journals, a stand-in for ideas, not counts of new concepts ([Uzzi et al.](https://www.kellogg.northwestern.edu/faculty/uzzi/htm/papers/Science-2013-Uzzi-468-72.pdf)).
- **Disruptive work is a shrinking share.** Across 45 million papers, the average "disruption" score fell by more than 90% between 1945 and 2010, in every field studied ([Park, Leahey and Funk](https://doi.org/10.1038/s41586-022-05543-x)). Critics traced part of the pattern to a plotting bug ([critique](https://arxiv.org/pdf/2402.14583)); the authors reply that the decline remains ([INSEAD](https://www.insead.edu/news/insead-led-research-team-refutes-criticism-landmark-finding-decline-disruptive-science)).
- **Novelty and disruption differ.** Across 41 million papers, novel combinations tended to consolidate fields rather than overturn them ([Innovation by Displacement](https://arxiv.org/pdf/2512.03723)).

The citation studies track citations, not new concepts, and pool all fields; mathematicians cite less and over longer timescales than most scientists. They support "most research is conventional and leaps are rare". The closest figure for mathematics itself is the definitions sample: roughly one recent paper in 20 introduces a notable new definition, the nearest available proxy for a new concept. New frameworks are rarer still, though no study counts them.

### Building on existing knowledge

Research that is not new mathematics (in this review's sense; see What counts as new mathematics) still produces many kinds of output. The largest is new theorems proved with existing tools, but there are others, and no standard list exists. Tao's list of kinds of good mathematics puts developing technique, applications, exposition, teaching and work on foundations alongside problem-solving ([Tao](https://arxiv.org/abs/math/0702396)). The list below combines those categories with common practice:

- **New theorems from existing tools:** answers to open questions, using concepts and methods that already exist. Probably most published papers are of this kind: about 19 in 20 introduce no notable new definition (above), though no study counts this category directly.
- **Computation and experiment:** large tables and databases of examples that suggest conjectures, such as the L-functions and modular forms database that Sutherland helps run ([interview](https://www.youtube.com/watch?v=DHNFtd0yfds)).
- **Sharper and wider results:** better bounds, and known theorems extended to new settings.
- **New proofs of known results:** simpler, more general or more explanatory routes to theorems already proved.
- **Applications:** known mathematics put to work on problems in physics, computer science, biology or other parts of mathematics.
- **Checking and correction:** refereeing, finding errors in published proofs, and formalising known proofs in Lean, as with Fermat's Last Theorem and the ternary Goldbach conjecture in 2026.
- **Synthesis:** surveys, textbooks and expositions that organise a field so others can use it.
- **Tools:** algorithms, software and formal libraries such as Mathlib.

The points below focus on proofs, because that is where AI's 2026 results sit.

- **The pieces often already exist.** The quasi-Riemann proof introduced no new concepts. It drew on tools that Alexander Dunn and Maksym Radziwiłł had built for a different problem ([Georgia Tech](https://math.gatech.edu/news/dunns-research-contributes-openais-proof-quasi-riemann-hypothesis)). Mathematicians had expected the problem to need something new.
- **Knowledge is a bottleneck.** The literature is too large for any one person. A problem can stay stuck because no one holds all the relevant pieces: of 13 Erdős problems Gemini addressed, 8 had already been solved in papers the database did not know about ([Feng et al.](https://arxiv.org/abs/2601.22401)).
- **"Unsolved" often means "unfound".** In October 2025, GPT-5 was said to have solved 10 open Erdős problems. The database's maintainer said "open" only meant he knew of no solution, and GPT-5 had found existing papers ([Futurism via Yahoo](https://www.yahoo.com/news/articles/openai-researcher-forced-delete-embarrassing-110500126.html)).
- **The same result can be reached many ways.** The prime number theorem was proved with complex analysis in 1896, then without it by Erdős and Selberg in 1949. Ian Stewart showed a specific quintic is unsolvable without the Galois correspondence ([Stewart](https://www.cs.umd.edu/~gasarch/galios.pdf)), and reverse mathematics studies the minimum axioms a theorem needs.
- **Search is the hard part.** Calling a proof "just" a recombination is like calling a novel "just" rearranged letters. The space of possible proofs is astronomically large. Complexity theory suggests there is no general shortcut for finding proofs ([Clay Mathematics Institute](https://www.claymath.org/wp-content/uploads/2022/06/pvsnp.pdf)); Creativity as search, below, sets out what that does and does not imply. The skill is knowing where to look.

### Creating new mathematics

**What counts as new mathematics.** There is no agreed definition. Philosophers of mathematical practice still treat what counts as progress in mathematics as an open question ([Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/mathematical-practice/)), and AI researchers use tests that disagree. "Not already in Mathlib" counts trivial theorems as new ([AViD](https://arxiv.org/pdf/2608.14669)), while another study counts any solution with a different method as novel ([LLM creativity study](https://arxiv.org/pdf/2410.18336)). Philosophers of mathematical practice describe change in mathematics in its own terms: Lakatos as concepts refined through proofs and counterexamples (Proofs and Refutations, 1976; [IEP](https://iep.utm.edu/math-practice/)), and Kitcher as change in a community's language, accepted statements and reasonings, important questions and views about mathematics (The Nature of Mathematical Knowledge, 1983). Kitcher's list is the closest published match to the definition that follows. This review therefore chooses its own working definition, which other writers may draw differently: new mathematics adds to a field's vocabulary or agenda, not only to its list of theorems. It comes in four kinds, roughly from smallest to largest:

- **A new object or construction:** a specific thing that did not exist before, such as a counterexample or a faster way to multiply matrices. Usually an instance of concepts that already exist.
- **A new concept:** a new kind of thing, defined, named and reusable, such as a group, a scheme or a sheaf. It changes what mathematicians can say. Education researchers call this theory building: recognising, articulating and naming a mathematical structure ([Bass, via Assumption Digging](https://arxiv.org/pdf/2106.01419)).
- **A new question:** a conjecture or problem that sets an agenda, as Riemann's hypothesis and Langlands's conjectures did.
- **A new framework:** a connected body of concepts and methods that reorganises a field, as Grothendieck's algebraic geometry did. Galois's own papers introduced a concept, the group of an equation; group theory became a framework later, when Jordan's 1870 Traité developed it systematically ([MacTutor](https://mathshistory.st-andrews.ac.uk/DSB/Jordan.pdf)) and Klein's 1872 Erlangen programme classified geometries by their groups of transformations ([Klein](https://arxiv.org/abs/0807.3161)). Kolmogorov's 1933 axioms did the same for probability, recasting it in measure theory ([Shafer and Vovk](https://arxiv.org/abs/1802.06071)). Frameworks are usually built by many people over decades.

Proving a hard theorem with existing tools is not new mathematics in this sense, however difficult. Gowers separates two orientations: theory-builders, for whom the point of solving problems is to understand mathematics better, and problem-solvers, for whom the point of understanding mathematics is to solve problems. He argues mathematics needs both, and notes that Erdős, who left an enormous number of problems, is not associated with building theory to the same extent ([The Two Cultures of Mathematics](https://www.dpmms.cam.ac.uk/~wtg10/2cultures.pdf)). The two orientations are not the line between new and old mathematics, because new concepts often arise while solving a problem: Grothendieck and Artin built étale cohomology to attack the Weil conjectures, and Deligne used it to finish the proof in 1974 ([history of the Weil conjectures](https://arxiv.org/abs/1509.00797)). The examples below show why the larger kinds matter.

1. **Some answers need objects that did not exist yet.** Abel proved in 1824 that the general quintic has no formula in radicals ([Rice, Mathematics Today](https://cdn.ima.org.uk/wp/wp-content/uploads/2025/02/Abel-Answers-by-A.-Rice.pdf)). Galois asked which equations can be solved by radicals, and why. He answered by inventing the group of an equation, the seed of group theory, not by combining existing tools ([MacTutor](https://mathshistory.st-andrews.ac.uk/Projects/Brunk/chapter-3/)). Cantor's sizes of infinity ([MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Cantor/)) and Grothendieck's schemes ([Nature](https://www.nature.com/articles/517272a)) are the same kind of leap. New objects are not always logically necessary, as the alternative proofs above show, but they make proofs findable and turn one answer into a tool: Galois theory settles solvability for every polynomial, not just the quintic. Abel's proof settled whether; Galois's explained which and why, and the explanation is what became a tool.
2. **No fixed toolbox is ever enough.** Gödel showed that any consistent formal system rich enough for arithmetic has true statements it cannot prove ([Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/goedel-incompleteness/)). Sometimes the foundations must be extended, and choosing the right extension is judgment, not search.
3. **The deepest contributions are questions.** Langlands did not prove his programme; he conjectured it in a 1967 letter to André Weil ([IAS](https://www.ias.edu/ideas/2007/langlands-mathematics)), and that guess has organised nearly 60 years of research. Riemann's hypothesis was a guess too. Deciding what is worth asking draws on values and taste. In September 2026 Tao warned that AI is using up the supply of fruitful open problems faster than mathematicians can find new ones. He proposed marking some problems "analysis-required", so that a bare answer counts for little unless its reasoning sheds light on nearby problems ([Decrypt](https://decrypt.co/377818/ai-math-best-problems-terence-tao), reporting his Mathstodon posts).
4. **The goal is understanding.** William Thurston argued that mathematicians build human understanding, not just certified truths ([On Proof and Progress in Mathematics](https://arxiv.org/abs/math/9404236), 1994). A proof that is correct but explains nothing is a thin contribution.

### Where the line blurs

New concepts are often recombination at a finer grain. Galois built on Lagrange's earlier work on permutations of roots ([MacTutor](https://mathshistory.st-andrews.ac.uk/Projects/Brunk/chapter-2)). Riemann brought complex analysis to the primes, but complex analysis already existed; the leap was the import. The line between a "new idea" and a "clever remix" is partly a matter of scale, and some great inventions may be remixes no one saw coming.

**Three kinds of creativity.** The philosopher Margaret Boden separates three kinds. Combinational creativity makes unfamiliar combinations of familiar ideas. Exploratory creativity searches a known space of ideas to find what is there. Transformational creativity changes the rules that define the space, so that ideas become possible that could not be formed before (Boden, *The Creative Mind*, 2004; summarised in [On Creativity and Open-Endedness](https://arxiv.org/pdf/2405.18016)). Riemann's import of complex analysis is combinational; most hard theorems proved with existing tools are exploratory; Galois's groups and Grothendieck's schemes are transformational. The 2026 evidence below shows agents doing the first two at scale. Whether they can do the third is the open question in this section.

**Creativity as search.** Computational complexity offers one lens on this. The P versus NP question asks whether every problem whose solutions are quick to check is also quick to solve. Here "quick" means in polynomial time: the work grows like a fixed power of the input size, not exponentially. In a 1956 letter to von Neumann, Gödel asked how fast a machine could find proofs, and noted that a fast enough one would replace much of a mathematician's work on yes-or-no questions ([Aaronson](https://arxiv.org/abs/1108.1791)). On this view an intellectual leap is a solution that is easy to check but very hard to find. An algebraic analogue, Valiant's VP versus VNP, became an AI result in November 2026, when Anthropic and OpenAI each posted a Lean-checked proof that VP ≠ VNP within hours of each other. By 26 November no mathematician had checked either, and neither settles P versus NP ([Maths Spelled Out](https://www.matweb.cz/en/two-ai-labs-claim-to-have-proved-that-vp-is-not-vnp/); [DataCamp](https://www.datacamp.com/blog/claude-claims-proof-of-valiants-conjecture-vp-vs-vnp), both secondary).

Modelled as search, creativity means looking through a vast space of candidates for one that passes a test. The test must run in polynomial time, and candidate length must be polynomially bounded. If P ≠ NP, no polynomial-time method can, for every such search, find a passing candidate or establish that none exists. Being able to judge an answer would not, in general, give an efficient way to find one. How far this reaches depends on the kind of mathematical work:

| Activity | What P ≠ NP would tell us |
| --- | --- |
| Proving a precisely stated theorem | The closest fit, since checking a formal proof is quick. With a polynomial limit on proof length, there would be no efficient general method for finding proofs or ruling them out. |
| Finding an object, such as a counterexample | It applies when candidates are reasonably short and quick to check. It does not show that any particular object is hard to find. |
| Inventing a concept | Little directly. There is usually no quick test, fixed in advance, for a fruitful definition. |
| Posing a question or building a framework | Little directly. Their value depends on what they open up or reorganise. |

In Boden's terms, above, search maps most naturally onto exploratory creativity, and can include combining known ideas. The hard case is transformational creativity, which changes the space itself. It could be described as search in a larger space, but that account would have to say what the space and the test are, and P ≠ NP does not. A new concept can also make search easier. As argued under Creating new mathematics, above, objects such as Galois's groups can make proofs findable and turn one answer into a tool, even when they are not logically necessary. P ≠ NP does not rule out such advances within particular areas.

**What this implies for AI.** Treating discovery as search in this way leads to three modest claims. First, proving precisely stated theorems is where AI should gain most, because each candidate proof can be checked mechanically and Lean makes that check cheap; inventing concepts and posing questions, which have no such check, should gain least. Second, P ≠ NP, if true, limits people and machines alike: it says there is no guaranteed fast method for every case, not who searches better. Third, the search view does not explain how mathematicians judge which paths are worth searching. It is a way of framing the question, not an argument that settles it.

**Why checking matters in practice.** The case that AI can be strong at proving rests on evidence, not on complexity theory. A cheap, reliable checker means failed attempts cost little to discard, and checked proofs can serve as a training signal: AlphaProof learned to prove in Lean by reinforcement learning ([Hubert et al., Nature, 2025](https://research.google/pubs/olympiad-level-formal-mathematical-reasoning-with-reinforcement-learning/)), and its successor proved open Erdős problems and OEIS conjectures with every proof checked in Lean ([AlphaProof Nexus](https://arxiv.org/abs/2605.22763)). The 2026 record points the same way, but it also shows the limits: under fixed budgets, success rates on open problems remain low (see How often AI succeeds), and a checked proof of the wrong statement is still a failure (see Machine checks).

Even a proof that P ≠ NP would not settle whether transformational creativity is beyond machines:

- **It is a worst-case result.** It concerns whole families of problems. It would not show that most searches, or any particular theorem's proof, are hard.
- **It does not require brute force.** Methods far better than trying every candidate could still exist.
- **It does not say how good searchers succeed.** Intuition, analogy, learned heuristics and past examples can guide some searches well without working on all of them, for people and machines alike.
- **It does not show that machines cannot replace mathematicians.** Aaronson calls that reading a common misunderstanding ([Aaronson, poll responses](https://scottaaronson.blog/?p=690)).

Proving can often be modelled as search. Deciding what is worth defining or asking is not captured by that model as it stands. That is a limit of the model, not proof that machines cannot do it.

**Is new mathematics beyond current agents?** A common claim is that creating new concepts needs an intellectual leap current agents cannot make. The evidence supports a weaker claim: no agent has yet been shown to make one.

- **Evidence that agents fall short.** Gemini, run on 700 open Erdős problems, addressed only 13, and only five of those looked new ([Feng et al.](https://arxiv.org/abs/2601.22401)). Terence Tao told the 2026 International Congress of Mathematicians that AI's success rests on mature theories and textbooks built by people ([Simons Foundation](https://www.simonsfoundation.org/?p=42971)). Sutherland describes Alpöge's Riemann proof as mostly assembling 50 years of number theory ([interview](https://www.youtube.com/watch?v=DHNFtd0yfds)).
- **Evidence that they may not.** In July 2026 Alpöge, working with Claude Fable 5, found a short counterexample showing the 87-year-old Jacobian conjecture fails in every dimension above two ([The Conversation, via ScienceDaily](https://sciencedaily.com/releases/2026/08/260804034634.htm)). Told of it, ChatGPT then built counterexamples to the related Gaussian moments conjecture with no further human help ([arXiv](https://arxiv.org/pdf/2607.18186)). That is a new object, and others took it up within days, though it is not a new concept. Why its coefficients work is still unexplained ([UTEP technical report](https://www.cs.utep.edu/vladik/2026/tr26-36.pdf)).
- **Why it cannot be settled yet.** The four signs below take years to show, so an absence of new concepts in 2026 says little about what agents can do. This review treats the claim as an open question, not a known limit.

### How to tell when something is new

A new concept cannot be confirmed on the day it appears. This review proposes four signs that separate it from a clever recombination; each takes years to show. The signs also describe how the field takes a new idea into its working understanding. Referees check that a result is correct, but acceptance comes later and from many people: others adopt the idea, use it beyond its first problem, ask new questions with it, and rewrite textbooks and classifications around it. The four signs are this review's own synthesis, not a standard test. They draw on [Tao's essay on good mathematics](https://arxiv.org/abs/math/0702396), which lists over a dozen kinds of quality, so a real advance can miss one of these signs.

1. **Adoption.** Other mathematicians define the new object and use it in their own work.
2. **Reach.** It settles problems beyond the one it was built for. Galois theory was built to decide which polynomial equations can be solved by radicals. The [field theory around it](https://www.math.ucdavis.edu/~efuchs/250A/250Aconstructions.pdf) now also shows why no ruler-and-compass construction can double the cube or trisect every angle. [Wantzel first proved those in 1837](https://www.math.wm.edu/~vinroot/Wantzel.pdf), with simpler field arguments.
3. **New questions.** It opens conjectures that people go on to pursue. Langlands's 1967 letter to Weil circulated widely as a typed copy, and mathematicians have worked on its conjectures for decades ([IAS](https://www.ias.edu/ideas/2007/langlands-mathematics); [Mueller, 2018](https://www.ams.org/journals/bull/2018-55-04/S0273-0979-2018-01609-1)).
4. **Reorganisation.** It changes how a field is classified, taught or written up in textbooks. The 2020 revision of the Mathematics Subject Classification, for example, added nine new subject classes, including 18N for higher categories ([MSC2020](https://msc2020.org/)).

**Revolutions in mathematics.** Kuhn's account of scientific revolutions comes from the natural sciences, where a new theory displaces the old one. Whether mathematics has revolutions is disputed. Michael Crowe argued in 1975 that it does not, because mathematical knowledge accumulates. Joseph Dauben argued that it does, but that the old order persists in a changed or expanded context, as with Cantor's transfinite sets; Donald Gillies collected the debate in *Revolutions in Mathematics* (1992) ([Redefining Revolutions](https://arxiv.org/pdf/1810.07038)). Crowe later called the question partly a matter of definition ([Aberdein](https://arxiv.org/pdf/2210.16488)). Read this way, a revolution in mathematics looks like the fourth sign, a reorganisation, rather than an overthrow.

**Applying the test to 2026.** Experts describe the quasi-Riemann proof as a synthesis of well-known ideas, not a new concept ([Quanta](https://quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019)). AlphaEvolve found new objects, such as a way to multiply 4×4 complex matrices with 48 multiplications ([AlphaEvolve](https://arxiv.org/abs/2506.13131)), but these are new instances, not new concepts. One Oxford group turns working ideas into reusable skills for later problems ([seminar abstract](https://www.maths.ox.ac.uk/node/86369)), an early form of reach within a single group. One early sign of adoption: within weeks, other mathematicians extended OpenAI's quasi-Riemann proof to all Dedekind zeta functions, by Sutherland's account, though that spreads a technique, not a new concept ([interview](https://www.youtube.com/watch?v=DHNFtd0yfds)). Whether Alpöge's proof passes any of the four signs cannot be known until people understand it.

## Where AI improves the research process

In 2026 AI moved from competition problems to open research problems. The bottleneck has shifted from finding proofs to checking and understanding them, a shift Terence Tao described at the 2026 International Congress of Mathematicians ([summary](https://dev.to/breachprotocol/terence-tao-says-the-bottleneck-in-ai-assisted-mathematics-is-understanding-not-proofs-2lfa)). Twenty-four results, from AlphaProof in 2024 to the Riemann proof, are listed newest first with how each was checked and a verdict on its status, as of 26 November 2026, in Notable AI-assisted maths results.

### How often AI succeeds

Announced results are a numerator without a denominator. The FrontierMath Erdős authors, drawing on Terence Tao's 2026 International Congress of Mathematicians lecture, call this reporting bias: "successes are announced and failures are not" ([Adamczewski and Bloom](https://arxiv.org/pdf/2609.25050)). The few systematic tests give a sense of the denominator.

| Test | What it measures | Result |
| --- | --- | --- |
| Gemini on Erdős problems, January 2026 | 700 problems marked open in Bloom's database | Addressed 13, of which 5 looked new ([Feng et al.](https://arxiv.org/abs/2601.22401)) |
| First Proof, second batch, June 2026 | Ten research lemmas solved by humans but unpublished, refereed blind; only OpenAI and three academic groups accepted the protocol | The best system got six or seven essentially right ([Scientific American](https://www.scientificamerican.com/article/ai-gets-a-c-on-its-hardest-math-test-yet/)). Systems did best where a problem resembled published work, and sometimes found arguments different from the human ones ([First Proof](https://arxiv.org/html/2606.18119)) |
| FrontierMath Tier 4, Epoch AI | Research-level problems with checkable answers; OpenAI funded the benchmark and has exclusive access to part of it ([Epoch AI](https://epoch.ai/benchmarks/frontiermath-tier-4/)) | Best models solved about 5% at launch in July 2025; by late 2026 every problem had been solved by some model at least once ([Crypto Briefing](https://cryptobriefing.com/epoch-frontiermath-major-advance-gpt6-astra/), secondary) |
| FrontierMath Erdős, Epoch AI with Thomas Bloom, from September 2026 | 68 significant open Erdős problems stated in Lean; one attempt per model, with $300 and 72 hours | In official runs the best model solved 3. By 29 October, 17 of the 68 had been solved by any route, every listed solution with AI involved ([Epoch AI](https://epoch.ai/benchmarks/frontiermath-erdos)) |
| AlphaProof Nexus, Google DeepMind, published in Science in October 2026 | 353 open Erdős problems and 492 open conjectures from the OEIS, with proofs checked in Lean | Solved 9 of the Erdős problems at a few hundred dollars each and proved 44 of the OEIS conjectures; a basic agent that alternates model output with Lean checks matched the Erdős results, at higher cost on the hardest ([AlphaProof Nexus](https://arxiv.org/abs/2605.22763)) |
| OpenAI's October release | 722 AI-generated manuscripts | At least 3 withdrawn and 12 corrected ([Visser](https://arxiv.org/pdf/2610.20058)); 38 of roughly 290 Lean files do not state the paper's main theorem ([AI Weekly](https://aiweekly.co/editors-blog/found-first-lean-expert-38-of-openai-s-290-lean-theorem-files-don-t-state-the), secondary) |

Read together: tests with checkable answers are saturating fast; open problems still yield to a small share of attempts under fixed budgets; and in refereed tests on problems humans had already solved, the best systems get roughly two in three right.

### How mathematicians use AI day to day

The headline results above are rare events. Most use is routine, and it is growing fast.

- **Disclosed use has risen sharply.** The share of arXiv mathematics preprints acknowledging AI rose from 4% in April 2026 to 25% in August; 6% credited AI with a substantial research contribution ([Epoch AI](https://epoch.ai/data-insights/math-preprints-disclosed-ai-use)). A separate study of all 32,944 arXiv mathematics submissions from March to August found substantive use rising from 1.4% to 14.1% ([Gold Rush in AI4Math](https://arxiv.org/pdf/2608.24961)).
- **Writing and code dominate; proofs lead the substantive uses.** In that study, language and formatting was the most common use and code and computation came next; among substantive uses, proof construction was the largest, ahead of formalisation and problem formulation. Combinatorics had the most substantive-use papers, while numerical analysis and PDEs, despite heavy use, had low substantive rates. Which providers and countries account for this use is covered under Who does the work ([Gold Rush in AI4Math](https://arxiv.org/pdf/2608.24961)).
- **These figures undercount.** Both studies rely on what authors choose to disclose, and the second used a language model to classify disclosures, with manual checking still under way ([Gold Rush in AI4Math](https://arxiv.org/pdf/2608.24961)). One mathematician argues that disclosure currently brings little reward and some risk, so many leave it out ([Wick](https://www.math.wustl.edu/wp/wick/index.php/2026/07/08/the-disclosure-tax-why-mathematicians-are-quietly-avoiding-we-used-ai/)).
- **What working mathematicians report.** Aaron Pixton finds most of the value in technical help, such as writing code to explore examples faster ([Pixton](https://public.websites.umich.edu/~pixton/llms_in_math_2026.pdf)). Pavel Etingof's guide for students makes one rule central: keep abreast of the mathematics in anything you discuss with AI ([Etingof](https://math.mit.edu/~etingof/aiuse.pdf)).
- **Early-career researchers are uneasy.** In a survey of 268 graduate students and postdocs at nearly 60 institutions, 69.9% said their chance of staying in academic mathematics had fallen over the previous couple of months, and 62% of those who pay for AI subscriptions pay out of their own pocket. Strain on refereeing and unequal access to computing were shared concerns ([Brandenberger, Mularczyk and Woodruff](https://arxiv.org/pdf/2610.40584)).
- **A positive vision.** Daniel Litt argues that the profession should centre human understanding rather than protect institutions built around producing theorems: award PhDs mainly on a rigorous oral defence, weigh talks and discussion more heavily in hiring, and welcome new results whatever their source while making sure people come to understand them ([Litt](https://www.daniellitt.com/blog/2026/9/13/a-beginning-for-mathematics/)).

### Who does the work

The largest results in this review come from a few frontier labs, OpenAI and Google DeepMind above all, using internal models and computing that no academic group can match. Everyday use is spread far wider but runs on the same few providers. Of 3,575 arXiv mathematics papers confirmed to use AI, 60% name OpenAI, 22% Anthropic, 9% Google and 2% DeepSeek, and the authors conclude that use is concentrated among a small number of providers ([Gold Rush in AI4Math](https://arxiv.org/pdf/2608.24961)). Geography is more varied: by author weight, the US and China each account for about a third of that use, and the University of Science and Technology of China ranks second among institutions (same source). Several groups outside the American labs build their own systems:

- **ByteDance's Seed-Prover**, a Lean prover, produced proofs for five IMO 2025 problems after an extended search ([ByteDance Seed](https://seed.bytedance.com/en/blog/bytedance-seed-prover-achieves-silver-medal-score-in-imo-2025)); its successor proved 11 of the 12 Putnam 2025 problems in Lean within 9 hours, though unlike DeepSeek's and Numina's models its weights are not public ([Lean Zulip](https://leanprover-community.github.io/archive/stream/219941-Machine-Learning-for-Theorem-Proving/topic/Anthropic.20in.20IMO.2FPutnam.2FPutnamBench.2FErdos.20.3F.html); [Seed-Prover 1.5](https://arxiv.org/abs/2512.17260)).
- **DeepSeekMath-V2**, released with open weights under the Apache 2.0 licence, trains a verifier to grade proofs and rewards the generator for finding gaps in its own work; DeepSeek reports gold-level scores on IMO 2025 and 118 of 120 on Putnam 2024 with scaled-up computing ([DeepSeek](https://arxiv.org/abs/2511.22570)). Open weights matter for access: anyone with the hardware can run and inspect it.
- **Kimina-Prover**, from Moonshot AI and the non-profit Project Numina, released its Lean prover's model weights publicly ([Kimina-Prover](https://huggingface.co/blog/AI-MO/kimina-prover)). Numina's open-source Numina-Prover reports 78% on seven research-level problems graded by senior mathematicians, against 61% for the strongest frontier model prompted directly ([Yang et al.](https://neurips.cc/virtual/2026/168437)).
- **Peking University.** A team led by Dong Bin reports that its system settled a 2014 algebra conjecture of Dan Anderson in about 80 hours with almost no human input ([Peking University](https://newsen.pku.edu.cn/PKUmedia/15474.html)). The system pairs two agents. Rethlas reasons in natural language and searched tens of millions of mathematical statements with the team's Matlas tool, finding a seemingly unrelated result on completions of integral domains from which it built a counterexample; Archon turned the proof into about 19,000 lines of Lean 4, finding and repairing a hidden gap in the initial plan on the way ([Science and Technology Daily](https://www.stdaily.com/web/gdxw/2026-04/06/content_498203.html), in Chinese). The team's LeanSearch tool, which finds Lean theorems from plain-language descriptions, is widely used in the Lean community ([Xinhua](https://www.news.cn/tech/20260407/ed830b72512f4c609ec90b6825b01e14/c.html), in Chinese).
- **Tsinghua University.** A team started at Yau's urging, with Damiano Testa of Warwick, built FormaTheoria to formalise the classification of finite simple groups, a proof spread over nearly 20,000 pages. It works from the original papers, keeps a map of the proof, records failed paths so they are not retried, and leaves the choice of problems and key judgements to humans. By August 2026 it had formalised four key theorems in more than 994,000 lines of Lean ([Science and Technology Daily](https://www.stdaily.com/web/gdxw/2026-09/03/content_574652.html), in Chinese).
- **Chinese mathematicians' response.** Mathematicians linked to the International Congress of Chinese Mathematicians have posed problem sets explicitly to test AI ([Meng et al.](https://arxiv.org/abs/2602.13695)). Shing-Tung Yau leads an alliance of eight institutions and about 1,000 mathematicians, launched at Tsinghua on 11 October 2026. It shares model-training resources, a formal mathematics library and computing, and plans AI labs in Beijing, Shanghai, Nanjing, Shenzhen and Hong Kong ([Tsinghua](https://www.tsinghua.edu.cn/info/1182/128684.htm), in Chinese). Yau says Chinese models trail because foreign labs have gathered leading scholars while Chinese universities work separately ([Tsinghua](https://www.tsinghua.edu.cn/info/1182/128741.htm), in Chinese). In a People's Daily article in November he wrote that current AI cannot yet provide disruptive leaps of thought, and that the judgement of what is worth asking, tied to human emotion, intuition and curiosity, will never be replaced by machines ([Yau, People's Daily](https://www.peopleapp.com/column/30053576415-500007789696), in Chinese). At the launch Xi Nanhua, president of the Chinese Mathematical Society, was reported as saying that companies releasing results without peer verification clash with the field's norms ([Beijing Daily](https://www.ncsti.gov.cn/kjdt/xwjj/202610/t20261012_258095.html), in Chinese). He will edit a *Journal of AI-Assisted Mathematics*, due to start publishing in 2027, whose authors must explain AI's role and how they verified its claims ([The Star](https://www.thestar.com.my/tech/tech-news/2026/11/04/as-ai-solves-maths-puzzles-faster-than-humans-mathematicians-face-uncertain-future)).
- **Open is not the same as independent.** Numina's Lean agent, released as open source, is built on Claude Code with Claude Opus 4.5 as its base model; with it, the agent solved all 12 Putnam 2025 problems ([Liu et al.](https://arxiv.org/abs/2601.14027)). Open code around a commercial model still depends on that model's provider for access, price and continued availability.

### What AI adds

These are the main gains reported so far; the list is not exhaustive. The agent workflow section below shows how they combine in practice.

- **Breadth.** A model can read across every subfield and test combinations at a scale no human can. It is not doing anything mathematicians could not do; it does it with far more of the library in view.
- **Persistence.** In the August zeta result, a non-mathematician asked Claude to "take a real stab" and mostly said "keep going". Claude's first 650 ideas failed. On a second attempt it coordinated about 60 subagents over a day and a half, searched 54 arXiv papers for prior results, and recommended that a number theorist check it ([Anthropic](https://www.anthropic.com/news/riemann-zeta)).
- **Fast formalisation.** Translating proofs into Lean so a machine checks every step has become fast. An agent swarm formalised Fermat's Last Theorem in 11 days in September, and in November Anthropic said the same job could be done in 30 hours ([Quanta](https://www.quantamagazine.org/update/169054/)).
- **Constructions and counterexamples.** Search can turn up objects nobody had found, such as AlphaEvolve's way to multiply 4×4 complex matrices with 48 multiplications and the Jacobian counterexample, both of which can be checked directly (see [Notable AI-assisted maths results](#appendix-notable-ai-assisted-maths-results)).
- **Patterns that suggest conjectures.** Machine learning trained on large sets of examples pointed mathematicians to relationships in knot theory and representation theory, which they then proved or pursued ([Davies et al., Nature, 2021](https://doi.org/10.1038/s41586-021-04086-x)). A critic argues the model's role in the knot result was small and that ordinary statistics might have done ([Davis](https://arxiv.org/abs/2112.04324)).
- **Error-finding.** Reviewers using AI models found problems in Masullo's human proof within hours ([Effortless Math](https://www.effortlessmath.com/blog/riemann-hypothesis-two-proofs/)).
- **Proofs as experiments.** Sutherland compares a cheap formal proof to a particle collider: ask whether a statement is true, get a checked answer, then study the proof as data by shrinking it, taking it apart and linking it to other results ([interview](https://www.youtube.com/watch?v=DHNFtd0yfds)).

### How agent workflows in mathematics research are structured

Published accounts of how these systems work are few and uneven. Seven cases from frontier labs show the range. Most use an orchestrator-worker pattern: a lead agent splits the problem and hands pieces to many smaller agents.

| Case | Structure | How results were checked | Human role |
| --- | --- | --- | --- |
| Claude, zeta zeros, Aug 2026 | About 60 subagents over a day and a half, after 650 failed ideas; searched 54 arXiv papers for prior work ([Anthropic](https://www.anthropic.com/news/riemann-zeta)) | Lean; two outside number theorists | A non-mathematician who mostly said "keep going" |
| Anthropic, Fermat formalisation, Sep 2026 | A swarm of agents over 11 days, about 13 million lines of Lean ([Quanta](https://www.quantamagazine.org/update/169054/)) | Lean | Not described |
| OpenAI, Navier–Stokes, Sep 2026 | About 10,000 agents over 88 hours ([survey](https://arxiv.org/pdf/2609.35719)) | Lean repository; disputed | Not described |
| AlphaEvolve, 2025 | An evolutionary loop: a model proposes programs, automated evaluators score them, the best are varied again ([Novikov et al.](https://arxiv.org/abs/2506.13131)) | Automated evaluators | Set the problems and evaluators |
| Gemini on Erdős problems, Jan 2026 | A model attempted 700 open problems ([Feng et al.](https://arxiv.org/abs/2601.22401)) | Human experts checked correctness and novelty | Verification at the end |
| Google DeepMind AI co-mathematician, May 2026 | A coordinator agent hands literature search, computation and proof attempts to parallel sub-agents; failed attempts are logged and kept ([Zheng et al.](https://arxiv.org/abs/2605.06651)) | Reviewer agents must approve a report before it is final; rejected reports are still shown to the mathematician | Marc Lackenby read a proof the reviewers had rejected, saw a new strategy in it and closed the gap himself ([DataCamp](https://www.datacamp.com/blog/google-ai-co-mathematician)) |
| OpenAI Astra, Aug 2026 | An unreleased model run on ten problems open for at least a decade, for about $2,000 in tokens; the agent structure is not described ([OpenAI](https://openai.com/index/ten-advances-in-mathematics/)) | Lean for all ten results; outside experts disputed the novelty of some | Humans wrote up the papers ([eWeek](https://www.eweek.com/news/openai-astra-ai-math-results/)) |

**Outside the frontier labs.** Researchers without lab-scale computing work on a smaller scale, with one to three commercial models, standard mathematics software and Lean, and humans do much more of the steering.

| Case | Resources | How it worked | How results were checked |
| --- | --- | --- | --- |
| Equational Theories Project, Terence Tao and volunteers, 2024–25 | Open online collaboration | Brute-force search over small examples, then automated theorem provers such as Vampire, plus human proofs, mostly classic automated reasoning rather than machine learning; settled all 22,028,942 implications between 4,694 laws ([ETP report](https://arxiv.org/abs/2512.07087)) | Every result validated in Lean |
| Akhil Mathew, University of Chicago, 2026 | Consumer subscriptions: about $200 a month for ChatGPT Pro, plus a university Claude plan | Several prompts at once; Codex with the Macaulay2 algebra system; work handed between tools; some runs overnight. Found a counterexample to a question of Grothendieck ([interview](https://antieau.github.io/2026/08/10/akhil-mathew-ai.html)) | Another model checked the algebra; formalised with Claude and merged into Mathlib. He says he does not fully understand the AI's reasoning |
| ProofCouncil, academic team, 2026 | Three commercial models plus SageMath and GAP; open-source library | An author model drafts and critic models attack the draft ([Schmitt et al.](https://arxiv.org/abs/2607.09474)) | Referees judged 6 of 10 FirstProof challenge problems correct; of 21 researcher-reviewed solutions to open problems, 5 were fully correct |
| Kate Wenqi Zhu's group, Oxford, 2026 | Commercial models from several providers: GPT, Claude, DeepSeek and Qwen | About ten parallel lanes, pruned hourly by agents and humans; survivors branch into some 50 ideas ([Oxford Mathematics](https://www.maths.ox.ac.uk/node/86548)) | Cross-model review, then humans; an abstract for a talk due in February 2027 claims seven open problems resolved; one preprint is under review ([seminar abstract](https://www.maths.ox.ac.uk/node/86369)) |
| A non-expert, October 2026 | Claude Code and Codex | Twelve days mapping the open problems of one area of analysis, after six weeks drafting a monograph on it with the same agents ([playbooks on GitHub](https://github.com/Oisov/math-research-process)) | Self-reported; the author found the agents strongest at mapping the field |
| zeta-lab, David Henao, 2026 | Open Lean workbench | Computational and Lean experiments on zeta-function results ([repository](https://github.com/teal-sea/zeta-lab)) | Two results rebuilt by an outside registry; the project says this is not peer review |

**What is fixed and what is steered.** The cases differ less in their models than in how much of the path is set in advance. AlphaEvolve runs a fixed loop: only the candidate programs change, and an automatic score decides which survive. The Gemini run on Erdős problems tried each problem in turn and left checking to the end. In the other well-described cases, a lead agent or a person decides during the run which lines to open, drop or return to, while the roles stay fixed. DeepMind's co-mathematician keeps reviewer agents apart from the agents that write, and Zhu's group gives each provider's models a set job: proofs, coding or review. Fixed loops suit problems with an automatic score, such as searches for constructions; in these cases proof work, which has no such score until it is checked, has been steered. The largest lab swarms publish too little to say which pattern they follow. This grouping is this review's reading of the accounts above, not a classification the groups use themselves.

The steps below follow Zhu's account, the fullest single description of a whole workflow, which is set out after them; the Lean step (step 5 in the diagram) comes from the lab cases, not from her account. Human validation (step 8) appears in most cases; two lab accounts do not describe it, and the non-expert's results are self-reported. Lean checks (step 5) appear in about half; searches for constructions and some proof systems rely on computation or human review instead. Large parallel swarms (step 2) appear mainly where lab-scale computing is available; smaller groups run a few prompts or models side by side. The other steps rest mainly on one group's report and on practitioners' accounts, so treat them as promising practice, not established method.

1. **Map the lines of attack** from the literature, including work never translated into English. One Oxford group uses Qwen to find Chinese and Russian literature ([Oxford Mathematics](https://www.maths.ox.ac.uk/node/86548)); which model searches which language best is worth testing, not assuming.
2. **Open parallel lanes,** one idea per lane, each taken through hypothesis, proof and checking. A lane can be one agent, as in Zhu's account, or a small team: in ProofCouncil an author model drafts while critic models attack the draft ([Schmitt et al.](https://arxiv.org/abs/2607.09474)). AlphaEvolve keeps a population of candidate programs instead of fixed lanes ([Novikov et al.](https://arxiv.org/abs/2506.13131)).
3. **Prune at regular checkpoints.** Agents and humans review the lanes, drop the dead ones and put effort into the promising ones; survivors branch into new ideas.
4. **Keep what fails.** Dead lanes show which directions not to take, and some leave counterexamples.
5. **Formalise in Lean**, to see whether each part checks and fits the rest. In the accounts that say when, this comes after the argument is found.
6. **Review across models.** Adversarial agents from other providers hunt for errors and prior results, and a result is recorded only after it passes.
7. **Turn what works into reusable skills** that later problems can draw on.
8. **Have humans validate and explain the result.**

<figure class="diagram" markdown="0">
{% include diagrams/agent-workflow.svg %}
</figure>

Solid green steps appear in most documented cases; the blue Lean step appears in about half; dashed steps rest mainly on one group's report and practitioners' accounts. A lead agent opens one lane per idea. At each checkpoint agents and humans drop dead lanes, which are kept on record, and the survivors branch. In the fullest version, only work that passes Lean and cross-model review goes on to human validation.

**An academic example.** Kate Wenqi Zhu, a numerical analyst at Oxford, describes a lead agent opening about ten lanes, which agents and humans review every hour; after an hour about half are dropped and the rest branch into some 50 ideas ([Oxford Mathematics](https://www.maths.ox.ac.uk/node/86548)). She contrasts this with working without agents: taking three ideas and drilling into the best one, and says a numerical experiment now takes about 30 minutes a round. In her group's experience, OpenAI's GPT models are strongest at proofs, Claude at simulation and coding, and DeepSeek and Qwen at review. The group reports resolving seven open problems from the numerical linear algebra catalogue this way, recording results only after independent cross-model review and aiming for proofs that are interpretable, traceable to their sources and teachable ([seminar abstract](https://www.maths.ox.ac.uk/node/86369)). One worked example is a preprint on eigenvalue separation in tridiagonal matrices, now under review ([Zhu and Nie](https://arxiv.org/abs/2611.21055)). These are one group's reports, not a benchmark.

**Where the other accounts agree and differ.** Most share Zhu's core: parallel attempts (the zeta run's 60 subagents, the co-mathematician's sub-agents, Mathew's several prompts at once, the lab swarms) and human validation at the end. Several also keep their failures: the co-mathematician logs failed attempts, and zeta-lab publishes its dead ends. They differ on the rest:

- **Pruning.** In Zhu's group, agents and humans prune lanes every hour. AlphaEvolve prunes by an automatic score, and in the zeta run the human mostly said "keep going".
- **Review.** Zhu and Mathew use models from other providers, and ProofCouncil sets critic models against an author model. The co-mathematician's reviewers and the zeta run's validators come from the same provider as the agents they check.
- **Lean.** About half the cases use it, and where an account says when, it comes after the argument is found (Mathew, the zeta result). None describes formalising section by section while the proof is built.
- **Scale.** About ten lanes in Zhu's group; about 10,000 agents in OpenAI's Navier–Stokes run.
- **Reusable skills.** Only Zhu's group reports turning working ideas into skills.

**What this workflow leaves out.** It describes a search for a proof of one chosen problem, so it does not cover:

- choosing the question and checking that its formal statement says what was meant, which come before it;
- fixed search loops scored automatically, such as AlphaEvolve, which have no lanes or checkpoints;
- batch runs over many problems, one attempt each, such as Gemini on 700 Erdős problems;
- formalising a proof that is already known, such as the Fermat formalisation, where there are no competing ideas to prune;
- solo work with consumer tools, as in Mathew's case, where one person does the steering and hands work between tools;
- the lab swarms whose structure is not published;
- writing up, teaching and publishing the result, which come after it.

The workflow splits research into jobs that one mathematician would normally do in sequence. Each job can go to a different agent, or a different provider's model.

| Role | What it does | Example |
| --- | --- | --- |
| Literature scout | Maps prior work and lines of attack, across languages | Claude downloaded 54 arXiv papers to check for prior results ([Anthropic](https://www.anthropic.com/news/riemann-zeta)) |
| Explorer | Generates many candidate ideas and drops what fails | Claude's first 650 ideas failed before a second attempt worked ([Anthropic](https://www.anthropic.com/news/riemann-zeta)) |
| Orchestrator | Splits the problem and sends each line of attack to a subagent | About 60 subagents coordinated over a day and a half ([Anthropic](https://www.anthropic.com/news/riemann-zeta)) |
| Experimenter | Runs numerical checks before anything is proved | 2,400 shell commands and hundreds of Python scripts, checked against known zeta zeros ([Anthropic](https://www.anthropic.com/news/riemann-zeta)) |
| Prover | Closes formal gaps in Lean | Harmonic's Aristotle handled separate proof obligations in David Henao's zeta-lab ([LinkedIn post](https://co.linkedin.com/in/davidrhenao), self-reported) |
| Reviewer | Tests work it did not write | OpenAI's Codex and Google DeepMind's Antigravity reviewed Claude Code's construction from different directions ([LinkedIn post](https://co.linkedin.com/in/davidrhenao), self-reported) |
| Auditor | Runs mechanical gates no agent can argue past | Each output had to pass a local build, a zero-sorry check and an axiom audit ([LinkedIn post](https://co.linkedin.com/in/davidrhenao), self-reported) |
| Error-finder | Hunts flaws in finished proofs, human or machine | Problems in Masullo's human proof were found with AI models within hours ([Effortless Math](https://www.effortlessmath.com/blog/riemann-hypothesis-two-proofs/)) |
| Formaliser | Translates a whole proof into Lean | Formalising Fermat's Last Theorem took 11 days in September; in November Anthropic said the same job could be done in 30 hours ([Quanta](https://www.quantamagazine.org/update/169054/)) |
| Expositor | Writes the account a human reads | Claude wrote the zeta paper and recommended that a number theorist validate it ([Anthropic](https://www.anthropic.com/news/riemann-zeta)) |

### Choosing models by role

- **Some models are better at proof.** Harmonic's Aristotle is trained by reinforcement learning on Lean proofs ([Lean Together 2026](https://researchseminars.org/talk/LT2026/39/)) and reached gold-medal level at the 2025 International Mathematical Olympiad ([Harmonic](https://arxiv.org/abs/2510.01346)). DeepSeek-Prover-V2 passed 88.9% of the MiniF2F test and solved 49 of 658 PutnamBench problems ([DeepSeek](https://github.com/deepseek-ai/DeepSeek-Prover-V2)).
- **Some are better at code.** Lean proofs are code, so coding strength matters. Claude Opus 5 holds the top archived score on SWE-bench Verified, 97.0% on the independent Vals AI harness ([Vals AI](https://www.vals.ai/benchmarks/swebench)). The lead is narrow: the top eight models scored between 93.4% and 97.0%, and Vals stopped running the benchmark because scores had saturated. In David Henao's zeta-lab project, Claude Code did most of the construction while other providers' models reviewed it, by Henao's own account ([LinkedIn post](https://co.linkedin.com/in/davidrhenao)).
- **Mix providers by role:** a strong coding model to build, general models to plan and explain, specialist provers to close goals, and a model from another provider to review.

### How this differs from traditional research

The biggest change is the order of work. Traditionally a mathematician understands, then writes, then has the proof checked. In AI-assisted work, search and checking come first, and understanding often comes later, if at all.

<figure class="diagram" markdown="0">
{% include diagrams/traditional-vs-ai.svg %}
</figure>

| Stage | Traditional research | AI-assisted research |
| --- | --- | --- |
| Choosing the problem | The mathematician's taste and training; questions come from the field | Still human-led: a person sets the goal, such as asking Claude to "take a real stab" at the Riemann hypothesis ([Anthropic](https://www.anthropic.com/news/riemann-zeta)) |
| Literature review | Reading, talks and conversations; limited to what one person knows | Agents read across subfields and languages at scale, but can miss or unknowingly reproduce prior work |
| Lines of attack | A few ideas tried one after another, over months or years | Hundreds tried in parallel: about 60 subagents in the zeta result ([Anthropic](https://www.anthropic.com/news/riemann-zeta)); about 10,000 agents over 88 hours for OpenAI's Navier–Stokes claim ([survey](https://arxiv.org/pdf/2609.35719)) |
| Experiments | Hand calculation and occasional computer checks | Thousands of scripted checks, such as 2,400 shell commands against known zeta zeros ([Anthropic](https://www.anthropic.com/news/riemann-zeta)) |
| Writing the proof | A human-written argument, built for readers | Often Lean code first; the written explanation lags or is missing, as with Alpöge's release, mainly Lean code with only a short written account |
| Checking | Referees over months or years, and errors can survive: Helfgott kept revising his 2013 proof for over a decade ([36Kr](https://eu.36kr.com/de/p/4067629942707072)) | Machine checks in hours to days, plus AI error-finders: Masullo's proof, 12 years in the making, drew reported problems within 8 hours ([Science Monitor](https://scimonitors.com/en/masullo-grh-proof-flaws-revision/)) |
| Formalisation | A separate community project after the fact: the sphere-packing project began in March 2024 and took about 15 months of groundwork ([IEEE Spectrum](https://spectrum.ieee.org/ai-proof-verification)) | Done alongside or right after: Math, Inc.'s Gauss then formalised the 8-dimensional case in about five days ([IEEE Spectrum](https://spectrum.ieee.org/ai-proof-verification)) |
| Failed attempts | Mostly discarded and unpublished | Logged automatically, and cheap to publish |
| People and credit | Named authors, small teams or open collaborations | One person directing many agents, sometimes from several providers; credit is unsettled |
| What comes out | A readable paper that teaches a method | A certified result that may not yet be understood |

**What stays the same.** Choosing the question, judging what matters, explaining the result and taking responsibility for it are still human work in every case above.

## Limits and side effects

So far, AI handles what is on the page better than what is absent from it. In mathematics, the absent thing is often a new concept or question of the Galois or Langlands kind. Whether that is a lasting limit or a passing stage is open (see Where the line blurs, above).

- **New concepts and questions.** Every confirmed 2026 result fits the recombination picture: search, combination and checking at scale. None has yet been shown to introduce a new concept or open a new line of questions; the new objects found, such as the Jacobian counterexample, are instances of existing concepts. Whether Alpöge's proof contains one is still unknown.
- **Volume outruns review.** A critic says most of OpenAI's preprints would be desk-rejected by a journal. About 42% are claimed to be formalised, but translating statements into Lean is not always reliable ([Visser](https://arxiv.org/pdf/2610.20058)). A May paper from Meta claiming to formalise 26 textbooks was riddled with errors ([Quanta](https://www.quantamagazine.org/update/169054/)).
- **Checked is not understood.** Alpöge's proof is certified, but no human understands it yet. A critic notes that one definition, anyGeometry, makes the geometric condition simply True ([PhilArchive critique](https://philarchive.org/archive/NIEIOT-2)). The theorem still stands, but the code's "geometric" story may be scaffolding, not the real argument.
- **The wrong theorem.** One independent test found only 67.3% of Aristotle's formal statements matched the original problems, against 97.4% with an extra checking pipeline ([GitHub gist](https://gist.github.com/igorrivin/3d15a2ba02a6ef09a5ddee196805348e)). A prover can succeed at a slightly different question.
- **Untidy code and leftover noise.** Harmonic warns that Aristotle aims to close the goal "by any means available", not to write Mathlib-style code ([Lean Zulip](https://leanprover-community.github.io/archive/stream/287929-mathlib4/topic/Discussion.20thread.20for.20Aristotle.20API.html)). Agent-built code can also carry definitions left over from abandoned attempts. Lean ignores them when the final theorem does not depend on them, but they make the proof harder to read and audit.
- **Novelty is hard to judge.** Models can reproduce known proofs without knowing they are known, which the Gemini Erdős study calls "subconscious plagiarism" ([Feng et al.](https://arxiv.org/abs/2601.22401)).
- **Failed ideas go unpublished.** Academic culture rewards successes, so dead ends are rarely written up. Agents make failed attempts cheap enough to publish, which would save others repeating them.
- **Credit is unsettled.** Some mathematicians argue the credit belongs to the human, not the model ([Al Jazeera](https://www.aljazeera.com/news/2026/11/21/riemann-hypothesis-has-the-worlds-most-famous-maths-problem-been-cracked)).

**Training the next generation.** Young mathematicians learn by attempting open problems and failing. Hugo Duminil-Copin wrote that his own years of failed attempts on one conjecture produced dozens of ideas he later reused elsewhere ([Quanta](https://www.quantamagazine.org/update/167798/)). Terence Tao, as noted under The deepest contributions are questions, warned that solutions to open problems are now being harvested at large scale in an unsustainable fashion ([Quanta](https://www.quantamagazine.org/updates/transformation/)), which leaves fewer good problems for students to learn on. A 2026 paper on authorship argues that when model output shapes substantive choices, it can erode the researcher's ability to explain and stand behind their own claims ([Mirończuk](https://arxiv.org/abs/2610.32574)). If agents do the exploratory grind, training will need to protect the struggle it used to provide.

**Careers and incentives.** In the survey of 268 early-career mathematicians described above, 81% had considered changing their career or study plans because of AI, and 76.3% expected AI to make tenure-track jobs harder to get ([VnExpress, reporting Business Insider](https://e.vnexpress.net/news/tech/tech-news/8-in-10-young-mathematicians-have-considered-changing-career-plans-over-ai-5140289.html), secondary). Hiring practice is starting to respond. In a post on Terence Tao's blog in November 2026, Frank Calegari urged departments to judge every piece of work as if AI had helped, to hire through direct conversation rather than a paper file, to broaden doctoral training, and to take collective responsibility and credit for AI's results ([Pasquale Pillitteri](https://pasqualepillitteri.it/en/news/29590/calegari-terence-tao-math-has-changed-ai), secondary). Daniel Litt's proposals point the same way (see How mathematicians use AI day to day). In China, the optimisation specialist Luo Zhiquan has argued for face-to-face assessment, preferring a student who understands 80% to one who reaches 100% with AI ([Fanpu, via Huxiu](https://www.huxiu.com/article/4904604.html), in Chinese). The open question is how tenure and promotion committees will weigh AI-assisted papers; few departments have said.

**Computing and energy cost.** Costs span several orders of magnitude. Astra's ten results cost about $2,000 in tokens ([OpenAI](https://openai.com/index/ten-advances-in-mathematics/)); FrontierMath Erdős gives each model $300 and 72 hours a problem ([Epoch AI](https://epoch.ai/benchmarks/frontiermath-erdos)); one paranoid kernel check of Alpöge's proof ran for about 72 hours ([Sutherland](https://math.mit.edu/~drew/grh/)). At the other end, OpenAI's Navier–Stokes run used about 10,000 agents for 88 hours. One survey put its computing cost near $1 million, a figure OpenAI has not reported ([survey](https://arxiv.org/pdf/2609.35719)); a later press estimate, assuming 5 to 20 kilowatts per agent, put electricity near 10 gigawatt-hours and cost near $10 million ([Kursiv](https://uz.kursiv.media/en/2026-09-09/openai-maths-problem-water-use/), secondary). None of the releases covered here reports energy use, and the September 2026 guidance asks for time and cost but not energy ([AGMAI](https://agmai.org/general-sep29/)). The Association for Human Mathematics cites the AI industry's environmental impact among its reasons for keeping AI out of research ([t3n](https://t3n.de/news/?p=1769673)).

**The case against this section.** Some evidence cuts the other way. A mathematician called the implications of the quasi-Riemann proof "staggering", and experts had expected that problem to need new ideas ([Quanta](https://quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019)). In April 2026 an amateur, Liam Price, posted a proof of a 60-year-old Erdős problem from a single GPT-5.4 Pro prompt. Terence Tao and Jared Lichtman checked and shortened it, and Tao said human attempts had "made a slight wrong turn at move one" ([Scientific American](https://www.scientificamerican.com/article/amateur-armed-with-chatgpt-vibe-maths-a-60-year-old-problem/)). In August, OpenAI's Astra model constructed a non-sofic group, an object whose existence had been open since Gromov introduced the idea in 1999 ([SiliconANGLE](https://siliconangle.com/?p=801014)), though critics found some of its other results less novel than announced ([Scientific American](https://www.scientificamerican.com/article/openais-latest-math-breakthroughs-commit-research-misconduct-experts-say/)). And one working numerical analyst describes 2026 as "a grokking moment for AI and mathematics" ([seminar abstract](https://www.maths.ox.ac.uk/node/86369)). None of these yet passes the four signs of new mathematics, but together they suggest the gap is narrowing quickly.

**A dissenting view on understanding.** Not everyone agrees that understanding is the point. Doron Zeilberger has long argued that mathematicians should stop insisting on following every detail and settle for understanding the method that produced a result ([Opinion 84](https://sites.math.rutgers.edu/~zeilberg/Opinion84.html)). Oded Goldreich accepts proofs without understanding as establishing that a claim is true, while holding that theorems are valued mainly for the understanding they give ([Goldreich](https://www.wisdom.weizmann.ac.il/~oded/on-proofs.html)). On the first view, a machine-checked proof nobody has read is a finished result; on the second, it is valid but unfinished. This review takes the second view, which is the one the 2026 statements by mathematicians mostly share.

## From question to publication: principles for AI-assisted research

AI-assisted research is fit to publish when others can check it, understand it, learn from it and trace how it was made. The principles below follow a project through seven stages, from choosing the question to what happens after publication. Each answers failures described above.

<figure class="diagram wide" markdown="0">
{% include diagrams/question-to-publication.svg %}
</figure>
<p class="scroll-hint">Scroll sideways to see the whole diagram →</p>

### 1. Choose and frame the question

- **Choose the question on purpose.** Agents are strongest where answers can be checked mechanically, so those questions get cheaper to attack. The Leiden Declaration warns that funding may drift towards questions that suit AI tools, and 25 Fields medallists warned in September that racing to solve famous problems skips the slow absorption of new ideas that such problems used to drive ([OfficeChai](https://officechai.com/ai/25-fields-medal-winners-including-terence-tao-sign-declaration-saying-rapid-ai-proofs-are-harming-math-in-severe-misalignment/)). Decide why a question matters before deciding how to attack it.
- **Fix the statement first, in public.** Write the formal statement before any proof exists and have a specialist confirm it says what the informal claim says. A proof of a slightly different theorem is a failure no machine check can catch (stage 4).

### 2. Design the workflow

- **Choose models by role,** as described above, and test which model is best at which job instead of assuming.
- **Separate building from reviewing.** No agent should judge its own work. Use a model from a different provider, or a human, as reviewer.
- **Set mechanical gates before the run.** Decide in advance what a result must pass: a clean build, no placeholders, an axiom audit, replays through several independent checkers, a sandboxed run, and a published hash others can reproduce.
- **Plan for access and cost.** Runs on unreleased models cannot be repeated by others, and checking a very large proof needs serious computing: one paranoid kernel check of Alpöge's proof ran for about 72 hours on a single thread and used nearly 100 GB of memory ([Sutherland](https://math.mit.edu/~drew/grh/)). Prefer models and tools others can use, and budget for checking as well as search.
- **Protect unpublished work.** Ideas typed into a personal AI account may be used to train later models unless training is switched off ([The Star](https://www.thestar.com.my/tech/tech-news/2026/09/11/could-your-chatbot-be-stealing-ideas-from-you-its-a-thorny-question)), and an opt-out can leave exceptions such as submitted feedback ([Gadget Review](https://www.gadgetreview.com/?p=419723)). Use accounts or agreements that exclude training, and keep your own dated log of prompts as a record of what you had and when. After a 2026 dispute over his unpublished methods, Tristan Buckmaster stopped putting original ideas into OpenAI's tools ([BeInCrypto](https://beincrypto.com/nyu-professor-chatgpt-ideas-openai-warning/)).

### 3. Run the agent workflow

This stage is the agent workflow described above, shown in the diagram there: surveying what is known, running parallel lanes, and early Lean checks and cross-model review on each lane. What matters for publication:

- **Search the literature in every relevant language.** Many "open" problems are open through obscurity rather than difficulty (see Knowledge is a bottleneck, above). Flag anything that may reproduce a known proof.
- **Map the lines of attack.** Record which approaches have been tried and how they failed, so the workflow does not repeat them.

* **Keep the full trace.** Log every attempt, dead end, and which model or person did each step, with the exact model name and version, and pin the code so others can rebuild it.
* **Keep what fails.** Dead lanes can yield counterexamples and save others from repeating them; publish them alongside the result. Read them too: Marc Lackenby found the idea that settled an open group-theory problem in a proof that the AI co-mathematician's own reviewers had rejected ([DataCamp](https://www.datacamp.com/blog/google-ai-co-mathematician)).

### 4. Check the result

A result is only as good as its checking. Machines can settle whether a formal statement is proved; people still have to settle whether it is the right statement, whether anyone understands it, and whether it is new.

#### Machine checks

**Terms used below.** A short glossary for readers new to Lean, based on the Lean reference manual and the Lean community's guidance ([Validating a Lean Proof](https://lean-lang.org/doc/reference/latest/ValidatingProofs/); [Did you prove it?](https://leanprover-community.github.io/did_you_prove_it.html)).

| Term | Meaning |
| --- | --- |
| Lean | A proof assistant and programming language: mathematics is written as code, and a small trusted program checks every step |
| Mathlib | Lean's community library of formalised mathematics, which new proofs build on |
| Kernel | The small core of Lean that actually checks proofs; the rest of the system is not trusted |
| `sorry` | A placeholder that lets an unfinished proof compile; anything that depends on it is unproved |
| Axioms | Assumptions accepted without proof. Mathlib relies on three standard ones (propext, Classical.choice, Quot.sound); any other, including the one `sorry` adds, means something was assumed |
| `#print axioms` | A command that lists every axiom a theorem depends on |
| lean4checker | A tool that replays compiled files through the kernel again |
| Export | A file containing the fully checked proof, which independent checkers can read without trusting Lean's other tools |
| Independent kernels | Separately written checkers, such as nanoda, lean4lean, con-leche and con-ron, that recheck an export |
| Comparator | A tool that checks a proof against a statement held in a separate challenge file, so the proof cannot change the statement; its paranoid mode adds more checks |
| Blueprint | A human-readable outline linking each step of the informal argument to its Lean counterpart |
| Autoformalisation | Translating informal mathematics into Lean, often by AI. A misformalisation compiles but states something different from what was meant |

In ordinary software, code that compiles can still be wrong. In Lean, the compiler is the proof checker: a final theorem that compiles with no placeholders and no extra axioms is proved as stated. The remaining risks are a misstated theorem and a faulty checker. Alpöge's top-level theorem uses Mathlib's standard statement of the Riemann hypothesis and declares no axioms ([Sutherland](https://math.mit.edu/~drew/grh/)), and independent checkers agree ([Aaronson](https://scottaaronson.blog/?p=10344)).

**Recommended practice.** Lean's own reference manual sets out four levels of checking, each closing gaps the one before leaves open. Kevin Buzzard covers the same ground in four questions: does the Lean statement match the informal one, does the code compile, does it prove the theorem as stated, and does it exploit a bug in Lean's kernel ([summary on DEV](https://dev.to/axrisi/riemann-hypothesis-lean-proof-what-the-checkers-actually-check-31i6)). The manual treats unreviewed AI-generated proofs as potentially malicious and recommends the strictest level for them ([Validating a Lean Proof](https://lean-lang.org/doc/reference/latest/ValidatingProofs/)).

**The regime in practice.** The last column shows the checks Andrew Sutherland, an MIT number theorist, ran on Alpöge's proof, as documented on his public verification pages ([full proof](https://math.mit.edu/~drew/grh/); [shorter edition](https://math.mit.edu/~drew/shortgrh/)). He met the manual's strictest level. The rows marked Extra go beyond the manual: he added the first four, and the fifth comes from 2026 work on checking AI-formalised statements.

| Level | What it catches | What it misses | Sutherland's check on Alpöge's proof |
| --- | --- | --- | --- |
| Editor ticks or a clean build | Unfinished proofs and tactic errors in the theorem itself | Gaps in imported files; malicious code | Compiled all 175,187 modules with zero errors; the Mathlib files used matched the official cache byte for byte |
| Print the axioms | Placeholders and extra assumptions anywhere in the proof | Malicious code; a misstated theorem | The five headline theorems depend only on Lean's three standard axioms |
| Replay with lean4checker | Some kernel bugs, and programs that slip theorems past the kernel | Tampered build files; code that compromises the machine | Replayed all 175,187 modules with zero rejections |
| Comparator, with several kernels | Swapped statements, notation tricks, disallowed axioms, malicious programs, a bug in any one checker | A bug shared by every checker; a statement that is itself misleading | Comparator matched the proof to the five separately stated theorems. Lean's default and paranoid kernels and the independent checkers nanoda, lean4lean, con-leche and con-ron all accepted. The paranoid kernel alone took about 72 hours on one thread |
| **Extra:** run in a sandbox | Generated code that tampers with the tools or simply prints "correct" | A statement that is itself misleading | Rebuilt on a separate machine with no network access and a read-only source tree; the export matched the published one |
| **Extra:** a statement fixed in advance | A statement shaped to fit the proof | A statement that was wrong from the start | Checked against Mathlib's statement of the Riemann hypothesis, written in an earlier zeta-function project ([Loeffler and Stoll](https://doi.org/10.46298/afm.15328)) |
| **Extra:** an elementary equivalent | Errors in the library definitions the original statement rests on | A mistake in the proof that the two statements are equivalent | Derived and checked Robin's and Lagarias's inequalities, elementary statements about divisor sums that are equivalent to the hypothesis |
| **Extra:** a published certificate | A build that others cannot reproduce | Non-determinism in the toolchain, which then has to be explained | Published SHA-256 hashes of the exports and source archive. One compiled file differed by 38 bytes between builds because of a Lean race condition, since fixed; it is off the proof's dependency path, so he advises comparing files one by one |
| **Extra:** a vacuity test | Hypotheses that contradict each other, so the theorem is trivially true: swap the goal for an arbitrary conclusion, and if the proof still compiles, the hypotheses are inconsistent ([Mei and Douglas](https://arxiv.org/pdf/2610.20573)) | A consistent statement that is still not the intended one; it also flags some correct statements | Not among his reported checks; proposed in 2026 for autoformalised statements |

**Checks beyond one verifier.** Sutherland was not the only checker: Michael Rubinstein ran an independent set of checks, and the Lean FRO and Mathlib Initiative certified the result (see Other verifiers, below). Sutherland adds that several kernels are not overcaution: earlier in 2026 a kernel bug let someone "disprove" the Collatz conjecture ([interview](https://www.youtube.com/watch?v=DHNFtd0yfds)).

His verification page states the limit plainly: the checks confirm that Lean accepts the proofs of the stated theorems, not that a mathematician has read the argument ([shorter edition](https://math.mit.edu/~drew/shortgrh/)). In interview he adds that formal checking exists so that no one has to take an expert's word, and that formal proof now shows a theorem is true without showing why ([interview](https://www.youtube.com/watch?v=DHNFtd0yfds)).

The manual is explicit that Lean can show a statement is proved, but not that it is the intended statement; that is human work, covered under Human checks below. One machine-side gap remains: computations run outside the kernel rely on the compiler being correct, so recent Lean versions mark each one with its own axiom, which then shows up in the audit ([Validating a Lean Proof](https://lean-lang.org/doc/reference/latest/ValidatingProofs/)).

#### Beyond Lean: checks from formal and computer-assisted mathematics

The checking table's weakest cell is "a statement that is itself misleading", and its strongest checks still stay inside one proof assistant. Older computer-assisted proofs, and 2026 work on autoformalisation, offer checks that cover both gaps.

- **Test the statement, not only the proof.** One method formalises a statement, translates it back into plain language, formalises that again, and uses a formal tool to check that the two formal versions agree ([Amrollahi, Lopez and Barrett](https://arxiv.org/abs/2604.25031)). Another stacks three checks: an agent back-translates the Lean statement for comparison, a script samples numerical values of both sides, and a vacuity test (the last row of the table above) looks for contradictory hypotheses. The vacuity test caught contradictory hypotheses that the language-model checks had passed, and on one benchmark the stack cut accepted errors from 15.7% to 4.8% against the best model judge, at the cost of flagging many correct statements ([Mei and Douglas](https://arxiv.org/pdf/2610.20573)). These raise confidence; they do not prove the statement is the intended one.
- **Check in a second system.** The formal proof of the Kepler conjecture was done in HOL Light and Isabelle, with a second check of its main statement in HOL Zero ([Hales et al.](https://arxiv.org/abs/1501.02155)). Metamath's main library is routinely verified by five independent programs written in different languages ([Metamath](https://us.metamath.org/mm_100.html)). Several Lean kernels recheck one Lean proof; a second proof assistant rebuilds it on different foundations, which is stronger and far costlier.
- **Ship large computations with certificates.** Exhaustive searches can output a proof file that a small checker reads. The 200-terabyte proof of the Boolean Pythagorean triples problem was checked by a checker that was itself proved correct in Coq ([Cruz-Filipe, Marques-Silva and Schneider-Kamp](https://arxiv.org/pdf/1610.06984)), and a verified checker, cake\_lpr, validated the 2020 SAT Competition's proofs ([Tan, Heule and Myreen](https://link.springer.com/10.1007/s10009-022-00690-y)). Lean can import such certificates as kernel-checked theorems ([Szeider](https://arxiv.org/html/2602.08692)).
- **Make numerical steps rigorous.** Interval arithmetic keeps track of rounding errors automatically, so a computer calculation gives guaranteed bounds ([ICM 2018 panel](https://arxiv.org/pdf/1809.08062)). Lean frameworks now turn such numerical certificates into type-checked theorems ([Wang and Mischaikow](https://arxiv.org/pdf/2610.02335)). Where an outside library supplies the bounds instead, as Arb does in one 2026 AI-assisted project, Lean checks only the logic around them ([AI-guided Lean refinement](https://arxiv.org/pdf/2611.10961)), so list those bounds as trusted inputs.
- **Register the result.** Palomar, opened in August 2026, checks a proof against a separately recorded statement with Comparator, replays it through Lean's kernel and the independent NanoDa kernel, and enforces an axiom policy. A language model then judges whether the formal statement fairly renders the informal one, which is an editorial judgement, not a proof of equivalence ([Let's Data Science](https://letsdatascience.com/news/palomar-opens-registry-for-lean-verified-mathematics-ec8cddcc)).
- **Expect referees to struggle.** Publication of Hales and Ferguson's computer-assisted Kepler proof was delayed because referees found the computer proof hard to verify, and it appeared without their complete certification. Formal proof was the answer ([Hales et al.](https://arxiv.org/abs/1501.02155)). For AI-generated proofs the same split applies: formal checking can take over correctness, while referees still judge the statement and its significance.

#### Human checks

No agreed procedure exists yet for refereeing AI-generated mathematics, but recent practice points to five steps on top of the literature survey in stage 3. The first two settle whether the formal statement is the intended one, which no machine check can do.

1. **Read the statement and every definition it rests on.** Tools such as Lean Atlas narrow down the definitions a reviewer must read; across six projects they cut the review set by between 27% and 99% ([Lean Atlas](https://arxiv.org/pdf/2604.16347)).
2. **Look for missing or extra hypotheses.** An audit of Lean benchmarks found statements that dropped a needed assumption or encoded only half of a problem ([Faults in Our Formal Benchmarking](https://arxiv.org/html/2606.29493v1)). Hypotheses passed in as inputs make a result conditional, and an axiom check does not show them ([Arakawa–Moreau verification report](https://arxiv.org/pdf/2609.27952)); the ternary Goldbach formalisation is a case in point.
3. **Map the written argument to the formal one.** A blueprint is a dependency graph linking each step of the informal argument to its Lean declaration, so reviewers can read the mathematics and see what has been machine-checked ([LeanArchitect](https://arxiv.org/abs/2601.22554)). One project's automated checks fail whenever a step marked complete points to a weaker substitute statement, leaving humans to judge each flagged hypothesis ([MIP\* = RE formalisation](https://arxiv.org/pdf/2609.19814)).
4. **Referee blind, with at least two experts.** The First Proof challenge graded anonymised AI solutions on a double-blind journal model, each by at least two expert referees, putting correctness first and novelty second ([First Proof](https://arxiv.org/pdf/2606.18119)).
5. **Reconstruct, don't only check.** An audit of OpenAI's August 2026 proofs argues that confidence should combine formal checking, human reconstruction of the argument, independent use by other mathematicians, and a public record in which both proofs and reviews can be corrected. It also labels each review by how much AI went into it ([Human Audit of OpenAI's proofs](https://arxiv.org/abs/2608.14673)).

**Keep refereeing confidential.** AI error-finders are for your own work, or for someone else's with their consent. Journals widely forbid reviewers to upload a manuscript under review to AI tools that cannot guarantee confidentiality ([policy review](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11077838/)), and Elsevier extends this to the review report itself ([Elsevier](https://www.elsevier.com/en-au/about/policies-and-standards/generative-ai-policies-for-journals)).

#### Other verifiers and their processes

Sutherland's is not the only public verification regime. Other people and bodies have set out how they check formal mathematics, in Lean and beyond it.

| Who | System | Process | What it adds |
| --- | --- | --- | --- |
| Michael Rubinstein, University of Waterloo, 2026 | Lean | Compiled Alpöge's proof, listed its axioms, replayed every module through the kernel and checked 1,484,729 declarations with nanoda; ran a paranoid Comparator check with six kernels on the shorter edition; logs and scripts published ([Rubinstein](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)) | A second independent verifier, working from the same public archive |
| Lean FRO and Mathlib Initiative, 2026 | Lean | A joint statement certifying both the statement and the proof of Alpöge's theorem ([Scientific American](https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/)) | Institutional sign-off on the statement, not only the code |
| Lean community checklist | Lean | Five questions for anyone claiming a Lean proof: a proper project, a clean build, the main file actually compiled, only the standard axioms, and a statement that means what it claims; for results not in Mathlib, a Lean expert must confirm the statement ([Did you prove it?](https://leanprover-community.github.io/did_you_prove_it.html)) | A minimum standard anyone can apply before announcing |
| Kevin Buzzard, Imperial College London, 2026 | Lean | Read the Lean files in OpenAI's October release against each paper's main theorem; 38 of roughly 290 did not state it ([AI Weekly](https://aiweekly.co/editors-blog/found-first-lean-expert-38-of-openai-s-290-lean-theorem-files-don-t-state-the), secondary) | Statement audits at scale, which compilation cannot replace |
| FrontierMath Erdős, Epoch AI with Thomas Bloom, 2026 | Lean | Each problem is fixed in advance as a Lean statement, which a mathematician checked against the original; a solution counts only if Comparator accepts it, with no human review of the proof ([Adamczewski and Bloom](https://arxiv.org/pdf/2609.25050)) | Statements reviewed before any AI attempt, and mechanical acceptance after |
| Liquid Tensor Experiment, Peter Scholze and Johan Commelin's team, 2020–22 | Lean | Scholze challenged the Lean community to check a theorem he was not fully sure of; a blueprint readable by mathematicians without Lean training guided the work, completed in July 2022 ([Lean community](https://leanprover-community.github.io/blog/posts/lte-final); [lean-liquid](https://github.com/leanprover-community/lean-liquid)) | Formal checking used where ordinary refereeing might not go deep enough |
| Annals of Formalized Mathematics, journal, 2024– | Any proof assistant | Single-blind peer review; an open code artefact is required, the main results must link to it, and authors must explain any mismatch between formal and informal statements ([AFM aims and scope](https://afm.episciences.org/page/aims-and-scope)) | Treats checking the formal statement against the informal one as human refereeing work |
| Archive of Formal Proofs, Isabelle | Isabelle | Submissions are refereed like a journal, may not use sorry, and are linted; accepted entries are tested and maintained against each Isabelle release ([AFP](https://isa-afp.org/about/); [submission rules](https://devel.isa-afp.org/submission/)) | Keeps checked proofs working as the system changes |

The Kepler and Metamath cases under Beyond Lean, above, show the same ideas outside Lean: a second proof system, and several independent checkers.

### 5. Explain and trace the result

**Strip and explain.** Remove dead code and write a human-readable account or blueprint that pairs each formal step with an argument.

A proof can be checked without being understood. Four separate properties decide whether an AI-assisted result adds to human mathematics or only to the list of known facts.

| Property | The question it asks | Where 2026 stands | What would help |
| --- | --- | --- | --- |
| Interpretable | Can we trace why the system took each step? | Run logs exist, such as 650 failed ideas and 2,400 commands in the zeta result ([Anthropic](https://www.anthropic.com/news/riemann-zeta)), but the model's internal reasoning stays opaque | Publish full run logs and dead ends; research on the models' internals |
| Explainable | Does the proof show why the result is true, in human terms? | Alpöge's proof is certified, but no human understands it; an AI-written working draft explaining the zeta-function case, prepared at Michael Rubinstein's request, leaves the key inequality unproved. Its geometric layer may be scaffolding ([PhilArchive critique](https://philarchive.org/archive/NIEIOT-2)) | Written expositions; proofs refactored and stripped of dead code; blueprints that pair each Lean step with a written argument |
| Teachable | Can people learn the method and use it on new problems? | The quasi-Riemann proof has been unpacked by human experts ([Quanta](https://quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019)); Alpöge's has not | Expert write-ups, worked examples and courses; agents that tutor the method, not just the result |
| Traceable | Can others see what was tried, by whom, and rebuild it? | David Henao's zeta-lab pins its code, had results rebuilt by an outside registry and publishes its dead ends ([zeta-lab](https://github.com/teal-sea/zeta-lab)); OpenAI's mass release was corrected and partly withdrawn after publication ([Visser](https://arxiv.org/pdf/2610.20058)) | Logged runs, pinned code, a record of which model or person did each step, and published failures |

**On the terms.** Here, interpretability means tracing the AI's own reasoning; explainability means whether the proof itself shows why the result is true.

**Why it matters.** Mathematicians build on techniques, not just theorems. A result nobody can teach adds a fact but no new tool, which is Thurston's point that progress means human understanding ([Thurston](https://arxiv.org/abs/math/9404236)).

**Traceability matters more as testing gets cheaper.** Agents close the gap between having an idea and testing it. When testing is cheap, the record of what was tried becomes an output in its own right. A traceable record holds four things:

- **Every attempt, not just the winner.** Academic culture publishes successes, so others repeat the same dead ends. David Henao's open zeta-lab project publishes its negative results beside its results, including a method that never beat its control ([zeta-lab](https://github.com/teal-sea/zeta-lab)).
- **Who did what, with which model.** Which model, in which version, or which person produced each step, so credit and blame can be assigned and the run can be judged. Henao's own account of the project lists which provider built, reviewed and proved each part ([LinkedIn post](https://co.linkedin.com/in/davidrhenao)).
- **Code anyone can rebuild.** The same project pins its code, builds with no placeholders and only Lean's standard axioms, and had two results rebuilt from scratch by an outside registry; it notes that none of this is peer review ([zeta-lab](https://github.com/teal-sea/zeta-lab)).
- **Claims tied to sources.** Lean ties each logical step to the axioms; citations tie each claim to the paper or computation behind it.

### 6. Publish and disclose

- **Keep humans accountable.** A named person validates the result, explains it and answers for it. Credit should say plainly what the AI did.
- **Disclose how it was made.** Report the model and version, prompts, a summary of the reasoning, time, cost and failed attempts, as the September 2026 guidance asks ([AGMAI](https://agmai.org/general-sep29/)). Google DeepMind proposes a "human-AI interaction card" that lists who, human or model, did each step, with links to the raw prompts and outputs ([Feng et al.](https://arxiv.org/abs/2602.10177)).
- **Redact what is not yours.** Full logs can contain collaborators' unpublished ideas, referees' comments or private correspondence. Publish the trace, but remove or summarise what others have not agreed to release, and say what was removed. Disclosure rules do not yet address this tension.
- **Report status honestly.** Say whether a result is established, under review or self-reported, as in [Notable AI-assisted maths results](#appendix-notable-ai-assisted-maths-results). "Solved" should mean checked.
- **Say what the result contributes.** Name the kind of contribution: a new theorem from existing tools, a new object, or a new concept, question or framework (see What mathematical research produces). Grade it on the two scales in the same Google DeepMind paper: autonomy (primarily human, collaboration, or essentially autonomous) and significance (from 0, negligible novelty, to 4, a landmark breakthrough). This is what the Fields medallists said fast announcements leave out, and what funders need to tell recombination from new mathematics.
- **Publish the evidence.** Release the formal proof, the build certificate and the blueprint, or submit them to a registry such as Palomar, which reruns proofs and posts certificates.

### 7. After publication

- **Expect correction.** After OpenAI's October release at least 3 preprints were withdrawn and 12 corrected ([Visser](https://arxiv.org/pdf/2610.20058)). An audit of its August proofs argues for a public record in which errors in both proofs and reviews can be fixed ([Human Audit](https://arxiv.org/abs/2608.14673)).
- **Watch for independent use.** Confidence grows when others build on a result, as other mathematicians did within weeks with the quasi-Riemann proof (see Applying the test to 2026). Uptake is also the first sign that a result is new mathematics.
- **Simplify and understand.** Within a week, Luke Sernau produced a shorter edition of Alpöge's proof, about 76,000 lines in its compact form against the original's roughly 17 million, which Rubinstein and Sutherland rechecked ([Rubinstein](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/); [Sutherland](https://math.mit.edu/~drew/shortgrh/)). Shorter proofs are easier to understand and teach.
- **Feed back into new questions.** Each result raises follow-up questions, which start the cycle again.

## Governance and norms

Institutions are writing rules for AI-assisted mathematics now. They broadly agree on three things: humans stay accountable, AI use is disclosed, and results are checked independently. Most open questions concern work too large or too opaque for normal review. A growing group of mathematicians rejects working with AI labs at all (see the row on working with AI labs).

| Question | Where rules stand | What is still open |
| --- | --- | --- |
| Can an AI be an author? | No. Springer Nature says language models do not meet its authorship criteria, because authorship carries accountability ([Springer Nature](https://www.springer.com/us/editorial-policies/artificial-intelligence--ai-/25428500)); arXiv reached the same view in 2023 ([arXiv](https://blog.arxiv.org/2023/01/31/arxiv-announces-new-policy-on-chatgpt-and-similar-tools)) | How to credit work where AI supplies most of the ideas; editors on one 2026 panel accepted that current authorship rules cannot accommodate that ([editors' panel](https://arxiv.org/pdf/2610.10224)) |
| What must be disclosed? | The Leiden Declaration, endorsed by the International Mathematical Union and signed by over 2,000 people, asks researchers to report AI use clearly and accurately ([Irish Times](https://www.irishtimes.com/science/2026/06/25/as-ai-enters-the-equation-how-can-maths-be-kept-ethical-and-human/)). September 2026 guidance asks those releasing results no one yet understands to disclose the model, prompts, summarised reasoning, time, cost and failed attempts ([AGMAI](https://agmai.org/general-sep29/)) | Disclosure of an unreleased model's name does not let anyone rerun it; one proposal adds prompts and exact software setup ([Boldt](https://arxiv.org/abs/2608.29401)) |
| How are very large AI proofs checked? | For Alpöge's proof, certification by the Lean FRO and Mathlib Initiative stood in for referees ([Scientific American](https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/)). arXiv bans authors for a year where there is clear evidence they did not check model output ([TechCrunch](https://techcrunch.com/2026/05/16/research-repository-arxiv-will-ban-authors-for-a-year-if-they-let-ai-do-all-the-work)) | Journals have no settled way to referee a proof of millions of lines that no human has read. Checking one also takes computing power most mathematicians lack: Sutherland rented hundreds of cloud cores for the first pass and calls for shared verification resources. Palomar, a registry, already reruns submitted Lean proofs and posts certificates ([interview](https://www.youtube.com/watch?v=DHNFtd0yfds)) |
| Can AI-assisted results win prizes? | The Clay Institute requires publication in a qualifying outlet, at least two years since publication, and general acceptance in the mathematics community ([Clay rules](https://www.claymath.org/wp-content/uploads/2022/03/millennium_prize_rules_0.pdf)). A release that is mainly Lean code meets none of these yet | Whether a formal certificate could ever count as publication |
| Who has access? | Headline results come from unreleased models; one estimate put OpenAI's Navier–Stokes computing cost near $1 million, a figure OpenAI has not reported ([survey](https://arxiv.org/pdf/2609.35719)). The September 2026 guidance asks labs to give fair access to public models and to stop testing advanced problems on proprietary ones ([AGMAI](https://agmai.org/general-sep29/)) | Capability is concentrated in a few labs, so most mathematicians cannot reproduce or extend the work |
| Who sets research priorities? | The Leiden Declaration warns that funding may shift towards questions that suit AI tools, and urges policymakers to be sceptical of industry hype ([Irish Times](https://www.irishtimes.com/science/2026/06/25/as-ai-enters-the-equation-how-can-maths-be-kept-ethical-and-human/)) | Whether funders will protect work AI is poor at, such as new concepts and new questions; that depends on results being labelled by what they contribute, which no venue yet requires |
| Who can see unpublished work? | Journals widely bar reviewers from uploading manuscripts to AI tools that cannot guarantee confidentiality ([policy review](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11077838/)), and Elsevier tells authors to check that a tool's terms keep their unpublished manuscripts private ([Elsevier](https://www.elsevier.com/en-au/about/policies-and-standards/generative-ai-policies-for-journals)). Personal AI accounts may be used for training unless the user opts out; some institutional arrangements exclude training ([The Star](https://www.thestar.com.my/tech/tech-news/2026/09/11/could-your-chatbot-be-stealing-ideas-from-you-its-a-thorny-question)) | Whether opt-outs protect ideas as well as personal data. In 2026 Andreas Thom and Tristan Buckmaster said OpenAI's results drew on or tracked unpublished work they had done with its tools; OpenAI denies that their prompts shaped its results, though it told Thom it could not rule out that de-identified data from his use had helped improve its models ([Notebookcheck](https://www.notebookcheck.net/Plainly-dishonest-mathematician-says-OpenAI-lied-to-him-about-training-on-his-private-chats.1395716.0.html); [The Batch](https://www.deeplearning.ai/the-batch/ai-bites-the-hand-that-feeds-it/)). Thom argues that removing names from a conversation leaves the mathematics intact ([Northeast Times](https://northeasttimes.com/?p=163102)), and there is no industry audit standard for such claims |
| Should mathematicians work with AI labs at all? | No shared rule. In September, 25 Fields medallists, including Tao and Scholze, called the labs' goals "severely misaligned" with the field's ([OfficeChai](https://officechai.com/ai/25-fields-medal-winners-including-terence-tao-sign-declaration-saying-rapid-ai-proofs-are-harming-math-in-severe-misalignment/)). After OpenAI's October release, the Association for Human Mathematics called it a demonstration of power, not scholarship, and urged mathematicians to stop working with the company ([Mezha](https://mezha.ua/en/news/mathematicians-urge-end-to-openai-collaboration-315962/)). By late October it listed 1,008 members, 654 of whom pledge to keep AI out of their core research ([OfficeChai](https://officechai.com/ai/association-of-human-mathematicians-now-has-over-600-members-that-have-pledged-to-not-use-ai-or-work-with-frontier-labs/)) | Whether the field splits into AI-using and AI-free communities, and how journals, hiring and prizes treat each; other leading mathematicians, such as Fields medallist Jacob Tsimerman, have joined the labs |
| Who controls the frontier? | Labs decide what to disclose and when. Day-to-day use is concentrated on a few commercial providers, led by OpenAI ([Gold Rush in AI4Math](https://arxiv.org/pdf/2608.24961)). Verification, by contrast, runs on community infrastructure: Lean, Mathlib, Comparator, Palomar and refereeing | Whether results only a lab can reproduce should count as fully as those others can rerun on available models; how to keep verification funded and independent of the labs whose work it checks |

The principles above line up with these rules: disclosure, independent checking and human accountability. Where they go further, as with publishing failed attempts and recording which model did what, they anticipate rules that do not exist yet.

## Assessment

AI is now a strong instrument for the recombination side of research: finding, combining and checking. Creating new mathematics, and making results understood, still rests with people as far as the evidence shows.

- **Well supported by 2026:** AI can find proofs that combine existing tools in ways humans missed, formalise large human proofs, and find errors fast. The quasi-Riemann result, which experts judge likely correct, and the Fermat formalisation show this, whatever happens to Alpöge's claim.
- **Still open:** whether AI can make Langlands-style conceptual leaps, seeing that two separate worlds are secretly one, or propose new foundations.
- **What to watch:** whether Alpöge's proof, once humans unpack it, contains a genuinely new idea. If it does, the case that AI only recombines weakens sharply. If it is a vast remix of known techniques, AI's role stays on the search-and-check side, and the questions and understanding stay human. Sutherland, who verified it, sees mostly known ingredients with some new ones, and doubts current models could have produced it without Alpöge; that is his judgment, not a test ([interview](https://www.youtube.com/watch?v=DHNFtd0yfds)).
- **What decides the value:** whether AI-assisted results meet the principles above. A checked but unexplained, untraceable result adds a fact; a checked, explained and traceable one adds to mathematics.
- **Who holds the power:** capability is concentrated in a few labs and providers; validity is not, because community-run verification decides what counts. Keeping that split is the field's main protection against dependence on the labs.

**What people expect.** Dated predictions let later readers judge them.

- **Tao, 2023:** "2026-level AI, when used properly, will be a trustworthy co-author in mathematical research" ([Manifold, quoting Tao](https://manifold.markets/jacksonpolack/will-ai-contribute-as-much-as-a-coa-3a98e079ae52)). By March 2026 he described current models as ready for primetime in mathematics ([OpenAI Academy](https://academy.openai.com/ja/public/blogs/terence-tao-ai-is-ready-for-primetime-in-math-and-theoretical-physics-2026-03-06)).
- **Dong Bin, 2023:** asked his students when AI could settle a real mathematical conjecture; most said one or two decades, he said three years ([The Paper, via Sina](https://finance.sina.cn/stock/jdts/2026-11-05/detail-inixrunh9578785.d.html), in Chinese). His team's Anderson result came in April 2026.
- **Shing-Tung Yau, 2023 to 2026:** in April 2023 he said AI could not affect the most advanced mathematicians and would struggle to make conceptual breakthroughs ([iFeng](https://i.ifeng.com/c/8wtRaWGQIbU), in Chinese). In October 2026 he said the impact was more like a tsunami than a shock ([Zhishifenzi, via Huxiu](https://www.huxiu.com/article/4896673.html), in Chinese).
- **Epoch AI, January 2026:** it seemed likely that AI would soon solve problems no human had solved ([Epoch AI](https://epoch.ai/latest/benchmarking-ai-on-unsolved-math-problems)). Within months, several such results appeared (see How often AI succeeds).
- **Forecasting sites:** Metaculus forecasters put the median date for an AI, working independently, to solve a Millennium Prize problem with a peer-reviewed publication at around the end of 2033 ([Metaculus](https://metaculus.com/questions/28536)). On the play-money site Manifold, one market gave 84% to superhuman mathematical problem-solving before 2030 in September 2026, and another gave 83% to an AI solving a Millennium problem by the end of 2027 in October ([Tech Insider](https://tech-insider.org/ai-millennium-problem-manifold-odds-eoy-2027/), secondary). Resolution rules differ, and none of these markets requires the result to be understood.

**What to do, by audience.** The principles in stages 1 to 7 and the governance table reduce to a few actions.

- **Researchers:** fix and check the formal statement before searching; use accounts that do not train on your work and keep a dated log; check results at the manual's strictest level plus the extras in the checking table; say what kind of contribution a result is and how autonomous the AI was; publish failures alongside successes.
- **Referees and editors:** ask for the formal statement in a separate challenge file and a blueprint linking it to the paper; apply the Lean community checklist; referee blind with at least two experts; never upload a manuscript under review to an AI tool without consent.
- **Departments and hiring committees:** judge candidates by what they can explain in talks and conversation, not by papers alone; treat every paper as possibly AI-assisted; say how AI-assisted work will count for tenure.
- **Funders and institutions:** pay for shared verification computing and registries such as Palomar; protect work AI is poor at, such as new concepts and questions; reduce unequal access, since most early-career researchers who pay for AI tools pay out of their own pocket.
- **AI labs:** test on models others can use; release full logs, formal statements and blueprints; name the humans accountable; honour training opt-outs and say so in writing; report energy use with cost.

## Method and limitations

**Method.** This is a narrative review, not a systematic one. Sources were found by web search between 23 November and 1 December 2026, starting from news coverage of the Riemann claim and following links to papers, preprints, institutional pages and repositories. Primary sources were opened where possible; where only a news report was available, Sources says so.

A protocol for redoing it as a systematic scoping review is in draft.

**Limitations.**

- **Fast-moving claims.** Several results are weeks old and under review. Statuses are as of 26 November 2026.
- **Developer-reported evidence.** Many results come from the labs that built the models, and independent checks lag behind announcements.
- **Uneven coverage.** The evidence leans on the Riemann claims and on lab announcements, and most sources are 2026 preprints, news and blogs rather than refereed work. The organised critics, such as the Association for Human Mathematics and the Fields medallists' statement, are covered only through press reports of their statements. Work in China rests on English-language papers and one round of searches of Chinese news and university pages; Chinese-language papers were not searched.
- **Verification evidence centres on one proof.** Most of the detailed checking described here concerns Alpöge's proof. It rests on two verifiers' public pages (Sutherland and Rubinstein) and an institutional statement reported by the press. A recorded interview with Sutherland is the only source for his opinions (on what formal proof does and does not show, on proofs as experiments, and on how much of Alpöge's proof is new) and for three facts: that he helps run the L-functions and modular forms database, that a 2026 kernel bug let someone "disprove" the Collatz conjecture, and that he rented cloud computing for his first checks. Each is cited to the interview where it appears; none has a written source yet.
- **Few primary accounts of workflows.** The workflow section draws on thirteen cases, seven from frontier labs and six from outside them. Most are described by the people who built or ran them; few, such as the Equational Theories Project, have a detailed public record. The workflow diagram marks each step by how many cases show it, but the principles in stages 1 to 7 rest on practitioners' accounts, not tested outcomes.
- **Pages that could not be opened.** Some pages could not be opened directly, including two Scientific American articles (on the Riemann checks and on the Astra dispute), Nature news, The Conversation, a non-expert's GitHub repository and the Erdős #1196 preprint, Tao's Mathstodon posts on open problems (reported via Decrypt) and the November 2026 VP versus VNP releases (reported via news coverage), so their content comes from search summaries or other reports. The Oxford page for Kate Wenqi Zhu's talk shows only a summary.
- **Remaining secondary sources.** Ravi Vakil's original post on Masullo's proof could not be found, so news summaries stand in for it, and Claude Code's role in the ternary Goldbach formalisation is reported only by news coverage.
- **Not a mathematician's review.** The author is not a research mathematician; mathematical characterisations follow the cited experts.
  - **Drafted with an AI model.** Claude, an Anthropic model, helped search and draft, which bears on claims about Anthropic and Claude.

## Sources

### How research and discovery work

- [How to Solve It](https://legacy-www.math.harvard.edu/~knill/teaching/math22a2018/lit/PolyaHowToSolveIt.pdf), George Pólya, Princeton University Press, 1945
- [Thomas Kuhn](https://plato.stanford.edu/archives/win2023/entries/thomas-kuhn/), Stanford Encyclopedia of Philosophy
- [Article defending Kuhn's account of normal science](https://link.springer.com/article/10.1007/s11229-024-04527-w), Synthese, 2024
- [Atypical Combinations and Scientific Impact](https://www.kellogg.northwestern.edu/faculty/uzzi/htm/papers/Science-2013-Uzzi-468-72.pdf), Uzzi, Mukherjee, Stringer and Jones, Science, 2013
- [Papers and patents are becoming less disruptive over time](https://doi.org/10.1038/s41586-022-05543-x), Park, Leahey and Funk, Nature, 2023
- [Reanalysis of Park et al.'s disruption findings](https://arxiv.org/pdf/2402.14583), arXiv, February 2024 (a critique)
- [INSEAD-led research team refutes criticism of landmark finding](https://www.insead.edu/news/insead-led-research-team-refutes-criticism-landmark-finding-decline-disruptive-science), INSEAD
- [Innovation by Displacement](https://arxiv.org/pdf/2512.03723), arXiv, December 2025
- [The development of Galois theory, chapters 2 and 3](https://mathshistory.st-andrews.ac.uk/Projects/Brunk/chapter-3/), Fiona Brunk, MacTutor History of Mathematics
- [Galois Lite, or How Euler Could Have Proved the Quintic is Unsolvable](https://www.cs.umd.edu/~gasarch/galios.pdf), Ian Stewart, 2010
- [Gödel's Incompleteness Theorems](https://plato.stanford.edu/entries/goedel-incompleteness/), Stanford Encyclopedia of Philosophy
- [The P versus NP Problem](https://www.claymath.org/wp-content/uploads/2022/06/pvsnp.pdf), Stephen Cook, Clay Mathematics Institute
- [Georg Ferdinand Ludwig Philipp Cantor](https://mathshistory.st-andrews.ac.uk/Biographies/Cantor/), MacTutor History of Mathematics
- [Alexander Grothendieck (1928–2014): Mathematician who rebuilt algebraic geometry](https://www.nature.com/articles/517272a), Nature, 2015
- [Robert Langlands: Far-Reaching Mathematics](https://www.ias.edu/ideas/2007/langlands-mathematics), Institute for Advanced Study, 2007
- [On Proof and Progress in Mathematics](https://arxiv.org/abs/math/9404236), William P. Thurston, Bulletin of the AMS 30 (1994)
- [What is good mathematics?](https://arxiv.org/abs/math/0702396), Terence Tao, Bulletin of the AMS 44 (2007)
- [Opinion 84: Bye-Bye Understanding, Hello Meta-Understanding](https://sites.math.rutgers.edu/~zeilberg/Opinion84.html), Doron Zeilberger, 2007
- [On the current debate about AI replacing mathematicians](https://www.wisdom.weizmann.ac.il/~oded/on-proofs.html), Oded Goldreich, August 2025
- [On the genesis of Robert P. Langlands' conjectures and his letter to André Weil](https://www.ams.org/journals/bull/2018-55-04/S0273-0979-2018-01609-1), Julia Mueller, Bulletin of the AMS 55 (2018)
- [Mathematics Subject Classification 2020](https://msc2020.org/), Mathematical Reviews and zbMATH
- [Why was Wantzel overlooked for a century?](https://www.math.wm.edu/~vinroot/Wantzel.pdf), Jesper Lützen, Historia Mathematica 36 (2009)
- [An application of Galois theory: (im)possibility of geometric constructions](https://www.math.ucdavis.edu/~efuchs/250A/250Aconstructions.pdf), Elena Fuchs, UC Davis lecture notes
- [New definitions in the OpenAI math papers](https://www.davidholmes.nl/odds-and-ends/openai-definitions/), David Holmes, Universiteit Leiden, October 2026, updated November 2026 (model-run analysis, not peer-reviewed)
- [Fine-Tuning BERTs for Definition Extraction from Mathematical Text](https://arxiv.org/abs/2406.13827), arXiv, 2024
- [Mathematics Subject Classification 2020](https://ems.press/doi/pdf/10.4171/NEWS/115/2), Dunne and Hulek, EMS Newsletter, March 2020
- [The Two Cultures of Mathematics](https://www.dpmms.cam.ac.uk/~wtg10/2cultures.pdf), W. T. Gowers, 2000
- [Assumption Digging in Euclidean Geometry](https://arxiv.org/pdf/2106.01419), arXiv, 2021 (quoting Bass, 2017, on theory building)
- [Abel Answers](https://cdn.ima.org.uk/wp/wp-content/uploads/2025/02/Abel-Answers-by-A.-Rice.pdf), A. Rice, Mathematics Today, 2024 (Abel's 1824 proof on the quintic)
- [The Riemann Hypothesis over Finite Fields: From Weil to the Present Day](https://arxiv.org/abs/1509.00797), arXiv, 2015 (history of the Weil conjectures and étale cohomology)
- *The Creative Mind: Myths and Mechanisms*, Margaret A. Boden, 2nd edition, Routledge, 2004; her three kinds of creativity as summarised in [On Creativity and Open-Endedness](https://arxiv.org/pdf/2405.18016), arXiv, 2024 (secondary)
- [Why Philosophers Should Care About Computational Complexity](https://arxiv.org/abs/1108.1791), Scott Aaronson, 2011 (discusses Gödel's 1956 letter to von Neumann)
- [AI Is Solving Math's Best Problems Faster Than They Can Be Replaced, Terence Tao Warns](https://decrypt.co/377818/ai-math-best-problems-terence-tao), Decrypt, September 2026 (secondary; reports Tao's Mathstodon posts)
- [Redefining Revolutions](https://arxiv.org/pdf/1810.07038), arXiv, 2018 (summarises the Crowe–Dauben debate and Gillies, *Revolutions in Mathematics*, 1992)
- [Deep Disagreement in Mathematics](https://arxiv.org/pdf/2210.16488), A. Aberdein, arXiv, 2022 (Crowe's later view)
  - [Olympiad-level formal mathematical reasoning with reinforcement learning](https://research.google/pubs/olympiad-level-formal-mathematical-reasoning-with-reinforcement-learning/), Hubert et al., Nature, 2025 (AlphaProof)
  - *Proofs and Refutations: The Logic of Mathematical Discovery*, Imre Lakatos, Cambridge University Press, 1976; see also [Philosophy of Mathematical Practice](https://iep.utm.edu/math-practice/), Internet Encyclopedia of Philosophy
  - *The Nature of Mathematical Knowledge*, Philip Kitcher, Oxford University Press, 1983
  - [Camille Jordan](https://mathshistory.st-andrews.ac.uk/DSB/Jordan.pdf), Dictionary of Scientific Biography, via MacTutor (Jordan's 1870 Traité and the development of group theory)
  - [A Comparative Review of Recent Researches in Geometry](https://arxiv.org/abs/0807.3161), Felix Klein, 1872 (the Erlangen programme, English translation)
  - [The Origins and Legacy of Kolmogorov's Grundbegriffe](https://arxiv.org/abs/1802.06071), Glenn Shafer and Vladimir Vovk, arXiv, 2018
  - [Reasons to believe](https://scottaaronson.blog/?p=690), Scott Aaronson, Shtetl-Optimized (poll responses on P versus NP)
- [The Philosophy of Mathematical Practice](https://plato.stanford.edu/entries/mathematical-practice/), Stanford Encyclopedia of Philosophy, 2026
- [Beyond Correctness: Toward Automated Novelty Verification with Lean 4](https://arxiv.org/pdf/2608.14669), arXiv, August 2026
- [Assessing the Creativity of LLMs in Proposing Novel Solutions to Mathematical Problems](https://arxiv.org/pdf/2410.18336), arXiv, 2024

### AI results and their status

- [AI Proved the Quasi-Riemann Hypothesis. What Happens Now?](https://quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019), Quanta Magazine, 19 October 2026
- [Dunn's Research Contributes to OpenAI's Proof of the Quasi-Riemann Hypothesis](https://math.gatech.edu/news/dunns-research-contributes-openais-proof-quasi-riemann-hypothesis), Georgia Tech School of Mathematics
- [Primes between 8th powers?](https://arxiv.org/pdf/2610.20058), Matt Visser, arXiv, October 2026
- [Learning more about Claude's mathematical capabilities](https://www.anthropic.com/news/riemann-zeta), Anthropic, 10 August 2026
- [Olympiad-level formal mathematical reasoning with reinforcement learning](https://research.google/pubs/olympiad-level-formal-mathematical-reasoning-with-reinforcement-learning/), Hubert et al., Nature, 2025
- [AlphaEvolve: A coding agent for scientific and algorithmic discovery](https://arxiv.org/abs/2506.13131), Novikov et al., arXiv, June 2025
- [Semi-Autonomous Mathematics Discovery with Gemini: A Case Study on the Erdős Problems](https://arxiv.org/abs/2601.22401), Feng, Trinh et al., arXiv, January 2026
- [Towards Autonomous Mathematics Research](https://arxiv.org/abs/2602.10177), Feng et al., Google DeepMind, arXiv, February 2026 (autonomy and significance levels; human-AI interaction cards)
- [AI co-mathematician: Accelerating mathematicians with agentic AI](https://arxiv.org/abs/2605.06651), Zheng et al., Google DeepMind, arXiv, May 2026
- [Google AI Co-Mathematician: DeepMind's Agentic Math Workbench](https://www.datacamp.com/blog/google-ai-co-mathematician), DataCamp, August 2026 (secondary; the Lackenby case)
- [Ten advances in mathematics and theoretical computer science](https://openai.com/index/ten-advances-in-mathematics/), OpenAI, August 2026 (Astra)
- [OpenAI's Astra solves 10 long-open math problems and publishes the proofs](https://siliconangle.com/?p=801014), SiliconANGLE, August 2026
- [OpenAI's New Astra Model Made 10 Math Advances](https://www.eweek.com/news/openai-astra-ai-math-results/), eWeek, August 2026
- [OpenAI's latest math breakthroughs commit research misconduct, experts say](https://www.scientificamerican.com/article/openais-latest-math-breakthroughs-commit-research-misconduct-experts-say/), Scientific American, 2026 (not opened; summarised from search results)
- [Terence Tao says the bottleneck in AI-assisted mathematics is understanding, not proofs](https://dev.to/breachprotocol/terence-tao-says-the-bottleneck-in-ai-assisted-mathematics-is-understanding-not-proofs-2lfa), DEV Community, 2026 (secondary; summary of his ICM lecture)
- [OpenAI Researcher Forced to Delete "Embarrassing" Tweet Claiming Huge Breakthrough](https://www.yahoo.com/news/articles/openai-researcher-forced-delete-embarrassing-110500126.html), Futurism via Yahoo News, October 2025
- [An amateur just solved a 60-year-old math problem—by asking AI](https://www.scientificamerican.com/article/amateur-armed-with-chatgpt-vibe-maths-a-60-year-old-problem/), Scientific American, April 2026
- [Transformation: AI's ability to 'autoformalize' proofs is changing math](https://www.quantamagazine.org/update/169054/), Quanta Magazine, November 2026
- [AI proof verification: Viazovska's sphere-packing proofs formalised](https://spectrum.ieee.org/ai-proof-verification), IEEE Spectrum, 2026
- [ternary-goldbach](https://github.com/calr3/ternary-goldbach), Lean formalisation repository, GitHub, 2026
- [Report on the ternary Goldbach formalisation with Claude Code](https://eu.36kr.com/de/p/4067629942707072), 36Kr, 13 November 2026 (secondary)
- [AI Agent Swarms as Researchers: Progress, Challenges, and Open Questions](https://arxiv.org/pdf/2609.35719), arXiv, September 2026
- [OpenAI's Navier-Stokes proof called into question](https://www.kcl.ac.uk/news/openais-navier-stokes-proof-called-into-question), King's College London, November 2026
- [AI helped uncover a counterexample to the Jacobian conjecture](https://sciencedaily.com/releases/2026/08/260804034634.htm), The Conversation via ScienceDaily, 5 August 2026
- [Small Counterexamples to the Gaussian Moments Conjecture](https://arxiv.org/pdf/2607.18186), arXiv, July 2026
- [Jacobian Conjecture: Making Sense of the AI-Assisted Mathematical Discovery](https://www.cs.utep.edu/vladik/2026/tr26-36.pdf), Zepeda-Rodriguez, Kreinovich and Phuong, UTEP technical report, 2026
- [Terence Tao on mathematics in the age of AI](https://www.simonsfoundation.org/?p=42971), Simons Foundation, 2026 (report of his ICM lecture)
- [Advancing mathematics by guiding human intuition with AI](https://doi.org/10.1038/s41586-021-04086-x), Davies et al., Nature 600, 2021
- [Deep Learning and Mathematical Intuition: A Review of (Davies et al. 2021)](https://arxiv.org/abs/2112.04324), Ernest Davis, arXiv, December 2021 (a critique)
- [AI gets a 'C–' on its hardest math test yet](https://www.scientificamerican.com/article/ai-gets-a-c-on-its-hardest-math-test-yet/), Scientific American, 10 June 2026
- [FrontierMath Tier 4 (v2)](https://epoch.ai/benchmarks/frontiermath-tier-4/), Epoch AI
- [Epoch classifies first AI solution as major advance in FrontierMath benchmark](https://cryptobriefing.com/epoch-frontiermath-major-advance-gpt6-astra/), Crypto Briefing, 2026 (secondary)
- [FrontierMath Erdős results](https://epoch.ai/benchmarks/frontiermath-erdos), Epoch AI, last updated 29 October 2026
- [In August, 25% of math preprints acknowledged AI use, up from 4% in April](https://epoch.ai/data-insights/math-preprints-disclosed-ai-use), Epoch AI, 18 September 2026
- [The Gold Rush in AI4Math: Where Are We Now?](https://arxiv.org/pdf/2608.24961), arXiv, August 2026 (disclosure-based; classified by a language model)
- [The Disclosure Tax: Why Mathematicians Are Quietly Avoiding "We Used AI"](https://www.math.wustl.edu/wp/wick/index.php/2026/07/08/the-disclosure-tax-why-mathematicians-are-quietly-avoiding-we-used-ai/), Wick blog, Washington University in St. Louis, July 2026
- [Large language models in math](https://public.websites.umich.edu/~pixton/llms_in_math_2026.pdf), Aaron Pixton, University of Michigan, August 2026
- [Use of AI in mathematical research: a guide for young mathematicians](https://math.mit.edu/~etingof/aiuse.pdf), Pavel Etingof, MIT, May 2026
- [Early Career Researcher Responses to AI in Math](https://arxiv.org/pdf/2610.40584), Anna Brandenberger, Hanna Mularczyk and Dora Woodruff, arXiv, October 2026 (informal survey)
- [A beginning for mathematics](https://www.daniellitt.com/blog/2026/9/13/a-beginning-for-mathematics/), Daniel Litt, 13 September 2026 (essay)
- [ByteDance Seed Prover Achieves Silver Medal Score in IMO 2025](https://seed.bytedance.com/en/blog/bytedance-seed-prover-achieves-silver-medal-score-in-imo-2025), ByteDance Seed, July 2025
- [Seed-Prover 1.5: Mastering Undergraduate-Level Theorem Proving via Learning from Experience](https://arxiv.org/abs/2512.17260), ByteDance Seed AI4Math, arXiv, December 2025
- [DeepSeekMath-V2: Towards Self-Verifiable Mathematical Reasoning](https://arxiv.org/abs/2511.22570), DeepSeek-AI, arXiv, November 2025
- [Kimina-Prover: Applying Test-time RL Search on Large Formal Reasoning Models](https://huggingface.co/blog/AI-MO/kimina-prover), Numina and Kimi teams, July 2025
- [Numina-Prover: Open-Source Vibe Proving for Informal Mathematics via Parallel Subagents](https://neurips.cc/virtual/2026/168437), Yang et al., NeurIPS 2026
- [Chinese AI cracks decade-old maths problem without human input](https://newsen.pku.edu.cn/PKUmedia/15474.html), Peking University, 13 April 2026
- [Can a Lightweight Automated AI Pipeline Solve Research-Level Mathematical Problems?](https://arxiv.org/abs/2602.13695), Meng et al., arXiv, February 2026
- [As AI solves maths puzzles faster than humans, mathematicians face uncertain future](https://www.thestar.com.my/tech/tech-news/2026/11/04/as-ai-solves-maths-puzzles-faster-than-humans-mathematicians-face-uncertain-future), The Star, 4 November 2026
- [Benchmarking AI on unsolved math problems](https://epoch.ai/latest/benchmarking-ai-on-unsolved-math-problems), Epoch AI, January 2026
- [Terence Tao: AI is ready for primetime in math and theoretical physics](https://academy.openai.com/ja/public/blogs/terence-tao-ai-is-ready-for-primetime-in-math-and-theoretical-physics-2026-03-06), OpenAI Academy, 6 March 2026
- [Will AI contribute as much as a co-author would today to a real research mathematics paper before Jan 1 2026?](https://manifold.markets/jacksonpolack/will-ai-contribute-as-much-as-a-coa-3a98e079ae52), Manifold (quotes Tao's 2023 prediction)
- [When will AI solve a Millennium Problem?](https://metaculus.com/questions/28536), Metaculus
- [AI Millennium problem by end of 2027: Manifold odds](https://tech-insider.org/ai-millennium-problem-manifold-odds-eoy-2027/), Tech Insider, October 2026 (secondary)
- [OpenAI's maths breakthrough and its water use](https://uz.kursiv.media/en/2026-09-09/openai-maths-problem-water-use/), Kursiv, 9 September 2026 (secondary; an estimate built on stated assumptions)
- [Numina-Lean-Agent: An Open and General Agentic Reasoning System for Formal Mathematics](https://arxiv.org/abs/2601.14027), Liu et al., arXiv, January 2026
- [AlphaProof Nexus](https://arxiv.org/abs/2605.22763), Google DeepMind, arXiv, May 2026; published in Science, October 2026
- [国内首次由AI自主解决数学开放问题并完成大规模形式化验证](https://www.stdaily.com/web/gdxw/2026-04/06/content_498203.html) (AI solves an open problem and completes large-scale formal verification), Science and Technology Daily, 6 April 2026 (Chinese)
- [国内首次实现AI自主解决数学开放问题](https://www.news.cn/tech/20260407/ed830b72512f4c609ec90b6825b01e14/c.html), Xinhua, 7 April 2026 (Chinese)
- [清华大学团队利用AI挑战两万页数学证明取得关键进展](https://www.stdaily.com/web/gdxw/2026-09/03/content_574652.html) (Tsinghua team uses AI on a 20,000-page proof), Science and Technology Daily, 3 September 2026 (Chinese)
- [丘成桐数学与人工智能实验室联盟成立](https://www.tsinghua.edu.cn/info/1182/128684.htm) (Yau alliance launched), Tsinghua University News, 14 October 2026 (Chinese)
- [丘成桐答问](https://www.tsinghua.edu.cn/info/1182/128741.htm) (Yau interview on the alliance), Tsinghua University News, October 2026 (Chinese)
- [面对AI冲击无需过度焦虑](https://www.ncsti.gov.cn/kjdt/xwjj/202610/t20261012_258095.html) (No need for undue anxiety over AI), Beijing Daily via National Center for Science and Technology Information, 12 October 2026 (Chinese)
- [丘成桐谈AI冲击数学:最兴奋,也是最危险的时代](https://www.huxiu.com/article/4896673.html) (Yau: the most exciting and most dangerous era), Zhishifenzi via Huxiu, 12 October 2026 (Chinese)
- [丘成桐与AI这三年](https://i.ifeng.com/c/8wtRaWGQIbU) (Yau and AI over three years), iFeng, 2026 (Chinese)
- [专访北大教授董彬](https://finance.sina.cn/stock/jdts/2026-11-05/detail-inixrunh9578785.d.html) (Interview with Dong Bin), The Paper via Sina, 5 November 2026 (Chinese)
- [丘成桐谈AI:不管黑猫白猫,先找到真理再说](https://www.huxiu.com/article/4904604.html) (Yau, Xi Nanhua, Luo Zhiquan and Reshetikhin roundtable), Fanpu via Huxiu, 11 November 2026 (Chinese)
- [守住对真理的好奇](https://www.peopleapp.com/column/30053576415-500007789696) (Keep curiosity about truth), Shing-Tung Yau, People's Daily, 17 November 2026 (Chinese)
- [Anthropic in IMO/Putnam/PutnamBench/Erdős?](https://leanprover-community.github.io/archive/stream/219941-Machine-Learning-for-Theorem-Proving/topic/Anthropic.20in.20IMO.2FPutnam.2FPutnamBench.2FErdos.20.3F.html), Lean Zulip, January 2026 (on whether Seed-Prover is open)

### The Riemann hypothesis claims

- [Riemann hypothesis: Has the world's most famous maths problem been cracked?](https://www.aljazeera.com/news/2026/11/21/riemann-hypothesis-has-the-worlds-most-famous-maths-problem-been-cracked), Al Jazeera, 21 November 2026
- [Mathematicians astounded by AI and human-written proofs of iconic Riemann hypothesis](https://www.nature.com/articles/d41586-026-03812-7), Nature, November 2026
- [The AI Riemann hypothesis proof is almost certainly true, independent mathematicians attest](https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/), Scientific American, November 2026
- [The stochastic parrots have apparently proved the Riemann Hypothesis](https://scottaaronson.blog/?p=10344), Scott Aaronson, Shtetl-Optimized, 20 November 2026 with later updates
- [The MIT Mathematician Who Verified Claude's Riemann Proof](https://www.youtube.com/watch?v=DHNFtd0yfds), interview with Andrew Sutherland, The Pretrained Pod, YouTube, 25 November 2026 (video)
- [The Invalidity of Alpöge's Proof of the Riemann Hypothesis](https://philarchive.org/archive/NIEIOT-2), PhilArchive, November 2026 (a critique; not peer-reviewed)
- [Two Riemann Hypothesis Proofs: Claude vs Masullo (2026)](https://www.effortlessmath.com/blog/riemann-hypothesis-two-proofs/), Effortless Math, November 2026 (secondary)
- [Masullo's 12-Year GRH Proof Hit by Flaws, Revision Underway](https://scimonitors.com/en/masullo-grh-proof-flaws-revision/), Science Monitor, November 2026 (secondary)

### Agent workflows and models

- [Aristotle: IMO-level Automated Theorem Proving](https://arxiv.org/abs/2510.01346), Harmonic, arXiv, October 2025
- [Aristotle, an AI theorem prover using Lean](https://researchseminars.org/talk/LT2026/39/), Alex Best, Lean Together 2026
- [Discussion thread for Aristotle API](https://leanprover-community.github.io/archive/stream/287929-mathlib4/topic/Discussion.20thread.20for.20Aristotle.20API.html), Lean Zulip, October 2025
- [From 67% to 97%: When Your Theorem Prover Proves the Wrong Theorem](https://gist.github.com/igorrivin/3d15a2ba02a6ef09a5ddee196805348e), Igor Rivin, GitHub gist, March 2026 (not peer-reviewed)
- [DeepSeek-Prover-V2](https://github.com/deepseek-ai/DeepSeek-Prover-V2), DeepSeek, GitHub
- [SWE-bench Verified leaderboard](https://www.vals.ai/benchmarks/swebench), Vals AI, archived 1 September 2026
- [zeta-lab](https://github.com/teal-sea/zeta-lab), open computational and Lean workbench, GitHub, 2026
- [Post on the zeta lab Lean result](https://co.linkedin.com/in/davidrhenao), David Henao, LinkedIn, 2026 (self-reported)
- [Short stories 2 - My new partners](https://www.maths.ox.ac.uk/node/86548), Kate Wenqi Zhu, Oxford Mathematical Institute, 25 November 2026 (video)
- [AI for Mathematics: open problems, a workflow, and what it leaves behind](https://www.maths.ox.ac.uk/node/86369), Kate Wenqi Zhu, Oxford Machine Learning and Data Science Seminar, 8 February 2027 (talk abstract)
- [A Deterministic Algorithm for Eigenvalue Separation in Tridiagonal Matrices](https://arxiv.org/abs/2611.21055), Kate Wenqi Zhu and P. Nie, arXiv, November 2026 (under review)
- [The Equational Theories Project: Advancing Collaborative Mathematical Research at Scale](https://arxiv.org/abs/2512.07087), Bolan, Tao et al., arXiv, December 2025
- [Akhil Mathew on AI and mathematical research](https://antieau.github.io/2026/08/10/akhil-mathew-ai.html), interview by Benjamin Antieau, 10 August 2026
- [ProofCouncil: An LLM Agent for Solving Open Mathematical Problems](https://arxiv.org/abs/2607.09474), Schmitt et al., arXiv, July 2026
- [math-research-process](https://github.com/Oisov/math-research-process), playbooks and record of a non-expert's AI-agent workflow, GitHub, 2026 (self-reported; read only in search summary)
- [Validating a Lean Proof](https://lean-lang.org/doc/reference/latest/ValidatingProofs/), Lean language reference manual
- [Riemann hypothesis Lean proof: what the checkers actually check](https://dev.to/axrisi/riemann-hypothesis-lean-proof-what-the-checkers-actually-check-31i6), DEV Community, November 2026 (secondary; summarises Kevin Buzzard's four questions)
- [RH Lean proof verification](https://math.mit.edu/~drew/grh/), Andrew Sutherland, MIT, updated 25 November 2026 (verification report and logs)
- [Shorter GRH proof verification](https://math.mit.edu/~drew/shortgrh/), Andrew Sutherland, MIT, 25–26 November 2026
- [Alpöge/Claude proof of the Generalized Riemann Hypothesis](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/), Michael Rubinstein, University of Waterloo, November 2026 (verification pages, and an AI-written working-draft exposition)
- [Formalizing zeta and L-functions in Lean](https://doi.org/10.46298/afm.15328), David Loeffler and Michael Stoll, Annals of Formalized Mathematics 1, 2025
- [Did you prove it?](https://leanprover-community.github.io/did_you_prove_it.html), Lean community
- [Lean Expert: 38 of OpenAI's \~290 Lean Theorem Files Don't State the Main Theorem](https://aiweekly.co/editors-blog/found-first-lean-expert-38-of-openai-s-290-lean-theorem-files-don-t-state-the), AI Weekly, 2026 (secondary; reports Kevin Buzzard's audit)
- [FrontierMath Erdős](https://arxiv.org/pdf/2609.25050), Tom Adamczewski and Thomas F. Bloom, arXiv, September 2026
- [Completion of the Liquid Tensor Experiment](https://leanprover-community.github.io/blog/posts/lte-final), Lean community blog, July 2022
- [Liquid Tensor Experiment repository](https://github.com/leanprover-community/lean-liquid), leanprover-community, GitHub
- [Aims and scope](https://afm.episciences.org/page/aims-and-scope), Annals of Formalized Mathematics
- [About the Archive of Formal Proofs](https://isa-afp.org/about/) and [submission guidelines](https://devel.isa-afp.org/submission/), Archive of Formal Proofs
- [Faithful Autoformalization via Roundtrip Verification and Repair](https://arxiv.org/abs/2604.25031), Amrollahi, Lopez and Barrett, arXiv, April 2026 (ICML 2026)
- [Beyond LLM Judge: Mechanical Verification for Agentic Autoformalization](https://arxiv.org/pdf/2610.20573), Anna Mei and Michael R. Douglas, arXiv, October 2026
- [A formal proof of the Kepler conjecture](https://arxiv.org/abs/1501.02155), Hales et al., Forum of Mathematics, Pi, 2017
- [Metamath 100](https://us.metamath.org/mm_100.html), Metamath (independent verifiers)
- [Efficient certified resolution proof checking](https://arxiv.org/pdf/1610.06984), Cruz-Filipe, Marques-Silva and Schneider-Kamp, arXiv, 2016
- [cake\_lpr: Verified Propagation Redundancy Checking in CakeML](https://link.springer.com/10.1007/s10009-022-00690-y), Tan, Heule and Myreen, Springer
- [PBLean: Pseudo-Boolean Proof Certificates for Lean 4](https://arxiv.org/html/2602.08692), Stefan Szeider, arXiv, 2026
- [Machine-Assisted Proofs (ICM 2018 Panel)](https://arxiv.org/pdf/1809.08062), arXiv, 2018
- [A Lean 4 Framework for the Radii Polynomial Method](https://arxiv.org/pdf/2610.02335), Fengyang Wang and Konstantin Mischaikow, arXiv, October 2026
- [Improving Analytic Constants via Interpretable AI-Guided Lean Proof Refinement](https://arxiv.org/pdf/2611.10961), arXiv, November 2026
- [Palomar Opens Registry for Lean-Verified Mathematics](https://letsdatascience.com/news/palomar-opens-registry-for-lean-verified-mathematics-ec8cddcc), Let's Data Science, August 2026 (secondary)
- [Comparator](https://github.com/leanprover/comparator), Lean FRO, GitHub
- [Lean Atlas: An Integrated Proof Environment for Scalable Human-AI Collaborative Formalization](https://arxiv.org/pdf/2604.16347), arXiv, April 2026
- [Faults in Our Formal Benchmarking: Dataset Defects and Evaluation Failures in Lean Theorem Proving](https://arxiv.org/html/2606.29493v1), arXiv, June 2026
- [A Lean 4 Verification Report for Completing the Arakawa–Moreau Conjecture](https://arxiv.org/pdf/2609.27952), arXiv, September 2026
- [LeanArchitect: Automating Blueprint Generation for Humans and AI](https://arxiv.org/abs/2601.22554), Zhu, Monticone, Avigad and Welleck, ITP 2026
- [Long-horizon autoformalization of a core theorem underlying MIP\* = RE](https://arxiv.org/pdf/2609.19814), arXiv, September 2026
- [First Proof, Second Batch](https://arxiv.org/pdf/2606.18119), Abouzaid, Srivastava et al., arXiv, June 2026
- [A Human Audit of OpenAI's AI-Generated Mathematical Proofs](https://arxiv.org/abs/2608.14673), arXiv, August 2026

### Training, governance and norms

- [Hugo Duminil-Copin's essay on AI and mathematics](https://www.quantamagazine.org/update/167798/), Quanta Magazine, 2026
- [Transformation: a weekly dispatch on math and AI](https://www.quantamagazine.org/updates/transformation/), Quanta Magazine (Terence Tao quote, 6 October 2026)
- [When disclosure rules are not enough: authorial warrant and judgment in AI-supported scholarship](https://arxiv.org/abs/2610.32574), Marcin Mirończuk, arXiv, October 2026
- [Artificial Intelligence (AI) editorial policy](https://www.springer.com/us/editorial-policies/artificial-intelligence--ai-/25428500), Springer Nature
- [arXiv announces new policy on ChatGPT and similar tools](https://blog.arxiv.org/2023/01/31/arxiv-announces-new-policy-on-chatgpt-and-similar-tools), arXiv blog, 31 January 2023
- [Generative AI in Publishing: An Editors' Panel on Ethics and Policies](https://arxiv.org/pdf/2610.10224), arXiv, October 2026
- [As AI enters the equation, how can maths be kept ethical and human?](https://www.irishtimes.com/science/2026/06/25/as-ai-enters-the-equation-how-can-maths-be-kept-ethical-and-human/), Irish Times, 25 June 2026 (on the Leiden Declaration)
- [Responsible release of AI-generated mathematics](https://agmai.org/general-sep29/), AGMAI, 29 September 2026
- [Explanations, Prompts, and Formalizations: Arguments for New Norms in LLM-Enabled Mathematical Research](https://arxiv.org/abs/2608.29401), Axel Boldt, arXiv, August 2026
- [Research repository arXiv will ban authors for a year if they let AI do all the work](https://techcrunch.com/2026/05/16/research-repository-arxiv-will-ban-authors-for-a-year-if-they-let-ai-do-all-the-work), TechCrunch, 16 May 2026
- [Millennium Prize Description and Rules](https://www.claymath.org/wp-content/uploads/2022/03/millennium_prize_rules_0.pdf), Clay Mathematics Institute
- [25 Fields Medal winners including Terence Tao sign declaration saying rapid AI proofs are harming math](https://officechai.com/ai/25-fields-medal-winners-including-terence-tao-sign-declaration-saying-rapid-ai-proofs-are-harming-math-in-severe-misalignment/), OfficeChai, September 2026 (report of "A Severe Misalignment of AI in Mathematics")
- [Mathematicians urge end to OpenAI collaboration](https://mezha.ua/en/news/mathematicians-urge-end-to-openai-collaboration-315962/), Mezha, October 2026 (report of the Association for Human Mathematics statement)
- [Association of Human Mathematicians now has over 600 members that have pledged to not use AI](https://officechai.com/ai/association-of-human-mathematicians-now-has-over-600-members-that-have-pledged-to-not-use-ai-or-work-with-frontier-labs/), OfficeChai, 25 October 2026
- [Generative artificial intelligence is infiltrating peer review process](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11077838/), PMC, 2024 (survey of journal and funder policies on AI in peer review)
- [Generative AI policies for journals](https://www.elsevier.com/en-au/about/policies-and-standards/generative-ai-policies-for-journals), Elsevier
- [Could your chatbot be stealing ideas from you? It's a thorny question](https://www.thestar.com.my/tech/tech-news/2026/09/11/could-your-chatbot-be-stealing-ideas-from-you-its-a-thorny-question), The Star, 11 September 2026
- ["Plainly dishonest": mathematician says OpenAI lied to him about training on his private chats](https://www.notebookcheck.net/Plainly-dishonest-mathematician-says-OpenAI-lied-to-him-about-training-on-his-private-chats.1395716.0.html), Notebookcheck, 10 September 2026 (secondary; Andreas Thom's account)
- [AI Bites the Hand That Feeds It](https://www.deeplearning.ai/the-batch/ai-bites-the-hand-that-feeds-it/), The Batch, DeepLearning.AI, 2026 (secondary; includes Tristan Buckmaster's account)
- [Two Mathematicians Demand Answers From OpenAI on Training Data](https://northeasttimes.com/?p=163102), Northeast Times, 2026 (secondary)
- [Is Your AI Stealing Your Ideas? Scientists Are Starting to Wonder](https://www.gadgetreview.com/?p=419723), Gadget Review, 2026 (secondary)
- [Can You Trust ChatGPT With Your Best Ideas? NYU Professor Says Think Twice](https://beincrypto.com/nyu-professor-chatgpt-ideas-openai-warning/), BeInCrypto, 2026 (secondary)
- [8 in 10 young mathematicians have considered changing career plans over AI](https://e.vnexpress.net/news/tech/tech-news/8-in-10-young-mathematicians-have-considered-changing-career-plans-over-ai-5140289.html), VnExpress, November 2026 (secondary; reports Business Insider on the MIT survey)
- [Calegari on Terence Tao's blog: mathematics has changed](https://pasqualepillitteri.it/en/news/29590/calegari-terence-tao-math-has-changed-ai), Pasquale Pillitteri, November 2026 (secondary)
- [Mehr als 1.000 Mathematiker verpflichten sich, bei ihrer Forschung auf KI zu verzichten](https://t3n.de/news/?p=1769673), t3n, October 2026 (German; on the Association for Human Mathematics)

## Appendix: Notable AI-assisted maths results {#appendix-notable-ai-assisted-maths-results}

*As of 26 November 2026.*

Twenty-four notable AI-assisted mathematics results, tagged by how they were checked. This is a selection, not an exhaustive list: it favours results with wide coverage or a public check, and leaves out hundreds of smaller ones, including most of OpenAI's 722 preprints. A verdict describes the evidence behind a claim, not its importance.

### The spectrum at a glance

The results run from AI finding work that already existed to AI producing new proofs of open problems. How much a person steered the work varies within each band.

| AI's contribution | What it did | Examples (verdict) |
| --- | --- | --- |
| Found existing work | Located published solutions to problems listed as open | GPT-5 and 10 Erdős problems (Misreported); 8 of Gemini's 13 Erdős results (Mixed) |
| Solved problems with known answers | Competition problems, graded or machine-checked | AlphaProof at IMO 2024; Gemini Deep Think and Aristotle at IMO 2025 (Established) |
| Formalised human proofs | Translated an existing proof into Lean, sometimes finding errors | Fermat's Last Theorem, sphere packing (Established); ternary Goldbach (Likely correct); Meta's 26 textbooks (Disputed) |
| Found new objects or bounds | Constructions and counterexamples that can be checked directly | AlphaEvolve, zeta zeros to 67.2% (Established); Jacobian counterexample (Likely correct); Astra's non-sofic group (Likely correct) |
| Proved open problems | New proofs of results nobody had proved | Quasi-Riemann, Riemann hypothesis, Yang–Mills existence, Erdős #1196 (Likely correct); Navier–Stokes (Disputed) |

Human involvement does not track the bands. The Riemann proof came from a mathematician working with Claude; the Gaussian moments counterexamples came from a model with no help after the first prompt.

### All entries, newest first

| Result | Type | Date | Formal check | Human review | Published as | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| VP ≠ VNP, Valiant's 1979 conjecture and an algebraic analogue of P ≠ NP: Claude, and separately OpenAI, hours apart ([Maths Spelled Out](https://www.matweb.cz/en/two-ai-labs-claim-to-have-proved-that-vp-is-not-vnp/), secondary) | New proof | 23 Nov 2026 | Lean for both ([DataCamp](https://www.datacamp.com/blog/claude-claims-proof-of-valiants-conjecture-vp-vs-vnp), secondary) | No human mathematician had checked either by 26 November; neither settles P versus NP | Papers and Lean code on GitHub | Under review |
| Riemann hypothesis, for the zeta function and Dirichlet L-functions: Levent Alpöge with Claude ([Scientific American](https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/)) | New proof | 20–21 Nov 2026 | Lean, about 17 million lines; certified by the Lean FRO and Mathlib Initiative; checked by Andrew Sutherland (MIT) with several independent kernels, a sandboxed rebuild, Comparator and elementary equivalents, with a published SHA-256 certificate ([verification page](https://math.mit.edu/~drew/grh/)); checked again by Michael Rubinstein (Waterloo); rechecked by independent kernels ([Aaronson](https://scottaaronson.blog/?p=10344)) | Nobody yet understands all its details, says its verifier Andrew Sutherland ([interview](https://www.youtube.com/watch?v=DHNFtd0yfds)); an AI-written working-draft exposition of the zeta-function case, prepared at Michael Rubinstein's request, leaves the key inequality unproved ([Rubinstein](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)); one critique calls its geometric layer vacuous ([PhilArchive](https://philarchive.org/archive/NIEIOT-2)) | Website note and Lean code; no paper | Likely correct |
| Existence of pure Yang–Mills theory: OpenAI ([secondary report](https://pasqualepillitteri.it/en/news/32547/openai-yang-mills-proof-confirmed-mass-gap-open)) | New proof, part of a Millennium problem | 10 Nov 2026 | Lean code submitted 28 Oct | Validated by a committee chaired by David Gross; the mass gap is not proved | Lean code and validation document | Likely correct |
| Disproof of the Exponential Time Hypothesis: OpenAI ([Interesting Engineering](https://interestingengineering.com/ai-robotics/openai-proofs-math-computing-physics)) | New proof | 26 Oct 2026 | Lean, a day after the written proof ([Towards AI](https://pub.towardsai.net/how-to-read-openais-latest-claims-about-waves-circuits-and-quarks-b91f8295ed4d)) | Review led by Russell Impagliazzo, Ramamohan Paturi and Ryan Williams | Proof materials released | Under review |
| Local smoothing conjecture in all dimensions: OpenAI ([Mezha](https://mezha.ua/en/news/openai-science-discoveries-316562/)) | New proof | 26 Oct 2026 | Lean, a day after the written proof | None reported | Written account and GitHub | Under review |
| Formalisation of Helfgott's ternary Goldbach proof: Charlie Reams with Claude Code ([AIbase](https://www.aibase.com/news/32317)) | Formalisation | Oct–Nov 2026 | Lean with no sorry, but conditional on four published numerical checks taken as hypotheses ([repository](https://github.com/calr3/ternary-goldbach)) ([Quanta](https://www.quantamagazine.org/update/169054/)) | Lists several errata in the published proof; Claude Code's role is reported only by news coverage | GitHub repository | Likely correct |
| Quasi-Riemann hypothesis: OpenAI ([Quanta](https://quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019)) | New proof | 6 Oct 2026 | 7/8 version in Lean; 11/12 version not yet | Experts largely agree it is correct; their write-ups are private | Preprints | Likely correct |
| 722 preprints from an internal model: OpenAI ([Visser](https://arxiv.org/pdf/2610.20058)) | Mixed | 6 Oct 2026 | About 42% claimed formalised | At least 3 withdrawn and 12 corrected; most below journal standard | Preprints on GitHub | Mixed |
| Formalisation of Fermat's Last Theorem: Anthropic ([Quanta](https://www.quantamagazine.org/update/169054/)) | Formalisation | Sep 2026 | About 13 million lines of Lean in 11 days; by November Anthropic said the same job took 30 hours ([Quanta](https://www.quantamagazine.org/update/169054/)) | Experts concluded it worked | Announcement | Established |
| Navier–Stokes blow-up with a smooth force: OpenAI, about 10,000 agents over 88 hours ([survey](https://arxiv.org/pdf/2609.35719)) | New proof (counterexample) | 8 Sep 2026 | 166-page manuscript with a Lean repository ([survey](https://arxiv.org/pdf/2607.07779)) | Neither confirmed nor refuted; a King's College London and Cambridge preprint finds the Lean version does not fully match the written proof ([KCL](https://www.kcl.ac.uk/news/openais-navier-stokes-proof-called-into-question)) | Manuscript and Lean code; OpenAI will not claim the prize | Disputed |
| Share of zeta zeros proven on the critical line raised from 41.6% to 67.2%: Claude ([Anthropic](https://www.anthropic.com/news/riemann-zeta)) | New bound | 10 Aug 2026 | Lean | Examined by outside experts Brian Conrey and Dan Goldston | Paper and research note | Established |
| Ten results on decade-old problems, including the first explicit non-sofic group: OpenAI's Astra ([OpenAI](https://openai.com/index/ten-advances-in-mathematics/)) | Mixed | 1 Aug 2026 | Lean for all ten ([eWeek](https://www.eweek.com/news/openai-astra-ai-math-results/)) | Humans wrote up the papers; experts found some results less novel than announced and accused OpenAI of reusing published work without credit ([Scientific American](https://www.scientificamerican.com/article/openais-latest-math-breakthroughs-commit-research-misconduct-experts-say/)) | 249-page paper and Lean files | Likely correct |
| Counterexample to the Jacobian conjecture in every dimension above two: Levent Alpöge with Claude Fable 5 ([The Conversation, via ScienceDaily](https://sciencedaily.com/releases/2026/08/260804034634.htm)) | New proof (counterexample) | Jul 2026 | Not reported; a short polynomial map that can be checked by direct calculation | Widely accepted in coverage; why its coefficients work is still unexplained ([UTEP technical report](https://www.cs.utep.edu/vladik/2026/tr26-36.pdf)) | Post on X | Likely correct |
| Small counterexamples to the Gaussian moments conjecture: ChatGPT, then Claude Fable 5, after being told of the Jacobian result ([arXiv](https://arxiv.org/pdf/2607.18186)) | New proof (counterexample) | Jul 2026 | Not reported; Claude supplied independent algebraic checks | None reported | Preprint | Under review |
| Formalisation of 26 maths textbooks: Meta ([Quanta](https://www.quantamagazine.org/update/169054/)) | Formalisation | May 2026 | Claimed | Found riddled with errors | Paper | Disputed |
| Erdős problem #1196 on primitive sets, open for 60 years: Liam Price, an amateur, with one GPT-5.4 Pro prompt ([Scientific American](https://www.scientificamerican.com/article/amateur-armed-with-chatgpt-vibe-maths-a-60-year-old-problem/)) | New proof | Apr 2026 | A Lean formalisation is reported by secondary coverage only | Checked and shortened by Terence Tao and Jared Lichtman, who found the model's opening move new for this problem | Post on erdosproblems.com, then a preprint | Likely correct |
| Formalisation of Viazovska's sphere-packing proofs in 8 and 24 dimensions: Math, Inc.'s Gauss ([IEEE Spectrum](https://spectrum.ieee.org/ai-proof-verification)) | Formalisation | Feb–Mar 2026 | Lean; over 200,000 lines for 24 dimensions | Built on a human project and blueprint; found a typo in the paper | Lean project | Established |
| 13 "open" Erdős problems: Gemini ([Feng et al.](https://arxiv.org/abs/2601.22401)) | Mixed | Jan 2026 | No | Experts judged 5 seemingly new and 8 already in the literature | Preprint | Mixed |
| "10 open Erdős problems solved": GPT-5 ([Futurism](https://www.yahoo.com/news/articles/openai-researcher-forced-delete-embarrassing-110500126.html)) | Literature find | Oct 2025 | No | Database maintainer: existing papers found, not new proofs | Social media posts, later deleted | Misreported |
| IMO 2025 gold standard: Harmonic's Aristotle ([Harmonic](https://arxiv.org/abs/2510.01346)) | Competition | Oct 2025 | Lean, 5 of 6 problems | The Lean check stands in for grading | Preprint | Established |
| IMO 2025 gold, 35 of 42 points: Gemini Deep Think ([Google DeepMind](https://deepmind.google/discover/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad)) | Competition | Jul 2025 | No, natural language | Graded and certified by IMO coordinators | Blog and published solutions | Established |
| IMO 2025 gold, 35 of 42 points: OpenAI ([Axios](https://www.axios.com/2025/07/21/openai-deepmind-math-olympiad-ai)) | Competition | Jul 2025 | No, natural language | Not officially entered or certified by the IMO | Announcement | Self-reported |
| 4×4 complex matrices multiplied with 48 multiplications; 11-dimensional kissing number raised to 593: AlphaEvolve ([arXiv](https://arxiv.org/abs/2506.13131), [IEEE Spectrum](https://spectrum.ieee.org/deepmind-alphaevolve)) | New construction | May 2025 | Automated evaluators; a developer rechecked the matrix algorithm in code ([36Kr](https://www.36kr.com/p/3299453439477768)) | Constructions can be checked directly | Preprint | Established |
| IMO 2024, three of five non-geometry problems: AlphaProof ([Google Research](https://research.google/pubs/olympiad-level-formal-mathematical-reasoning-with-reinforcement-learning/)) | Competition | Jul 2024 | Lean | Peer-reviewed | Nature paper | Established |

### How to read the tags

**Type**

- **New proof:** settles an open statement.
- **New bound or construction:** improves a known limit or finds an example that can be checked directly.
- **Formalisation:** a machine check of a proof humans already wrote.
- **Competition:** olympiad problems with known answers.
- **Literature find:** locates an existing solution.
- **Mixed:** a batch with several kinds of result.

**Verdict**

- **Established:** formally checked or certified by an outside body, with no open dispute.
- **Likely correct:** strong checks, but human understanding is incomplete or the result is partial.
- **Under review:** released, with independent review not yet reported.
- **Disputed:** a published critique or failed check is unresolved.
- **Mixed:** a batch with both sound and failed items.
- **Self-reported:** only the developer's own claim.
- **Misreported:** the claim did not match what happened.

The Yang–Mills, local smoothing and ternary Goldbach entries rest on secondary reports. Check the primary releases before citing them. The Erdős #1196 preprint was not opened; that entry rests on Scientific American's report.
