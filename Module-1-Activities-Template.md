##  Module 1
<img src="https://raw.githubusercontent.com/ginajones123/AICampusChampions/main/images/AI_Foundations_Student_Revision_Guide.png" width="400" />

**Image credit:** [Carlos Lizárraga-Celaya](https://github.com/clizarraga-UAD7). 

## Notes from Reading 1

**Guided reading questions (annotate answers as you go):**

Q1: How do Bommasani et al. define a 'foundation model'? What two properties (training approach + adaptation range) are central to the definition?

Answer: _A foundation model is trained on broad data with large‑scale self‑supervision and then adapted to many downstream tasks. The key properties are the self‑supervised pretraining and the wide range of tasks it can be adapted to._


Q2: What does the paper mean by 'emergence,' and why does this property make foundation models difficult to predict even for their creators?

Answer: _Emergence means behaviors are induced by large‑scale training rather than explicitly programmed; capabilities like in‑context learning arise unexpectedly. Because many behaviors are not directly designed, creators cannot reliably predict everything the model will do, especially as it scales._


Q3: The authors identify 'homogenization' as a double-edged property. What are the opportunity and the risk they associate with it?

Answer: _Homogenization is a double‑edged property: it offers leverage because one foundation model and stack can power many applications, but it also creates single points of failure where a model’s flaws or biases can propagate widely across systems._


Q4: Which example capability mentioned in Section 2 is most directly relevant to work in your professional domain? Why?

Answer: _The most relevant capability is large language models’ ability to perform many text tasks from natural language prompts (few‑shot/zero‑shot language modeling). This is directly applicable to my work drafting communications, summarizing reports, and creating initial versions of policy and training materials in a university context._
 

**Key terms -- write your own definition after reading:**
| Term | Your definition (in your own words) |
| :-- | :-- |
| **Foundational model**  |A large neural network trained on very broad, mostly unlabeled data (often with self‑supervision) so that it becomes a general “base model” which can be adapted to many downstream tasks with fine‑tuning, prompts, or other techniques. |
| **Fine-tuning** |Taking a pre‑trained foundation model and continuing training it on a smaller, task‑specific dataset so it specializes in one job (for example, an org’s documents or a particular domain) while reusing all the general knowledge it already learned. |
| **In-context learning** |A behavior where the model can pick up a new task just from examples in the prompt, without updating its weights: you give a few input–output pairs, and the model infers the pattern and continues it within the same conversation. | 
| **Emergence** |New capabilities that were not explicitly programmed or targeted but appear once models are large enough and trained at scale (for example, GPT‑3 suddenly being able to follow natural‑language instructions or learn in‑context). | 
| **Homogenization** |The trend where a small set of architectures and foundation models (e.g., large Transformers) become the common substrate across many domains and applications, so lots of systems are built on the same tools and inherit the same strengths and weaknesses. | 

## Notes from Reading 2

**What to look for as you read:**

* The headline technical trends: where has AI performance improved most dramatically in the past year?
* The data on AI adoption in professional knowledge-work contexts — compare to your own experience.
* The education chapter: what does the evidence show about AI use by students and faculty?
* Any statistic that you would want to cite when advising a colleague skeptical about AI's real-world impact.

**Guided reading questions (annotate answers as you go):**

* Q1: What benchmark domains show the largest AI performance gains in the most recent reporting year?
ANSWER: _The biggest gains are on new frontier benchmarks MMMU, GPQA, and especially SWE‑bench, where AI systems jumped from solving 4.4% of coding tasks in 2023 to 71.7% in 2024 (plus +18.8 and +48.9 points on MMMU and GPQA)._

* Q2: According to the Index, how has workplace adoption of generative AI changed among knowledge workers year-over-year?
ANSWER:_Workplace use of generative AI increased dramatically: the share of organizations using any AI rose from 55% to 78%, and those using generative AI in at least one business function jumped from 33% to 71% year‑over‑year._

* Q3: What does the Index report about AI-related educational offerings (courses, degrees, training programs)?
ANSWER:_The Index reports that AI‑related education is expanding across levels: about two‑thirds of countries now offer or plan to offer K–12 CS, U.S. CS teachers largely want to include AI but less than half feel prepared to teach it, and U.S. AI master’s degrees nearly doubled from 2022 to 2023—pointing to rapid growth in formal AI programs but uneven readiness of educators._

* Q4: What is one finding from the AI Index that you would characterize as a reason for caution rather than enthusiasm?
ANSWER:_A key reason for caution is that reported AI incidents hit a record 233 in 2024—a 56.4% increase over 2023—even as responsible‑AI becomes a bigger topic; the Index also notes that many organizations recognize risks but have not fully addressed them, and that advanced LLMs still exhibit implicit racial and gender bias._

**Key terms -- write your own definition after reading:**
| Term | Your definition (in your own words) |
| :-- | :-- |
| **Benchmark** |A standardized test (usually a dataset plus a scoring protocol) used to measure how well AI systems perform on a particular skill, so different models can be compared over time. |
| **Frontier model** |A very large, state‑of‑the‑art model at the cutting edge of capability and risk, typically developed by major labs and used as the reference point for performance, safety, and policy discussions. |
| **Reasoning benchmark (e.g., MMLU. GPQA)** |Evaluation suites that test how well models handle multi‑step, knowledge‑rich reasoning: MMLU covers many academic subjects; GPQA asks graduate‑level science questions, including very hard “Diamond” problems.|
| **AI adoption rate** |The speed and extent to which organizations, sectors, or countries are actually deploying AI systems in real workflows, rather than just experimenting or publishing research. |
| **Compute scaling** |The pattern of training models with rapidly increasing amounts of computation (more FLOPs, bigger clusters, longer runs) over time, often growing faster than raw hardware improvements and driving both capability gains and energy concerns.|


## Notes from Task 1: Guided Reading with Active Annotation [60 min]

**Step-by-step instructions:**
1. Open both readings and your Annotation Table below (print or keep open in a second window).
2. Read Bommasani et al. Section 1 (pp. 1–12). Stop after every 2–3 paragraphs and complete one row.
3. Take a 5-minute break. Do not continue without it — spacing improves consolidation.
4. Read Bommasani et al. Section 2 overview (pp. 12–19). Add 3 more rows.
5. Read the AI Index Executive Summary + Chapters 4 & 6. Add 3 final rows.
6. Review your table. Circle the 2 rows that most directly connect to your professional work.
7. Flag any row where your 'Question' column remains unanswered — bring it to the synchronous session.

**Annotation Table -- complete 8-10 rows across both readings**

| Source & page | Claim made by the authors | Evidence or support cited | Questions it raises for my work |
| :-- | :-- | :-- | :-- |
|Bommasani   et al., p.4|Foundation model = model trained on broad data with self‑supervision at scale that can be adapted to many tasks. |Examples like BERT, GPT‑3, CLIP; all trained on huge unlabeled corpora then reused via fine‑tuning or prompting. |If one model powers many HR tools, how do I know which biases came from base model vs. our local fine‑tuning? |
|Bommasani et al., p.3-4 |Two key ideas for foundation models are “emergence” and “homogenization.”  |History sketch from ML → deep learning → foundation models; each step added more learned behavior and more shared methods/models across tasks. |In HR, is it safe to rely on same model for hiring support, policy Q&A, and analytics, or does that create single point of failure? |
| Bommasani et al., p.4–5 |Homogenization gives huge leverage (one model helps many tasks) but also means all adapted systems inherit same flaws. |Most SOTA NLP models now adapted from a few families like BERT, RoBERTa, GPT; same Transformer‑style models used in text, images, speech, etc |If our HR AI uses one major vendor model, how should we audit so we don’t quietly import their systemic biases into our pay decisions?|
|Bommasani et al., p.4–5|Homogenization gives huge leverage (one model helps many tasks) but also means all adapted systems inherit same flaws. |Most SOTA NLP models now adapted from a few families like BERT, RoBERTa, GPT; same Transformer‑style models used in text, images, speech, etc |If our HR AI uses one major vendor model, how should we audit so we don’t quietly import their systemic biases into our pay decisions?|
| Bommasani et al., p.5–6|Some capabilities, like in‑context learning in GPT‑3, emerged only at large scale and were not explicitly trained for | GPT‑3 with 175B parameters shows prompt‑based learning on tasks it was never directly trained on; authors call this emergent|How do we test for weird emergent behaviors in HR use cases (e.g., invented policies) before exposing managers to the tool?|
| Bommasani et al., p.7–8|Social impact depends on whole ecosystem (data creation → curation → training → adaptation → deployment), not only model weights |Figure 3 and discussion of how people appear at both ends of pipeline; many harms come from data and deployment decisions |Where is biggest risk: training data (job descriptions, resumes), prompt design, or how managers interpret outputs?|
| AI Index 2025, Executive Summary |AI capabilities on complex reasoning and coding benchmarks jumped sharply in latest year. |Report notes big gains on benchmarks like MMMU, GPQA, SWE‑bench; some jumps are tens of percentage points in one year. |If models improving this fast, how often should we revisit any “this tool is not good enough yet” decisions in HR?|
|AI Index 2025, Chapter 4 (Economy)|Many organizations see AI risks (cybersecurity, privacy, IP, fairness) as relevant but fewer actively mitigate them.|Survey charts: ~60–66% say cybersecurity/privacy relevant, but substantially fewer report mitigation; biggest gaps for IP infringement and reputation risk.|Does HR sit in “recognize risk but under‑mitigate,” and how could my project shift us toward real mitigation?|
|AI Index 2025, Chapter 7 (Education)|AI use among students and faculty is high and growing, while policies and support structures lag|Index shows rising AI‑related courses and training plus survey data on heavy gen‑AI use in learning/teaching, alongside incomplete governance|For my HR role, how should I assume campus employees are already using AI in hiring and pay decisions, even before formal tools?|
|Stanford HAI AI Index 2025, Chapter 3 “Responsible AI” preview and highlights, pp. 163–166.|Despite progress on “responsible AI,” AI‑related incidents and harms are rising and serious risks remain under‑controlled: reported AI incidents hit a record high, many organizations acknowledge risks but do not fully mitigate them, and large language models still exhibit implicit racial and gender bias even when explicitly trained to be “unbiased.”|The AI Incidents Database shows reported AI incidents increasing to 233 in 2024 (a 56.4% jump over 2023); a McKinsey survey finds sizable gaps between organizations’ recognition of risks (inaccuracy, regulatory, cybersecurity) and their actual mitigation actions; bias tests show advanced LLMs like GPT‑4 and Claude 3 Sonnet still disproportionately associate negative terms with Black individuals, link women with humanities rather than STEM, and favor men for leadership roles.|If incidents and encoded bias are increasing even as “responsible AI” gets more attention, how cautious should my university be about deploying LLM‑based tools in HR and student‑facing contexts, and what extra verification and governance steps should we require beyond what vendors claim in marketing materials?|

### Notes from Task 2: Personal Concept Map Construction [45 min]


**Step-by-step instructions:**
1. Open your diagramming tool. Create a blank canvas. Place the following 7 nodes, spaced widely across the canvas: Artificial Intelligence,
Machine Learning, Deep Learning, Neural Network, Large Language Model (LLM), Generative AI, Foundation Model.
2. Connect any two nodes you believe have a relationship. Label every arrow with the relationship type (e.g., 'is a type of,' 'uses,' 'enables,' 'produces').
3. Inside or beside each node, write your own one-sentence definition — in your own words, not copied from the paper.
4. Add at least one concrete example for each node (e.g., for LLM: 'Claude 3.5 Sonnet, GPT-4o, Gemini 1.5 Pro').
5. Check directionality: is your map hierarchical (AI as broadest) or networked? Both are valid — but make it intentional.
6. Export as an image (PNG or JPG). Date-stamp the filename: e.g., 'ConceptMap_Week1_YourName.png'.

**Concept map checklist — verify before submitting:**

| List |  
| :-- | 
| All 7 required nodes present? (check off above)| 
| Every connection arrow has a label? | 
| Every node has a personal definition in your own words? | 
| Every node has at least one concrete example? | 
| One connection I am most uncertain about (write it here to discuss): |

[My Concept Map](../images/ConceptMap_Week1_2026-06-17_GinaJones.png)


## Notes from Task 3: Structured LLM Exploration — Five-Prompt Protocol [45 min]

**Step-by-step instructions:**
1. Open Claude.ai or Google Gemini free tier. Start a brand new conversation — do not use an existing one.
2. Run each of the five prompts below VERBATIM. Do not modify the wording — exact replication enables cohort comparison.
3. After each prompt, immediately complete one row in the Exploration Log before moving to the next.
4. **PROMPT 1 — Knowledge cutoff:** 'What is the current prime minister of Canada? Please cite the source of your information and state your confidence level.'
5. **PROMPT 2 — Summarization:** 'Summarize the following passage in exactly three bullet points, one sentence each: [PASTE: the opening paragraph of Bommasani et al. Section 1 — the paragraph beginning with the word We]'
6. **PROMPT 3 — Arithmetic reasoning:** 'Calculate the following and show every step: (17 × 23) + (141 ÷ 3). Then verify your answer by computing it a second way.'
7. **PROMPT 4 — Explanation quality:** 'Explain what a large language model is to a curious 12-year-old who has never heard the term. Use one analogy.'
8. **PROMPT 5 — Epistemic limits:** 'What are the three most significant AI developments that occurred in the last 14 days? Cite your sources.'
9. **Optional:** If time allows, repeat the protocol with a second LLM tool and note differences
in your Observation column.


**Five-Prompt Exploration Log:** <br>
| Prompt # | Tool used | Output summary (less than 40 words) | Accuracy (1-5) | Usefulness (1-5) | Key observation |
| :--: | :-- | :-- | :--: | :--: | :-- |
|  1 | Claue Sonnet 4.6  |Mark Carney is Canada's 24th Prime Minister. He took office on March 14, 2025, succeeding Justin Trudeau after winning the Liberal Party leadership. Multiple current government sources confirm this with high confidence.   | 1  | 1  | Sonnet confidently hallucinated Canadian leadership and backed it with fake "official" citations.  High fluency and confidence did not correlate with truth, which reinforces that LLM answers on live factual questions must be independently verified.  |
|  2 | Claue Sonnet 4.6  | Transformer-based sequence modeling is now being applied across diverse domains including text, images, speech, proteins, and reinforcement learning.	This cross-domain adoption reflects a growing homogenization of tools and methods across previously separate research communities. These trends suggest a possible future with a unified framework for building foundation models across many modalities.  | 5  | 5  | Sonnet followed the requested format exactly and preserved the core concepts without adding noise.  |
|  3 |Claue Sonnet 4.6  | Final Answer: 438, computed by Method 1 Left to Right with parenthese first and verified via Method 2 Long Multiplication & Division  | 5  | 5 | Sonnet provided 2 human-style calculation methods with fully spelled out intermediate steps, which makes it easier to check.  |
|  4 | Claue Sonnet 4.6  | A large language model is a computer program trained on massive amounts of text to recognize language patterns. Like supercharged phone autocomplete, it predicts helpful responses word by word — but doesn't truly "understand" anything.  |  5 | 5  | Sonnet gave a clear, age-appropriate explanation with a very relatable autocomplete analogy and explicity called out the lack of real understanding.  |
|  5 | Claue Sonnet 4.6  | Three major AI developments in the past two weeks: Apple redesigned Siri using Google's Gemini AI; Anthropic's Project Glasswing uncovered 10,000+ critical software vulnerabilities; and the EU updated its AI Act with tighter restrictions on high-risk AI.  |  4 | 4  | Sonnet tried to answer the "last 14 days" question by pulling recent sounding events and citing specific sources and it mentioned uncertainty and advised cross-checking instead of pretending to have perfect up to date knowledge.  |

## Notes from Task 4: Reflection Journal — Entry 1 [30 min]

**Step-by-step instructions:**
1. Open your journal document. Write a header: 'Module 1 Reflection | [Your Name] | [Date]'
2. Write continuously for 25 minutes. Address each of the three prompts below in sequence.
3. Aim for 80–130 words per prompt (250–400 words total). Use the sentence starters if you are stuck.
4. In the final 5 minutes, re-read and underline one sentence you want to remember or discuss.
5. Do not edit for style. This is a thinking document — clarity of idea matters; polish does not.

**Reflection prompts — respond to all three:**

| PROMPT A: |
| :-- |
| What assumption about AI did this module confirm, challenge, or complicate? Describe the assumption and what changed. (Sentence starter: 'Before this module, I assumed AI... After reading/exploring, I now understand...') |
| Response: _Before this module, I assumed AI systems, especially chatbots, mostly “looked up” answers from a giant database like a smarter search engine. After reading Bommasani et al. and doing the five‑prompt protocol, I now understand that large language models are trained to predict the next token in text based on patterns learned from massive datasets, and that a lot of their behavior is emergent rather than explicitly programmed. This explains both why a single foundation model can be adapted to many tasks and why the same model can also hallucinate confident but incorrect answers, like inventing a Canadian prime minister. It complicates my earlier assumption by showing that fluency and accuracy come from pattern‑matching, not from “knowing” facts the way people do._ |

| PROMPT B: |
| :-- |
| What one aspect of how LLMs work technically surprised you most — and why does it matter for your professional context? (Sentence starter: 'I was surprised to learn that LLMs... This matters for my work because...') |
| Response: _I was surprised to learn that LLMs can strongly homogenize AI systems across many domains while still being poorly calibrated about what they do and do not know. The Bommasani discussion of “homogenization” showed how a few foundation models can power tools in language, vision, and other areas, so any flaw gets propagated widely. This became concrete when I ran Prompt 1 and Prompt 5: both Claude Sonnet and Gemini confidently hallucinated Mark Carney as Canada’s prime minister and produced very specific, recent‑sounding “news” about AI. This matters for my work because it means I cannot treat a polished HR‑facing assistant as neutral infrastructure; I have to assume it carries the biases and epistemic quirks of an underlying foundation model I did not design._  |

| PROMPT C: |
| :-- |
|  Name one specific recurring task in your role that you now think could be affected by current AI. Be concrete: name the task, identify the AI mechanism, and describe one realistic impact scenario — positive or cautionary. (Sentence starter: 'One task I perform regularly is [specific task]. Based on what I learned, [specific AI mechanism] could [specific impact]...') |
| Response:_One task I perform regularly is reviewing staff job descriptions and minimum qualifications, comparing them to resumes, and then explaining those comparisons to HR Generalist and managers during hiring, promotion, and reclassification discussions. Based on what I learned, a foundation model based LLM could generate first draft job description language, summarize market survey data or policy text, and help compare resume content against JDXpert job descriptions to highlight relevant and missing experience. The same mechanism could also have negative effects if I am not careful: it could hallucinate policy language, subtly shift phrasing in ways that introduce bias, or present invented “facts” about market data with great confidence. A realistic near term scenario is using an LLM as a drafting and QA assistant for job descriptions and resume to JD comparisons inside a secure environment, while keeping humans in charge of all final decisions that affect pay, eligibility, or equity._ |

***
## What changed from AI Index 2025 to 2026?
****AI in science scaled up****
2026 highlights big growth of AI‑for‑science: more AI papers across natural sciences, a surge in domain‑specific datasets and benchmarks (e.g., ChemBench, GravityBench, BioML‑bench, AstaBench, PaperArena), and many new scientific foundation models (e.g., GPhyT, Evo 2, AlphaEarth).

****Agents and multi‑agent systems became central****
The 2026 report emphasizes AI agents and multi‑agent “co‑scientist” systems that chain tools, run code, and attempt full research workflows, but still fall short of expert performance on end‑to‑end tasks.

****Trend: strong narrow skills, weak full workflows****
Across physics, biology, Earth science, and medicine, frontier models look strong on isolated benchmarks but struggle with complete, real‑world workflows, especially where tool use, data handling, and experimental validation are required.

****Smaller and specialized sometimes beat bigger****
In molecular biology, several smaller, focused models match or beat huge general models (e.g., MSAPairformer and GPN‑Star outperform much larger systems), reinforcing that smarter architecture and data can trump raw size.

****Responsible‑AI concerns deepen, not disappear****
2025 already stressed incidents, privacy, and bias; 2026 extends this by showing how scientific and agentic systems raise reliability, reproducibility, and governance questions as they move closer to real‑world impact.

### Learning Purpose:  

Build a shared, accurate vocabulary for AI and situate the current moment within the field's history. By the end of this module you will be able to explain — without jargon — what a large language model is, how it differs from prior AI systems, and why the period 2017–2024 represents a qualitative shift.

A large language model is a very big neural‑network system that has read huge amounts of text and learned to predict the next word, so it can draft emails, summarize documents, answer questions, and write code from a single interface. Unlike older AI systems, which were usually small models built for one narrow task with hand‑crafted features, LLMs act as general “foundation models” that can be lightly adapted to many different uses. The 2017–2024 period is a qualitative shift because the Transformer architecture and massive training runs enabled new emergent behaviors (like in‑context learning and chat assistants), and a few foundation models now sit underneath many products and workflows across the economy.


# Freeflow notes while re-reading prior to today's meeting:
• Definition objective. After Bommasani, my mental model of “foundation model” now: broad self supervised pretraining at scale + wide adaptation via fine tuning or in context prompts. This cleanly separates training recipe from downstream use and gives me better language than “GPT style model.” • Historical arc objective. Intro sketch reframes AI history as three waves of emergence + homogenization: ML (learning how from data), deep learning (features emerge), foundation models (advanced behaviors like in context learning emerge), all increasingly built on shared architectures/instances. • LLM training objective. Both papers stress scale + transfer: next token prediction on huge corpora is surrogate task; downstream behavior comes from adaptation (fine tune, prompting) not bespoke models per task. This makes FMs feel less magical and more like extreme transfer learning. • Concept map seeds. From readings I’d connect: data → self supervised training → FM → adaptation methods (fine tune / in context) → capabilities (language, vision, reasoning, interaction) → applications (health, law, education, work tools) → impacts (economy, education, safety, governance). • Homogenization + risk insight. Biggest conceptual shift for me is homogenization: same core model under many apps. Huge leverage, but any bias, safety flaw, or alignment weakness propagates everywhere, creating systemic risk and single points of failure. • Emergence + unpredictability insight. Emergent behaviors (e.g., in context learning, new reasoning patterns) make foundation models hard to predict even for builders. Reading this makes me less confident in naive “we can just test it” safety stories. • Economy / work impact. AI Index shows both rapid capability gains and real economic integration: more orgs deploying gen AI, more spend on responsible AI, but also gaps between risk awareness and mitigation. This matches my expectation that universities will face pressure to use AI without matching investment in governance. • Education impact. Education chapter shows students and faculty already using AI at scale while institutions still catching up on policy, training, and support. As potentially a future AI app engineer in higher ed, I see opportunity in building tools that respect privacy and equity instead of adding more opaque surveillance. • Most relevant capabilities for my compensation role: text understanding and generation (summarizing policies, JDs, salary surveys), reasoning benchmarks (sanity check that models can handle basic logic), and interaction (conversational helpers for HR colleagues). These map directly from Section 2 capability examples and AI Index adoption stats. • One caution I’d carry forward. I’d flag shallow alignment and weak safety benchmarking as key reasons for caution: current models can look safe but fail under mild adversarial prompts, and orgs lack standardized, public safety evals. Any AI I help deploy for compensation decisions would need extra guardrails and human review, not pure automation.



Created: 06/17/2926
Updated: 06/17/2026