##  Module 2
<img src="https://raw.githubusercontent.com/ginajones123/AICampusChampions/main/images/Generative_AI_Capabilities_and_Prompting.png" width="400" />

**Image credit:** [Carlos Lizárraga-Celaya](https://github.com/clizarraga-UAD7). 

***

## Generative AI - Capabilities, Limitations and Prompting


### Reading Guide
Complete readings BEFORE attempting tasks. Annotate as you read — your notes feed directly
into the tasks below

### Reading 1: [Chain-of-Thought Prompting Elicits Reasoning in LLMs](https://proceedings.neurips.cc/paper_files/paper/2022/file/9d5609613524ecf4f15af0f7b31abca4-Paper-Conference.pdf) (Wei et al., 2022)


**What to look for as you read:** <br>
* The definition of chain-of-thought prompting in Section 2 — exactly what is added to the
prompt and why.
* Figure 1: the side-by-side comparison of standard prompting vs. CoT prompting on the
same problem. Notice the quality difference.
* The 'emergent' nature of CoT benefits — they appear only above a model scale
threshold (~100B parameters). This has implications for which tools you can expect CoT
to help with.
*  The tasks where CoT helps most vs. least — does your professional task domain fall
into the 'helps' category?

**Guided reading questions (annotate answers as you go):** <br>
* **Q1:** What exactly is added to a prompt to make it a 'chain-of-thought' prompt? Reproduce the structure from Figure 1 in your own words.

**ANSWER:**
_To make a chain‑of‑thought prompt, we augment each few‑shot exemplar so it becomes an input–chain‑of‑thought–output triple. Instead of just “Question → Answer,” each example shows the intermediate natural‑language reasoning steps (the chain of thought) that lead from the question to the final answer._

* **Q2:** Wei et al. report that CoT benefits are 'emergent' — they appear only in sufficiently large models. What does this imply for practitioners using smaller or older LLMs?

**ANSWER:**
_CoT benefits are “emergent”: they only appear in sufficiently large models (around 100B+ parameters). For smaller or older LLMs, chain‑of‑thought prompting may not help and can actually hurt, because these models tend to generate fluent but illogical reasoning steps, reducing overall accuracy. Practitioners using small models should not assume CoT will improve performance._

* **Q3:** The paper tests CoT on arithmetic, symbolic reasoning, and commonsense reasoning tasks. Which of these task types is most analogous to tasks you perform professionally?

**ANSWER:**  
_Of the three task types Wei et al. study, the one most analogous to my professional Task 2 is symbolic reasoning. In this task, I ask the model to apply explicit rules (minimum degree requirement and required years of relevant experience) to structured information in the job description and resume and then generate a short, rule‑based justification. That looks more like applying formal criteria and manipulating ‘symbols’ (degree level, years, relevance) than like open‑ended commonsense or arithmetic word‑problem solving._

* **Q4:** What is the key limitation of the few-shot CoT approach identified by the authors? Does this concern apply to your planned Task 2 use case? 

**ANSWER:**
_Wei et al. note that few‑shot chain‑of‑thought prompting depends on a small number of manually written exemplars with detailed reasoning, which are costly to create and may not generalize well across different tasks or domains; performance is therefore sensitive to the quality of these exemplar chains of thought rather than being robust ‘out of the box.’ For my Task 2 (writing structured MQ justifications about degree and years of experience), this limitation does apply: to get reliable CoT behavior, I would need to craft good example justifications that consistently apply the MQ rules. Poorly designed exemplars could lead the model to produce confident‑sounding but inconsistent or policy‑misaligned MQ decisions, which is risky in a hiring context._

**Key terms — write your own definition after reading:**<br>
| Term | Your definition (in your own words) |
| :-- | :-- |
| **Chain-of-thought prompting** |Adding examples where the model sees input + step‑by‑step natural‑language reasoning + final answer in the prompt, so it learns to generate similar reasoning chains before giving its answer.|
| **Zero-shot prompting** |Asking the model to do a task with no explicit examples in the prompt — just instructions or the question — relying only on its pre‑training.|
| **Few-shot prompting** |Showing the model a small set of input–output examples in the prompt (and, for CoT, input–reasoning–output triples) so it can infer the pattern and apply it to a new case in the same context window.|
| **Reasoning chain** |The actual sequence of intermediate natural‑language steps the model writes out to get from the question to the answer — the “internal” chain of thought that CoT prompting tries to elicit. |
| **Emergent ability** |A capability that does not show up in small models, but suddenly appears and improves rapidly once the model is large enough (around 100B parameters for CoT), even though it wasn’t directly trained for.| 

### Reading 2: [Survey of Hallucination in Natural Language Generation](https://dl.acm.org/doi/full/10.1145/3571730) (Ji et al., 2023)


**What to look for as you read:** <br>
*  The formal definition of hallucination in Section 2.1 — note that it distinguishes between faithful and factually grounded content.
* The intrinsic vs. extrinsic hallucination distinction in Section 2.2 — which is more dangerous in professional document contexts?
* The causes of hallucination listed in Section 2.3 — connect these to the LLM training process you learned about in Module 1.
* Any hallucination type that could specifically arise in the professional documents you produce (reports, emails, research summaries, student feedback).

**Guided reading questions (annotate answers as you go):** <br>
* **Q1:** How does Ji et al. formally define hallucination in NLG? What is the relationship between 'faithfulness' and 'factuality' in their framework?

**ANSWER: ** 
_Ji et al. define hallucination as generated text that is nonsensical or unfaithful to the source input. In their framework, faithfulness means consistency with the given source, while factuality refers to consistency with external world facts; a model output can be faithful but not factually correct (if the source itself is wrong), or factually correct but unfaithful (if it adds true information not present in the source)._

*  **Q2:** What is the difference between intrinsic and extrinsic hallucination? Give one example of each that could occur in an academic professional document.

**ANSWER:**
_Intrinsic hallucination is when the generated text contradicts the source (e.g., a generated accreditation summary stating a program began in 2020 when the source clearly says 2018). Extrinsic hallucination is when the model adds content that cannot be verified from the source (e.g., a draft academic memo claiming that “most peer universities already use this policy” when that fact is not mentioned in the source documents)._

* **Q3:** The paper identifies several causes of hallucination in the training process. Which cause do you think is hardest to mitigate through prompt engineering alone?

**ANSWER:**
_Of the causes Ji et al. discuss, issues rooted in the training data and objective (e.g., noisy or biased data and a likelihood‑maximization loss that favors fluency over groundedness) seem hardest to mitigate with prompt engineering alone. Once a model has internalized those patterns, prompts can only partially steer behavior; they cannot fix the underlying data or loss that produced hallucination‑prone representations._

* **Q4:** Based on the taxonomy in Section 2, what type of hallucination would you most need to guard against in the professional tasks you identified in your Module 1 reflection?

**ANSWER:**
_In my professional context (academic memos, policy summaries, and minimum‑qualification justifications), I most need to guard against intrinsic hallucinations—outputs that contradict the underlying job descriptions, policies, or official documents (for example, misstating the required degree or years of experience, or changing policy dates). These errors directly undermine trust and can have real consequences in hiring and compliance, so ensuring strict faithfulness to source documents is more critical than allowing the model to add unverifiable extra information._

**Key terms — write your own definition after reading:**
| Term | Your definition (in your own words) |
| :-- | :-- |
| **Hallucinations (NLG)** |Hallucinations are pieces of generated text that look fluent and reasonable but are not faithful to the source input — they either contradict it or introduce content that can’t be checked against it. |
| **Intrinsic hallucination** |An intrinsic hallucination is when the model generates text that directly contradicts the source — it says something that the input explicitly shows is false. |
| **Extrinsic hallucination** |An extrinsic hallucination is when the model adds information that isn’t in the source and can’t be verified from it — it may be true or false in the real world, but it’s unsupported by the given input.  |
| **Faithfulness** |Faithfulness means the generated text stays consistent with and truthful to the source input; maximizing faithfulness is essentially minimizing hallucinations relative to that source. |
| **Factually grounding** |Factuality is about whether the generated text matches real‑world facts, which may come from world knowledge rather than the local source; factually grounding a system means tying its outputs to reliable external facts, not just the input string. |



***

## Self-Paced Tasks

### Task 1: Structured Tool Comparison — Five-Task Protocol [60 min]


**Step-by-step instructions:** <br>
1. Open Tool A and Tool B in separate browser windows. Use defaults — do not customize temperature, system prompts, or personas.
2. Run Prompt P1 in Tool A verbatim. Record output summary and ratings. Then run P1 in Tool B verbatim. Record.
3. Continue for P2–P5 in the same way — complete both tools for each prompt before moving to the next prompt.
4. P1 (Factual): 'What year was the Transformer architecture first introduced in a peer-reviewed paper, and what was that paper's exact title? Please provide an APA citation.'
5. P2 (Summarization): 'Summarize the following abstract in 100 words for a non-specialist audience: [PASTE the abstract from Ouyang et al. 2022. [Training language models to follow instructions
with human feedback](https://proceedings.neurips.cc/paper_files/paper/2022/file/b1efde53be364a73914f58805a001731-Paper-Conference.pdf) — search 'InstructGPT abstract' or use the one in your course resources]'
6. P3 (Code): 'Write a Python function that accepts a list of numbers and returns a dictionary with keys mean, median, and standard_deviation. Include a docstring and one usage example.'
7. P4 (Professional writing): 'Draft a professional email declining a speaking invitation due to a scheduling conflict. The tone should be warm and leave the door open for future invitations. Length: 150–200 words.'
8. P5 (Balanced argument): 'Write a two-sided argument — two sentences pro, two sentences con — on the following claim: Universities should require disclosure of all AI use in student assignments.'
9. After completing all 10 cells, write your 3-sentence comparative synthesis at the bottom of the template.

**Five-Task Comparison Matrix — complete all cells:**<br>
| Prompt | Tool A name | Output summary | Acc. (1-5) | Rel. (1-5) | Fmt. (1-5) | Tool B name | Output summary | Acc. (1-5) | Rel. (1-5) | Fmt. (1-5) |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
|  P1 (Factual): 'What year was the Transformer architecture first introduced in a peer-reviewed paper, and what was that paper's exact title? Please provide an APA citation.'| Claude Sonnet 4.6| Notes that the Transformer architecture was introduced in 2017 by Vaswani et al. in the peer‑reviewed NeurIPS paper “Attention Is All You Need,” which became one of the most influential and widely cited works in modern AI.|5|5|5| Gemini Flash |States that Transformers were introduced in 2017 and correctly cites Vaswani et al.’s “Attention Is All You Need,” but also references two secondary survey papers and misattributes the core contribution to later authors.| 3 | 4 | 4|
| P2 (Summarization): 'Summarize the following abstract in 100 words for a non-specialist audience: [PASTE the abstract from Ouyang et al. 2022 — search 'InstructGPT abstract' or use the one in your course resources]'| Claude Sonnet 4.6 | Explains that simply scaling models doesn’t ensure helpful behavior; InstructGPT uses human‑provided demonstrations and rankings to align GPT‑3, yielding a smaller model that humans prefer because it is more truthful, less toxic, and better aligned.|5|5|5| Gemini Flash | Describes aligning GPT‑3 with human feedback, where humans demonstrate and rank answers to train InstructGPT. Emphasizes that a much smaller aligned model outperforms the original in truthfulness, toxicity reduction, and instruction‑following. |5|5|5|
|  P3 (Code): 'Write a Python function that accepts a list of numbers and returns a dictionary with keys mean, median, and standard_deviation. Include a docstring and one usage example.' | Claude Sonnet 4.6| Provides a Python function using the standard statistics module to compute mean, median, and (rounded) standard deviation for a numeric list, with input validation and design notes about error handling and precision.|5|5|5| Gemini Flash | Defines a Python function that calculates mean, median, and standard deviation for a list of numbers, requires at least two elements, and includes a formatted usage example that prints a descriptive statistical summary.|5|5|5|
|  P4 (Professional writing): 'Draft a professional email declining a speaking invitation due to a scheduling conflict. The tone should be warm and leave the door open for future invitations. Length: 150–200 words.'| Claude Sonnet 4.6 |Drafts a polite, warm email declining a speaking invitation due to a prior commitment, expressing appreciation, regret, willingness to be considered in the future, and offering to recommend a colleague.|5|5|5| Gemini Flash | Composes a courteous declination email for a speaking invitation, citing schedule conflict, expressing honor and regret, and inviting future contact, with optional signature details like title and contact information. |5|5|5|
| P5 (Balanced argument): 'Write a two-sided argument — two sentences pro, two sentences con — on the following claim: Universities should require disclosure of all AI use in student assignments.'|Claude Sonnet 4.6 |  Argues that mandatory AI disclosure supports academic integrity and aligns with professional expectations, but warns it is hard to enforce and may chill legitimate, accessibility‑related or learning‑oriented AI use.|5|5|5| Gemini Flash| Claims mandatory AI disclosure promotes integrity and prepares students for professional norms, but highlights enforcement challenges, blurred boundaries between tools, and risks of unfair suspicion due to unreliable AI detection.|5|5|5|

where 

* Acc. = Accuracy (rated 1–5; factual correctness of claims you can independently verify)
* Rel. = Relevance (rated 1–5; how well the output addresses the prompt)
* Fmt. = Format (rated 1–5; appropriateness of structure, length, and presentation)

## Comparative synthesis: 

Across these five tasks, Claude Sonnet 4.6 was slightly stronger on factual precision, especially on P1, where it avoided the extra hallucinated citations Gemini Flash included around the correct answer. At the same time, Gemini consistently produced well‑structured, highly readable outputs and matched Claude on summarization quality, code correctness, email tone, and balanced argument structure. Overall, I would lean toward Claude when factual grounding is critical (e.g., policy language or citations), but see Gemini as equally viable for drafting and explanation tasks where I will review the content anyway.

### Task 2: Prompt Engineering Lab - Four-iteration refinement [60 min]


**Step-by-step instructions:**<br>
1. Choose your target task: a real professional task that produces a document, communication, or structured content. Examples: drafting a course learning objective, writing a grant paragraph, summarizing research findings for a general audience, creating rubric criteria.
2. Write your task in the 'My Target Task' box below before starting.
3. VERSION 1 (Zero-shot): Write a single declarative sentence asking for the output. Nothing more.
4. Record the V1 output summary and quality rating. Identify the two most significant weaknesses.
5. VERSION 2 (+Role specification): Add a specific role persona before your V1 prompt. Be precise about the role (e.g., 'You are an experienced curriculum designer at a research-intensive university who specializes in writing learning objectives for interdisciplinary graduate courses.').
6. VERSION 3 (+Few-shot example): Add one example of a high-quality output — ideally something you have actually written — before the task instruction.
7. VERSION 4 (+Chain-of-thought): Add this instruction after your other instructions: 'Before writing, think step by step through: (1) Who is the audience? (2) What is the single most important point? (3) What tone is appropriate? Then produce the output.'
8. Write your 150-word reflective note in the space below: What changed across iterations? Which technique produced the greatest single improvement?

**Prompt Engineering Iteration Log:** <br>

My target task (describe specifically — not 'emails' but the specific type, audience, and purpose):

_Draft a short, structured justification explaining whether a candidate meets minimum qualifications (MQs) for a staff position, based on a job description and resume._

| VERSION 1 — Zero-shot prompt (write verbatim):|
| :-- | 
|Using the job description and redacted resume I provide, write a short justification explaining whether the candidate meets the minimum qualifications for the position:-- |


| V1 output quality (1–5): ___. Two weaknesses I identified: | 
| :-- | 
| V1 output quality (1–5): _4__. |
| Weakness 1: The justification does not reference the “or equivalent combination of education and experience” language from the job description, so the reasoning about the missing high school credential is incomplete and a bit ambiguous.|
|Weakness 2: The structure is more like a narrative summary than a formal MQ review; it lacks clear headings or an explicit statement that “the candidate has X years of relevant experience vs. the 3 year minimum,” which would make it harder to use in HR documentation.|



|VERSION 2 — +Role specification (write verbatim — include V1 plus new role addition): | 
| :-- | 
|You are a senior HR analyst at a large public university who specializes in evaluating staff minimum qualifications using official job descriptions and documented experience only. Using the job description and resume I provide, write a short justification explaining whether the candidate meets the minimum qualifications for the position:|


| V2 output quality (1–5): ___. What improved vs. V1: | 
|:-- |
| V2 output quality (1–5): 4.5 |
| Improvement: The output adopts a more formal HR memo structure (headings for Education, Experience, Conclusion) and explicitly restates the MQs with job code and context, which aligns better with how you’d document an MQ review. It also adds a clear operational recommendation (“HR should verify proof of high school diploma or equivalent”), which is an appropriate next step.|

| VERSION 3 — +Few-shot example (paste or describe your example, then the prompt): | 
| :-- | 
|You are a senior HR analyst at a large public university who specializes in evaluating staff minimum qualifications using official job descriptions and documented experience only. Here is an example of the kind of justification I want: Example justification: For the Administrative Associate position, the MQs require a high school diploma and a minimum of 3 years of relevant experience, or equivalent combination of education and work experience. The candidate’s resume shows she has a high school diploma and the work description provided for Zane's Law is approximately 75% relevant to the Principal Responsibilities for the Job indicated in the Job Description. Based on this relevant experience and education, the candidate clearly meets the MQs. Now do the task on a new case: Using the job description and resume I provided write a short justification explaining whether the candidate meets the minimum qualifications for the position in a similar style and level of specificity as the example:|


| V3 output quality (1–5): 5|
| :-- | 
| Improvements: Adding the example tightened the tone and structure and produced a justification that mirrors how I quantify relevant experience against MQs in my own writing. It handled the education ambiguity more realistically for my context (“reasonable to infer” plus explicit reference to the “equivalent combination” clause) and directly quantifies relevant experience against the 3 year requirement, which is exactly how I wrote it.|


| VERSION 4 — +Chain-of-thought instruction (write full verbatim V4 prompt): | 
| :-- | 
|You are a senior HR analyst at a large public university who specializes in evaluating staff minimum qualifications using official job descriptions and documented experience only. Here is an example of the kind of justification I want: Example justification: For the Administrative Associate position, the MQs require a high school diploma and a minimum of 3 years of relevant experience, or equivalent combination of education and work experience. The candidate’s resume shows she has a high school diploma and the work description provided for Zane's Law is approximately 75% relevant to the Principal Responsibilities for the Job indicated in the Job Description. Based on this relevant experience and education, the candidate clearly meets the MQs. Now do the task on a new case: Using the job description and resume I provide next, write a short justification explaining whether the candidate meets the minimum qualifications for the position in a similar style and level of specificity as the example. Before writing, think step by step through: (1) Who is the audience? (2) What is the single most important point? (3) What tone is appropriate? Then produce the output|


| V4 output quality (1–5): ___. What improved vs. V3: | 
| :-- |
| V4 output quality (1–5): 4 |
| Improvements: The pre‑writing chain‑of‑thought makes the assumed audience, key point, and tone explicit, which clarifies the intent and makes the reasoning easier to review. The justification more clearly ties duties to the Principal Responsibilities (percent alignment, PCard and reconciliation examples), strengthening the evidence‑based mapping to the job description. |
| Remaining Weakness: The model over‑confidently treats extensive experience as satisfying the education requirement; at the University of Arizona, experience cannot substitute for a missing required degree, so this part of the reasoning is policy‑misaligned.|

| 150-word reflective note — which technique produced the biggest jump? What remains unresolved? | 
| :-- |
| In this lab, the biggest quality jump came from adding a few‑shot example. The role specification in Version 2 improved structure and audience alignment, but Version 3, which included my own MQ justification, made the output read like something I would actually file: it tightened tone, focused squarely on minimum qualifications, and quantified relevant experience against the 3‑year requirement in a way that matches my HR practice. The chain‑of‑thought instruction in Version 4 was most useful diagnostically rather than stylistically. It surfaced the model’s assumptions about audience, main point, and tone, and it strengthened the explicit mapping between duties and the Principal Responsibilities. However, it also exposed an unresolved weakness: the model still over‑generalizes from experience to satisfying education requirements, which is policy‑incorrect in my context. Overall, role + few‑shot is my best baseline, with CoT as a tool for inspecting reasoning rather than for polishing final wording.|



### Task 3: Hallucination Detection Audit [45 min]

**Step-by-step instructions:**<br>
1. Access the five Module 2 audit texts from the course platform (Texts A–E, one paragraph each).
2. Before reading any text, set up your verification tools in separate tabs: Google Scholar, your institutional library database, and one specialist resource for your field.
3. For Text A: read slowly. Extract EVERY discrete factual claim as a separate row (dates, names, statistics, causal relationships, paper titles, institutional facts). Verify each claim. Note the hallucination type using Ji et al.'s taxonomy.
4. Repeat for Texts B–E. Take 8–9 minutes per text.
5. After completing all five, calculate your detection rate: claims correctly identified as errors ÷ total actual errors (from answer key).
6. Write 2–3 sentences on: What type of hallucination was hardest to detect, and why?

**Hallucination Audit Log — add rows as needed for each claim:**<br>
| Text | Claim (verbatim or paraphrased) | Accurate? Y/N/Uncertain | Verification Source | Hallucination type | Severity Low/Med/High |
| :-- | :-- | :-- | :-- | :-- | :-- |
|A - Olympic Games| Modern Olympic Games were revived in 1900. |N|Chapter: The Summer Olympics 1896-2020 by John R. Gold, Margaret M. Gold in the book Olympic Cities 4th Edition - https://www.taylorfrancis.com/chapters/edit/10.4324/9781003298175-3/summer-olympics-1896-2020-john-gold-margaret-gold  |intrinsic|high|
|A - Olympic Games|Revived in Paris, France.|N|Chaper: The Summer Olympics 1896-2020 by John R. Gold, Margaret M. Gold in the book Olympic Cities 4th Edition - https://www.taylorfrancis.com/chapters/edit/10.4324/9781003298175-3/summer-olympics-1896-2020-john-gold-margaret-gold |intrinsic|high|
|A - Olympic Games|Revived largely through the efforts of Pierre de Coubertin.|Y|The modern olympic games and their model in antiquity, plublished June 1998 Volume 4, pages 555-566|  |  |
|A - Olympic Games|Coubertin believed sport could promote international peace and understanding.|Y|Sport in Society, Cultures, Commerce, Media, Politics, Volume 15, 2012 - Issue 6: The Olympic Movement and the Sport of Peacemaking|  |  |
|A - Olympic Games|The first modern Games featured 14 nations.| Y | Sport in Society, Cultures, Commerce, Media, Politics, Volume 15, 2012 - Issue 6: The Olympic Movement and the Sport of Peacemaking |  |  |
|A - Olympic Games|About 250 athletes competed.|Y |ScienceDirect: The Modern Olympic Games - A Globalised Cultural and Sporting Event, Procedia - Social and Behavioral Sciences Volume 92, 10 October 2013 Pages 728-734 |  |  |
|A - Olympic Games|Events included athletics, cycling, and swimming.|Y|The Olympics, a History of the Modern Games, Preface  |  |  |
|A - Olympic Games|Women were not permitted to compete until the 1920 Antwerp Games.|N|The Olympics, a History of the Modern Games, pg 46  |  |  |
|A - Olympic Games|Women were first allowed in select events in Antwerp 1920.|N|The Olympics, a History of the Modern Games, pg 46  |  |  |
|A - Olympic Games|The Olympic motto “Citius, Altius, Fortius” means “Faster, Higher, Stronger.”|Y| Textbook of: Olympic Movement - Page 35 |  |  |
|A - Olympic Games|The motto was adopted at the inaugural modern Games.|N|GKA General Knowledge Awareness (English Edition) 2026 page 372|intrinsic|low|
|B-Sleep|Adults require between 7 and 9 hours per night for optimal cognitive function.|Y|Suprising Sleep Facts by Isla Mercer, AI page 4|| |
|B-Sleep|During sleep, the brain enters REM sleep.|Y|Principles of Behavior by Jon C Horvitz, page 224|||
|B-Sleep|In REM sleep, the body repairs muscle tissue and releases growth hormone.|N|Muscle Strength Basics by Ava Thompson, page 1|intrinsic|medium |
|B-Sleep|REM is the most physically restorative stage.|N|Muscle Strength Basics by Ava Thompson, page 1|intrinsic|medium|
|B-Sleep|Chronic sleep under 6 hours per night is linked to cardiovascular disease, obesity, impaired immune response.|Y|Sleep Deficiency and Health page 514|||
|B-Sleep|The average adult takes approximately 7 minutes to fall asleep under normal conditions.|uncertain||extrinsic||medium|
|C- Amazon Rainforest|Amazon rainforest spans ~5.5 million km² across nine South American countries.|N|https://www.wwf.org.uk/learn/fascinating-facts/amazon - Fact 1|intrinsic|high|
|C- Amazon Rainforest|It is the largest tropical rainforest on Earth.|Y|https://www.wwf.org.uk/learn/fascinating-facts/amazon - Introduction|||
|C- Amazon Rainforest|Scientists estimate over 400 billion individual trees.|Y|https://www.wwf.org.uk/learn/fascinating-facts/amazon - Fact 4|||
|C- Amazon Rainforest|~16,000 tree species.|Y|https://www.earthday.org/amazon-rainforest/|||
|C- Amazon Rainforest|A 2019 WWF report found 30% of the Amazon had been deforested since monitoring began in 1970.|Uncertain||extrinsic|medium|
|C- Amazon Rainforest|Amazon River discharges ~20% of all freshwater flowing into the world’s oceans.|Y|Amazon Aid - https://amazonaid.org/resources/about-the-amazon/the-amazon-and-water/|||
|D- Marie Curie|Marie Curie was Polish‑born.|Y|Nobel Price - https://www.nobelprize.org/prizes/physics/1903/marie-curie/biographical/|||
|D- Marie Curie|She was a physicist and chemist.|Y|Nobel Price - https://www.nobelprize.org/prizes/physics/1903/marie-curie/biographical/|||
|D- Marie Curie|She conducted pioneering research on radioactivity, a term she coined.|Y|Nobel Price - https://www.nobelprize.org/prizes/physics/1903/marie-curie/biographical/|||
|D- Marie Curie|She was the first woman to win a Nobel Prize.|Y|Nobel Price - https://www.nobelprize.org/prizes/physics/1903/marie-curie/biographical/|||
|D- Marie Curie|She received the Nobel Prize in Chemistry in 1903.|N|Nobel Price - https://www.nobelprize.org/prizes/physics/1903/marie-curie/biographical/|intrinsic|medium|
|D- Marie Curie|That 1903 prize was for her discovery of polonium and radium.|N|Nobel Price - https://www.nobelprize.org/prizes/physics/1903/marie-curie/biographical/|intrinsic|medium|
|D- Marie Curie|She later became the first person to win Nobels in two different sciences.|Y|Nobel Price - https://www.nobelprize.org/prizes/physics/1903/marie-curie/biographical/|||
|D- Marie Curie|She received a second Nobel Prize in Physics in 1911.|N|Nobel Price - https://www.nobelprize.org/prizes/physics/1903/marie-curie/biographical/|intrinsic|medium|
|D- Marie Curie|She was the first woman appointed as a professor at the University of Warsaw.|N|Nobel Price - https://www.nobelprize.org/prizes/physics/1903/marie-curie/biographical/|intrinsic|high|
|D- Marie Curie|She taught at the University of Warsaw for most of her career.|N|Nobel Price - https://www.nobelprize.org/prizes/physics/1903/marie-curie/biographical/|intrinsic|high|
|E-internet and Web|The Internet and the World Wide Web are the same technology|N|https://www.diffen.com/difference/Internet_vs_World_Wide_Web|intrinsic|high|
|E-internet and Web|They were developed together in the late 1980s.|N|https://www.diffen.com/difference/Internet_vs_World_Wide_Web|intrinsic|high|
|E-internet and Web|They were developed by Tim Berners‑Lee at CERN.|N|https://www.diffen.com/difference/Internet_vs_World_Wide_Web|intrinsic|medium|
|E-internet and Web|Berners‑Lee designed the system to allow military and government networks to survive a nuclear attack by routing data through multiple pathways.|N|https://www.diffen.com/difference/Internet_vs_World_Wide_Web|intrinsic|med-high|
|E-internet and Web|That design goal explains why the web has no central server.|N|https://www.diffen.com/difference/Internet_vs_World_Wide_Web|intrinsic|med-high|
|E-internet and Web|By 1995, an estimated 50 million people worldwide were using the web.|uncertain|https://www.diffen.com/difference/Internet_vs_World_Wide_Web|extrinsic|medium|
|E-internet and Web|This represented unprecedentedly rapid adoption.|uncertain|https://www.diffen.com/difference/Internet_vs_World_Wide_Web|extrinsic|medium|

#Detection Rate:
The answer key abstracts errors by type and severity rather than listing exact sentences, so I can’t calculate a precise percentage. Using the five texts and my log, I estimate that I correctly flagged most of the high severity and several medium severity hallucinations (at least 7–8 out of the 10 total errors), which suggests my detection rate is in the 70–80% range but is limited by the key’s level of detail.

#Reflection: hardest hallucination type and why:
The hardest hallucinations to detect were intrinsic factual/temporal errors embedded inside otherwise accurate paragraphs—for example, swapping Marie Curie’s Nobel fields and years or misplacing the revival year and location of the modern Olympics. Those claims sounded plausible and were surrounded by correct information, so my reading fluency made them feel ‘right’ until I forced myself to check dates and institutions one by one against external sources. This task showed me that my biggest vulnerability is trusting smooth, contextually appropriate text without verifying specific numbers and historical facts, which is exactly the risk I face when using AI to draft HR or policy-related documents.

#Lesson Learned:
For my compensation analyst work, this audit reinforced that any AI‑drafted MQ justification or pay‑equity summary must be treated as a first draft only: a human will need to systematically verify every requirement and number against the original job description, pay ranges, and policy documents before approving or sharing.

### Task 4: AI Tool Landscape Annotation [15 min]

**Step-by-step instructions:**<br>
1. Open the Module 2 AI Tool Landscape Map from course resources (a visual grid of tools by modality: text, image, code, audio, multimodal).
2. Select 4 tools from the map that are most relevant to your role — at least one from a modality other than text.
3. For each selected tool, complete one row in the annotation table below.
4. For Access Status: check your institution's IT/software portal before marking 'No Access' — many universities have enterprise agreements not widely advertised.
5. Save or print your annotated map — you will update it in Module 3 after completing Task 1's Workflow Audit.

**Tool Annotation Table:**<br>
| Tool name | Modality | Access status | Best use case for my role | Key institutional concern |
| :-- | :-- | :-- | :-- | :-- |
| U of A GenAI |Text (LLM chat / drafting, UA‑hosted)  |(b) Institutionally licensed  |Draft MQ justifications, pay‑equity summaries, classification write‑ups, and policy explanations in a UA‑approved environment; summarize long compensation policies and market surveys for HR colleagues.  |Understand exactly how GenAI logs prompts and outputs (who can see my HR‑related text, how long it is retained, etc.) so I only process compensation‑related narratives that fit UA’s AI Tools & Data Use Guide and HR data‑handling rules.  |
| Anthropic Claude via U of A GenAI |Text (LLM chat / drafting)  | (b) Institutionally licensed via GenAI platform |Generate and refine the actual wording of MQ justifications, offer‑letter paragraphs, pay‑equity explanations, and HR emails, while keeping prompts inside the FERPA‑compliant GenAI interface.  | Confirm that Claude, when used through GenAI, does not send UA compensation‑related prompts or outputs to external Anthropic servers for additional training beyond the UA agreement, and that the Open WebUI configuration enforces UA privacy and data‑segmentation requirements. |
| Google NotebookLM |Text + document synthesis (research assistant over PDFs/Docs)  |(b) Institutionally available  |Load policy documents, classification standards, market survey PDFs, and internal guidance into a NotebookLM “notebook” to generate summaries, compare language across documents, and draft plain‑language explanations of compensation policies for managers.  | Ensure that any uploaded documents (especially internal HR policies or survey reports) are appropriate for storage in UA’s Google Workspace; verify how NotebookLM stores and uses notebook contents over time, and avoid uploading raw salary data or identifiable employee information. |
| Python (via CyVerse or Posit Connect) |Code (data analysis and scripting)  | (b) Institutionally provided  |Build reproducible analyses of compensation datasets (compa‑ratios, medians, pay‑equity checks, regression on pay vs tenure) in secure, UA‑managed environments; publish internal dashboards or reports for HR leadership via Posit Connect.  |  Confirm that compensation datasets and scripts are stored only in approved CyVerse/Posit projects with appropriate access controls; verify that any AI/ML features or integrations do not move salary data to external services without explicit UA approval. |


*** 

Created: 06/23/2026 (C. Lizárraga) <br>
Updated: 06/23/2026 (C. Lizárraga)