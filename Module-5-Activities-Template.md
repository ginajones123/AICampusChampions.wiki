##  Module 5
<img src="https://github.com/ginajones123/AICampusChampions/blob/main/images/AI_Governance_Student_Revision_Notes.png" width="400" />

**Image credit:** [Carlos Lizárraga-Celaya](https://github.com/clizarraga-UAD7). 

***


## AI Governance, Policy, and Responsible Use at the University

***

| Information | Description |
| :-- | :-- |
| Duration | 1 h synchronous + 3 h independent = 4 h total |
| Learning Purpose |  Develop the capacity to evaluate AI governance frameworks at institutional, national, and international levels — and to make reasoned, evidence-grounded judgments about AI policies appropriate for your specific university context. You move from passive policy consumers to active policy evaluators and shapers. |

## Before You Begin — Pre-Module Checklist
* Download the NIST AI RMF 1.0 Core or read [the online version](https://airc.nist.gov/airmf-resources/airmf/).
* Download the UNESCO Recommendation on the Ethics of AI Executive Summary (4 pages): [unesdoc.unesco.org/ark:/48223/pf0000381137](unesdoc.unesco.org/ark:/48223/pf0000381137).
* Access [three peer institution's AI policies from the course platform's policy library](https://github.com/UA-AI2S/AI-Champions/wiki/AI-Tools--&-Tutorials#examples-of-ai-and-genai-policies-from-across-us-higher-education). Select peer institutions comparable to yours in [Carnegie Classification](https://carnegieclassifications.acenet.edu/) and sector (R1, liberal arts, community college, etc.).
* Confirm [your institution's current AI policy or interim guidance](https://github.com/UA-AI2S/AI-Champions/wiki/AI-Tools--&-Tutorials#university-of-arizona-responsible-ai) — have the URL or document title ready for Task 3's citation.
* Review the Module 5 Scenario Set (three contested AI policy questions — choose one for [Task 3](https://github.com/UA-AI2S/AI-Champions/wiki/Module-5:-AI-Governance#task-3-ai-policy-position-paper--300-words-30-min)).
* Have your Module 3 Workflow Canvas available — you will build on it in Task 4's unit policy draft.

## Learning Objectives for This Module
1. Evaluate three peer institution AI policies using a six-dimension rubric, identifying the strongest provision and most common gap across all three.
2. Apply NIST AI RMF and UNESCO principles to at least three specific scenarios in your institutional context.
3. Formulate a 300-word evidence-grounded position on a contested AI policy question, acknowledging and rebutting the strongest counterargument.
4. Draft a practical 150-200 word AI Acceptable Use Guideline for your specific unit, team, or course.
5. Distinguish between principles-based and rules-based governance approaches and assess the trade-offs of each for higher education.

***

## Reading Guide
Complete readings BEFORE attempting the tasks. Use the guided questions as you read —
your annotations feed directly into the task templates below.



### Reading 1: [NIST Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) Core (2023)


|  | Description  |
| :-- | :-- |
| **Citation:** | National Institute of Standards and Technology (2023). Artificial Intelligence Risk Management Framework (AI RMF 1.0). NIST AI 100-1. U.S. Department of Commerce. https://doi.org/10.6028/NIST.AI.100-1 |
| **Assigned section** | The 2-page AI RMF Core (the GOVERN / MAP / MEASURE / MANAGE functions), Fig 5 in Section 5,  pp 20-21. If the image in not clear enough, you can browse the descriptions of each function that follow (skipping Tables 1-4). There is an online version of the [AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) if interested, and you can also find some [Use Cases Examples](https://airc.nist.gov/airmf-resources/usecases/) |
| **Estimated reading time** | ~20 minutes (document is dense — read slowly) |
| **Why this matters** | The NIST AI RMF is the primary U.S. federal framework for organizational AI risk management. It is sector-neutral and designed to be adaptable to universities. Understanding its four-function structure (GOVERN, MAP, MEASURE, MANAGE) gives you a vocabulary for evaluating institutional AI policies — and identifying when a policy covers only some functions while ignoring others. |

**What to look for as you read:** <br>
* The four GOVERN-MAP-MEASURE-MANAGE functions: what is each function responsible for? Note that GOVERN provides the organizational foundation; the other three operate iteratively on specific AI systems.
* The distinction between 'AI risks' and 'AI trustworthiness properties' — NIST lists properties including accuracy, explainability, fairness, privacy, reliability, safety, security, and transparency. Which of these does your institution's current AI guidance address?
* The concept of 'AI actors' — NIST identifies multiple roles (designers, developers, deployers, users, affected parties). Which actor role best describes your professional relationship to AI tools at your institution?
* What the framework does NOT specify: NIST intentionally does not prescribe specific technical solutions or mandate particular governance structures. This principles-based approach has trade-offs — identify one advantage and one limitation.

**Guided reading questions — annotate answers as you go:** <br>
### * **Q1:** The NIST AI RMF organizes risk management into four functions: GOVERN, MAP, MEASURE, MANAGE. What does each function cover, and what happens in an organization that has only implemented GOVERN (written policies) without MAP or MEASURE?

### ANSWER:  
**GOVERN:** Sets **overall AI governance** — roles, policies, risk appetite, accountability, documentation expectations, and culture of responsible AI across the institution.<br><br>
**MAP:** Identifies **where and how AI is used**, which systems, data types, affected populations, and context-specific risks and impacts (including social and equity impacts).<br><br>
**MEASURE:** Develops and runs **tests and metrics **to evaluate trustworthiness properties (valid/reliable, safe, secure, fair, etc.), and monitors risks over time using TEVV processes.<br><br>
**MANAGE:** Decides and executes **risk responses** (mitigate, recalibrate, restrict, or retire systems), plus incident handling, escalation, and continuous improvement.<br><br>

If an organization only implements GOVERN:
* Policies exist on paper, but nobody has a **current inventory of AI uses (MAP)** or systematic evidence about system behavior (MEASURE).
* Risk becomes **performative**: lots of guidelines and “principles,” but decisions about tools, student services, or HR systems rely on vendor claims and anecdotes instead of structured mapping and measurement, so harmful systems can be deployed while technically “complying” with policy.

### * **Q2:** NIST lists seven trustworthiness properties for AI systems. Which three are most relevant to AI used in student-facing services at a university, and why?

### ANSWER:
NIST’s seven properties: valid/reliable, safe, secure/resilient, accountable/transparent, explainable/interpretable, privacy-enhanced, fair with harmful bias managed.

For student-facing services, the three I’d highlight:

**Fair with harmful bias managed**

* Student-facing AI (advising, tutoring, flags, resource referrals) can silently reinforce inequities if it treats some groups as more or less “at risk” or “capable” based on biased patterns.

* Managing harmful bias is central to avoiding disparate impact on first‑gen students, minoritized groups, disabled students, etc., especially in systems that influence opportunities or interventions.

**Privacy‑enhanced**

* These tools inevitably touch education records, grades, advising notes, and possibly disability or financial information, which raises FERPA, confidentiality, and dignity concerns.

* Privacy‑enhanced design (data minimization, clear data types, secure GenAI environments) is crucial so students are not forced to trade away privacy for access to support.

**Accountable and transparent**

* Students and instructors need to know when AI is in the loop, what it does, and who is responsible when it goes wrong; otherwise trust collapses or blame shifts to “the system.
* Transparency and human accountability align with UA’s emphasis on clear syllabus language, disclosure of AI use, and treating AI as a tool under human oversight, not an autonomous decision-maker.Student-facing AI (advising, tutoring, flags, resource referrals) can silently reinforce inequities if it treats some groups as more or less “at risk” or “capable” based on biased patterns.

Valid/reliable and safe also matter, but the three above appear to be where student-facing harm would show up fastest.

### * **Q3:** The NIST framework is 'voluntary' in the U.S. context — there is no current federal law requiring its adoption. What incentive structures (accreditation, grant requirements, litigation risk) might effectively make it de facto mandatory for research universities?

### Ways NIST AI RMF could become effectively required for research universities:

**Accreditation and program review**
* Regional accreditors or specialized bodies (e.g., engineering, business, health) could start asking for **documented AI risk-management practices** consistent with NIST (governance structures, inventories of AI uses, TEVV evidence).
* Universities that can’t demonstrate this may face conditions on accreditation or reputational pressure to catch up.

**Federal grants and contracts**
* Agencies (NSF, NIH, DOE, etc.) can add requirements that proposals involving AI include **risk and trustworthiness plans aligned with NIST**, or require RMF-style controls in institutional assurances.
* Once major grant programs expect NIST‑style documentation, research universities adopt the framework to remain competitive, even without a statute.

**Litigation and insurance**
* As AI incidents accumulate (bias, privacy breaches, safety failures), courts and insurers will look to NIST RMF as a **reasonable‑care benchmark**.
* Universities that can’t show they governed, mapped, measured, and managed risks may face higher liability, settlements, or premiums, creating strong financial incentives to adopt NIST in practice.

**Peer and rankings pressure**
* Leading institutions adopting NIST‑aligned governance and publishing model cards/tool inventories can set a **norm**; rankings or public scorecards on AI governance could then reward compliance.


### * **Q4:** How does the NIST AI RMF's definition of 'AI risk' compare to the way your institution currently discusses AI risk in its communications or policies? What risk categories does your institution address? What does it miss?

### ANSWER:  
**NIST’s AI risk framing:**
* Includes **technical, social, and systemic harms** across the AI lifecycle: training data, deployment context, human–AI interaction, affected communities, and long‑term impacts.
* Explicitly treats AI as **socio‑technical**, with risks like bias, privacy violations, safety/security, environmental impact, and power imbalances.

**UA's information:**
* Addressed risk categories (at least):
* Academic integrity (misrepresentation of authorship, cheating, plagiarism).
* Data classification and privacy (which tools can be used with public/internal/restricted data; FERPA considerations).
* Research integrity and disclosure (appropriate use of GenAI in research, citation, avoiding misconduct).
* Pedagogical and ethical concerns in teaching (clear syllabus policies, expectations, responsible use in assignments).

**What’s largely missing or less visible compared to NIST:**
* A campus‑wide **MAP function**: a clear inventory of where AI is actually embedded in student systems, HR, finance, or operations; current communications focus more on classroom use and individual tool guidance than on mapping institutional deployments.
* Systematic **MEASURE and MANAGE**: public evidence of TEVV‑style testing, subgroup performance audits, bias assessments, or documented risk responses for institutionally provided AI tools (e.g., U of A GenAI, Copilot, Gemini in student workflows) is limited in the outward‑facing materials.
* Broader socio‑technical risks: long‑term equity, labor impacts, environmental/resource costs, and systemic governance issues appear less in the student‑facing guidance than in NIST’s taxonomy; UA communications emphasize integrity and privacy more than, say, environmental, economic, or democratic harms.

UA is strong on GOVERN for academic integrity and data use, emerging on MANAGE for classroom practices, but has not yet made its MAP and MEASURE work visible in public communications.

**Key terms — write your own definition after reading:** <br>
| Term | Your definition (in your own words) |
| :-- | :-- |
| **AI RMF Core functions <br> (GOVERN, MAP, MEASURE, MANAGE)** |**Govern:** set the rules and responsibilities for AI. Includes policies, roles, decision rights, and the overall "how we do AI here" culture.  **MAP:** Find and describe where AI is used and who it affects. Includes listing systems, data, use cases, and identifying possible impacts on people and processes. **MEASURE:** Test and monitor how AI actually behaves. Includes metrics, evaluations, bias and privacy checks, reliability/safety tests, and tracking risks over time. MANAGE: Act on what you learn from MAP and MEASURE. includes decisions to mitigate, restrict, fix, or retire systems, and handling incidents and improvements. |
| **AI trustworthiness properties** |NIST’s seven properties:** Valid and reliable **– Does what it claims to do, and gives consistent results in the right conditions. **Safe** – Avoids causing harm and can fail in controlled ways instead of dangerously. **Secure and resilient** – Resists attacks and recovers from failures or misuse. **Accountable and transparent **– People can see how it is used, and someone is clearly responsible for outcomes. **Explainable and interpretable** – Outputs and behavior can be understood enough to support informed decisions. **Privacy‑enhanced** – Protects personal data and limits unnecessary collection or exposure. **Fair, with harmful bias managed** – Does not create or worsen unfair treatment of different groups. |
| **AI actor** | An **AI actor** is any person or organization that plays a role in the AI system’s life. This includes people who design, build, train, test, deploy, operate, use, regulate, or are significantly affected by the system. |
|**Risk management** | **Risk management** is the process of finding possible problems (risks), evaluating how likely and serious they are, deciding what to do about them, and then watching to see if those actions work over time.  For AI this includes technical failures, social harms (like bias), security/privacy issues, and long-term impacts.|
| **Principles=based governance** |**Principles‑based governance** means you guide decisions with high‑level values, not just detailed rules. Examples: “protect privacy,” “promote fairness,” “ensure transparency,” even when there isn’t yet a specific policy for every situation. It relies on shared ethical principles to interpret and fill gaps in laws, regulations, or local policies when new AI cases arise.|

### Reading 2: [UNESCO Recommendation on the Ethics of Artificial Intelligence](https://unesdoc.unesco.org/ark:/48223/pf0000381137) — Executive Summary (2021)

<details>
<summary><b>Click here to expand a summary NotebookLM Infographic for this reading</b></summary>
<p><img src="https://github.com/UA-AI2S/AI-Champions/blob/main/images/UNESCO_AI_Ethics_Revision_Notes.png" width=900>
</details>

|   | Description |
| :-- | :-- |
| **Citation** | Unesco. (2022). Recommendation on the ethics of artificial intelligence. United Nations Educational, Scientific and Cultural Organization.|
| **Assigned section** |  Preamble (3 pages) + Section III Values and Principles (pp. 18-23 of full document, optional but recommended). |
| **Estimated reading time** | ~20 minutes |
| **Why this matters** | The UNESCO Recommendation is the first global normative instrument on AI ethics, adopted by all 193 UNESCO member states in November 2021. Unlike NIST (which is operational and sector-neutral), UNESCO grounds AI governance in human rights principles and addresses cross-border, equity, and environmental dimensions that the NIST RMF does not. Together, the two frameworks provide complementary governance perspectives.|

**What to look for as you read:** <br>
* The ten core values UNESCO identifies: human rights and human dignity, living in peaceful just and interconnected societies, protecting the environment and the ecosystem, ensuring diversity and inclusiveness, right to privacy and data protection, rule of law and accountability, transparency and explainability, responsibility and accountability, ethics and human oversight of AI, and promotion of sustainable development. Note which values align with and which extend beyond NIST'strustworthiness properties.
* The UNESCO concept of 'right to privacy' as a fundamental precondition for other rights — how does this framing differ from treating privacy as one property among several?
* The explicit attention to 'multi-stakeholder participation' in AI governance — UNESCO calls for involvement of civil society, marginalized communities, and young people in AI policy-making. What does this imply for university AI governance structures?
* The equity and environmental justice dimensions — UNESCO specifically addresses AI's disproportionate environmental costs and the risk that AI benefits accrue primarily to wealthy nations and wealthy institutions. Are these concerns addressed in your
institution's current AI guidance?

**Guided reading questions — annotate answers as you go:** <br>
### * **Q1:** The UNESCO Recommendation is legally non-binding but was adopted unanimously by 193 member states. What does this status imply for its authority relative to the EU AI Act (legally binding) and the NIST AI RMF (voluntary U.S. framework)?

### ANSWER:
The UNESCO Recommendation has moral and political authority but not legal force, meaning countries agree in principle but are not legally compelled to follow it. The EU AI Act, by contrast, is binding law in EU member states, with enforceable obligations and penalties for non-compliance. NIST’s AI RMF sits in between: it is voluntary, but designed to become a de facto standard for “good practice” in the U.S., shaping procurement, litigation expectations, and risk management norms. In practice, UNESCO can guide values and human-rights baselines globally, the EU AI Act can mandate concrete controls regionally, and NIST can structure how U.S. institutions implement risk processes without direct legal compulsion.

### * **Q2:** UNESCO grounds its framework in human rights law rather than technical risk management. How does this rights-based framing change the governance questions a university would need to ask before deploying an AI system in student advising?

### ANSWER:
By grounding AI ethics in human rights law, UNESCO shifts the main question from “is the system technically safe and accurate?” to “does this system respect and protect students’ fundamental rights?” across its lifecycle. For student advising, a university must ask whether AI use might undermine rights to non-discrimination, privacy, education, autonomy, and participation—such as profiling students unfairly, exposing sensitive data, or nudging choices in ways that restrict opportunities. This framing requires impact assessments that explicitly consider vulnerable and marginalized students, ensure access to human remedy, and prevent AI from becoming a gatekeeper that quietly limits students’ rights or reproduces structural inequalitieS.

### * **Q3:** Compare UNESCO's list of core values with NIST's trustworthiness properties. What does UNESCO address that NIST does not? What does NIST address that UNESCO treats only implicitly?

### ANSWER:
UNESCO’s core values include human dignity, human rights and fundamental freedoms, environmental sustainability, diversity and inclusion, social and economic justice, and solidarity. NIST’s trustworthiness properties focus more on system qualities: validity and reliability, safety, security and resilience, accountability and transparency, explainability, privacy enhancement, and fairness with harmful bias managed. UNESCO explicitly addresses broader social goals—like cultural diversity, gender equality, ecological impacts, and equitable benefit distribution—that NIST mostly treats indirectly as risk dimensions rather than named values. NIST, on the other hand, foregrounds technical and operational aspects such as robustness, security, measurement, and TEVV processes, which UNESCO generally implies under ethical governance and impact assessment but does not break down into detailed technical properties.

### * **Q4:** UNESCO calls for 'meaningful human oversight' of AI systems as a core principle. What does 'meaningful' oversight require in a university context — what mechanisms would make oversight more than a formality?

### ANSWER:
Meaningful human oversight in a university context means humans are genuinely able to understand, question, and override AI, not just click “approve” on AI outputs. It requires mechanisms like clear disclosure that AI is involved, trained staff who review AI recommendations against student context, documented authority to change or reject AI decisions, and routes for students to contest or appeal AI-influenced outcomes. Oversight becomes more than a formality when advisors have time, training, and data access to verify outputs; when there are logs and audits of how AI advice shapes decisions; and when students can get human-only judgments if they prefer—especially in high-stakes areas like progression, financial aid, or discipline.


**Key terms — write your own definition after reading:** <br>

| Term | Your definition (in your own words) |
| :-- | :-- |
| **Multi-stakeholder governance** |Multi-stakeholder governance means decisions about AI are made with input from many affected groups, not just technical experts or administrators. It brings together students, faculty, staff, communities, industry, and regulators to share responsibility and voice in how AI is designed, deployed, and monitored. |
| **Human rights-based AI governance** |Human rights-based AI governance means running AI systems in ways that protect and promote people’s fundamental rights, such as equality, privacy, freedom of expression, and access to education. It treats rights as hard limits and guiding principles for every stage of the AI lifecycle, from data collection to deployment and oversight. |
| **Right to privacy (UNESCO framing)**|In UNESCO’s framing, the right to privacy means people have control over their personal data and are protected from unwanted surveillance, profiling, or disclosure by AI systems. It requires clear limits on data use, strong safeguards against misuse, and respect for confidentiality, especially for vulnerable groups. |
| **Meaningful human oversight** |Meaningful human oversight means that people supervising AI systems can understand what the system is doing, spot problems, and change or stop its decisions when needed. It implies training, authority, and tools for humans to intervene, instead of simply rubber‑stamping whatever the AI suggests. |
| **Equity in AI benefit distribution** | Equity in AI benefit distribution means the advantages of AI—like improved services or access to information—are shared fairly across different groups, not concentrated among already privileged people. It also means monitoring and correcting situations where AI tools give better outcomes to some communities and worse or no outcomes to others. |


***

## Self-Paced Tasks

### Task 1: Comparative Policy Analysis — Three Peer Institution Policies [75 min]
<table>
<tr>
    <td><b>Purpose</b></td>
    <td>Develop calibrated policy evaluation skills by applying a structured six-
dimension rubric to three peer institution AI policies, producing comparative
evidence about what good institutional AI governance looks like and where the
field currently falls short.</td>
</tr>
</table>


**Step-by-step instructions:** <br>
1. Select three AI policy documents from the course platform library. Prioritize institutions in your Carnegie Classification tier or comparable sector.
2. Read each policy document fully before scoring — do not rate from the executive summary alone.
3. For each policy, score each of the six dimensions below on a 1–5 scale and write one justification sentence per cell.
4. Dimension 1 — SCOPE: Does the policy cover students, faculty, staff, and contractors? Or only students?
5. Dimension 2 — CLARITY: Are permitted and prohibited uses specified with enough precision that a practitioner could make a real decision?
6. Dimension 3 — ENFORCEMENT: Is there a named responsible office, a reporting process, and stated consequences for violation?
7. Dimension 4 — STUDENT PROTECTIONS: Does the policy address data privacy, AI detection/accusation procedures, and students' right to transparency about AI use affecting their records?
8. Dimension 5 — FACULTY AND STAFF RIGHTS: Does the policy respect academic freedom for pedagogical AI use? Are faculty rights to determine classroom AI norms
preserved?
9. Dimension 6 — UPDATE CADENCE: Does the policy state a review date? Given AI's
pace of change, a policy without a review date within 12 months is inadequate.
10. After scoring all three, write a 200-word synthesis: Which policy is strongest overall?
What is the most common gap across all three?

**Policy Evaluation — Six-Dimension Rubric (complete for each institution):** <br>
|Justification| Response|
| :-- | :-- |
|**INSTITUTION A** (name/type):|University of Michigan – Course Policies & Syllabi Statements|
| Dimension 1 — SCOPE (1–5): _2__  |The guidance is aimed at instructors and student use in courses, with no clear mention of staff or contractors beyond aligning with existing misconduct policies.|
| Dimension 2 — CLARITY (1–5): _4__  |The document clearly distinguishes allowed, conditionally allowed, and forbidden GenAI uses, with concrete examples that would let an instructor set real course rules.|
| Dimension 3 — ENFORCEMENT (1–5): _3__ |It points instructors to school-based academic misconduct processes and warns of sanctions, but does not name a central responsible office or detailed reporting pathway.|
| Dimension 4 — STUDENT PROTECTIONS (1–5): _2__  |It warns about hallucinations and reliability and discourages surveillance/detection tools, but offers little about data privacy, detection procedures, or transparency about institutional AI use affecting records.|
| Dimension 5 — FACULTY/STAFF RIGHTS (1–5): _4__ |It strongly affirms instructor flexibility and disciplinary expertise, giving faculty wide latitude to allow or forbid GenAI consistent with academic misconduct policy.|
| Dimension 6 — UPDATE CADENCE (1–5): _3__ |It notes that GenAI is rapidly changing and suggests provisional policies, but does not state a formal review schedule or date.|

|Justification| Response|
| :-- | :-- |
|**INSTITUTION B** (name/type):|University of Texas at Austin – Generative AI Teaching and Learning Policies / Responsible Adoption|
| Dimension 1 — SCOPE (1–5): _4__  |UT’s guidance explicitly addresses students, faculty, and staff in teaching and learning, and links to ISO acceptable-use policies that extend to broader institutional users.|
| Dimension 2 — CLARITY (1–5): _4__  |The principles and linked resources (acceptable-use, detection guidance, sanctioned tools) give enough detail that a new instructor or staff member can decide which tools and data are appropriate.|
| Dimension 3 — ENFORCEMENT (1–5): _4__ |The materials name the Office of Academic Technology and Information Security Office, tie use to ISO policies, and indicate that violations fall under existing academic integrity and security procedures, though specific sanctions are not fully spelled out.|
| Dimension 4 — STUDENT PROTECTIONS (1–5): _3__  |Stewardship and privacy are highlighted, and there is separate guidance on AI detection software, but student-facing procedures for accusations and transparency about AI affecting records are only partially described.|
| Dimension 5 — FACULTY/STAFF RIGHTS (1–5): _4__ |The framework emphasizes agency, literacy, and academic integrity while preserving instructor discretion about requiring or forbidding AI, supporting pedagogical freedom within guardrails.|
| Dimension 6 — UPDATE CADENCE (1–5): _5__ |The guidance explicitly states that principles will be revisited annually and notes ongoing updates in light of evolving technology.|

|Justification| Response|
| :-- | :-- |
|**INSTITUTION C** (name/type):|University of Wisconsin–Madison – AI Statements for Course Syllabi|
| Dimension 1 — SCOPE (1–5): _2__  |The page focuses on instructor syllabus language and student use in courses, without explicit coverage of staff or contractors or broader institutional operations.|
| Dimension 2 — CLARITY (1–5): _4__  |It offers multiple concrete syllabus statement options with specific allowed and prohibited uses and cites the academic misconduct code, giving instructors clear, actionable language.|
| Dimension 3 — ENFORCEMENT (1–5): _4__ |Several examples directly link violations to UW–Madison’s academic misconduct policy (UWS 14.03(1)(b)) and describe reporting to the Office of Student Conduct, though there is less detail for non-student contexts.|
| Dimension 4 — STUDENT PROTECTIONS (1–5): _3__  |Some examples mention data privacy, discourage unreliable AI detection, and commit to meeting with students before reporting, but comprehensive procedures and transparency about institutional AI use are not fully laid out.|
| Dimension 5 — FACULTY/STAFF RIGHTS (1–5): _4__ |The guidance encourages instructors to choose approaches and provides varied models, effectively respecting faculty judgment about how AI fits their learning objectives.|
| Dimension 6 — UPDATE CADENCE (1–5): _2__ |The page does not clearly state a formal review timeline, and although context notes rapid change, there is no explicit commitment to update within a specific period.|


| 200-word synthesis — strongest policy and most common gap: |
| :-- |
| Across the three institutions, the University of Texas at Austin’s guidance is strongest overall because it combines values-based principles with concrete links to sanctioned tools, information security policy, and AI detection guidance, and it explicitly commits to annual review, which is crucial in a fast-moving area. Michigan and Wisconsin offer excellent, practical syllabus-level language that supports instructor clarity and academic integrity, but they focus more narrowly on course contexts and less on institution-wide governance or lifecycle risk management. The most common gap across all three is student protections beyond misconduct: while each institution warns about hallucinations and integrity and mentions privacy or security at least briefly, none fully articulates a clear, student-facing process for AI-related accusations, data use transparency, or redress when AI tools integrated into institutional systems affect records or opportunities. A second shared weakness is scope: policies mainly target teaching and learning rather than staff workflows or vendor-provided AI services, leaving HR, advising platforms, and administrative automation less clearly governed even in these relatively mature R1 environments.|


| Guidance Hints |
| :-- |
| * For Dimension 2 (CLARITY), the test is: Could a new staff member read this policy and make a real decision about whether to use an AI tool for a specific task? A policy that says 'use AI responsibly' fails this test. A policy that says 'do not submit student PII to any AI tool without IT- approved data governance controls' passes it.|
| * For Dimension 3 (ENFORCEMENT), read the policy's implementation section carefully. Policies that list prohibited uses but name no responsible office and describe no violation reporting process are aspirational documents, not governance instruments. A score of 1–2 is appropriate for policies with no enforcement mechanism.|
| * For Dimension 6 (UPDATE CADENCE), check the document date. Any policy published before March 2023 (GPT-4's release and the ChatGPT adoption inflection point) almost certainly does not address current capabilities. A policy with no stated review date in 2024– 2025 should receive a 1–2 regardless of its other qualities. |
| * Before scoring, note the document type: 'Interim guidance' or 'draft policy' signals a different institutional context than an officially adopted policy. Both are valid policy artifacts, but interpret scores relative to the document's status.|



### Task 2: Regulatory Framework Principle Application [45 min]
<table>
<tr>
    <td><b>Purpose</b></td>
    <td>Translate abstract governance principles from NIST AI RMF and UNESCO
into specific operational implications for your institutional context — developing
the practical literacy to use international frameworks in local governance
conversations.</td>
</tr>
</table>


**Step-by-step instructions:** <br>
1. Read the NIST AI RMF Core (Reading 1 assigned section) and the UNESCO Recommendation Executive Summary (Reading 2).
2. For NIST: select THREE provisions or properties from the AI RMF Core that are directly applicable to an AI use scenario at your institution.
3. For UNESCO: select THREE values or principles from the Executive Summary that address dimensions NIST does not cover (or covers less explicitly).
4. For each of your six selections, complete one row of the Principle Application Table below using the format: Document → Principle/Provision → Direct quote (≤30 words) → Institutional scenario where it applies → Operational implication for your role.
5. After completing the table, write 3 sentences: Which framework (NIST or UNESCO) is more immediately actionable for your role, and why?

**Principle Application Table — complete 6 rows (3 NIST + 3 UNESCO):** <br>
| Document | Principle/Provision | Quote (less than 30 words) | Institutional scenario | Operational implication for my role |
| :-- |  :-- |  :-- |  :-- |  :-- | 
| NIST AI RMF Core | Govern 1.6 (AI system inventory) | Mechanisms are in place to inventory AI systems and are resourced according to organizational risk priorities. | UA units start adopting tools like ChatGPT Edu, Copilot, and Sonnet 4.6 for advising, HR screening, and course design without a central registry. | I would add an “AI system inventory” section to any initiative brief I draft, listing each tool, its data types, and risk level before seeking approval.   |
| NIST AI RMF Core | Map 1.1 (context established and documented)| Intended purposes, potentially beneficial uses… and prospective settings in which the AI system will be deployed are understood and documented. | The advising center considers using an AI tool to summarize Starfish notes weekly for 800 first‑year students. | I would write a short “context note” for that use case specifying purpose, users, benefits, risks, and affected student groups before recommending any pilot.|
|NIST AI RMF Core| Measure 2.11 (fairness and bias evaluation) | Fairness and bias… are evaluated and results are documented. | UA uses an AI system to pre‑screen HR applicants with Sonnet‑generated MQ/Relevant Experience summaries.| I would require a documented bias/fairness audit before treating AI‑generated summaries as evidence in hiring and/or promotion workflows. |
| UNESCO Recommendation on the Ethics of AI (Executive Summary) | Right to privacy and data protection   | Respect, protect and promote privacy and data protection in digital and AI environments as a prerequisite for human dignity and trust. |A department considers uploading full student advising histories, grades, and disability accommodations into a third‑party AI analytics dashboard. | I would insist on a data protection impact assessment and a formal DPA with the vendor before supporting any upload of identifiable student records.|
| UNESCO Recommendation on the Ethics of AI (Executive Summary)| Transparency and explainability of AI systems | Ensure transparency and, where appropriate, explainability of AI systems to enable informed decisions by affected persons | UA deploys an AI‑assisted advising triage tool that flags “at‑risk” students for extra outreach without telling students how flags are generated. |I would push for student‑facing documentation that explains the tool’s role, criteria, and limits, and ensure advisors can explain AI‑generated flags in plain language. |
| UNESCO Recommendation on the Ethics of AI (Executive Summary) |Multi‑stakeholder and inclusive governance | Promote inclusive, multi‑stakeholder governance… involving public authorities, private actors, civil society, and affected communities. |UA drafts an AI classroom policy in a small leadership group without consulting students, advisors, or frontline staff who will live under the rules. | I would design at least one listening session or survey including students and staff before finalizing any AI workflow proposal, and explicitly reference their input in the brief. |

**Reflection:** For my role, NIST feels more immediately actionable because its GOVERN–MAP–MEASURE structure translates directly into concrete steps: inventory systems, document context, evaluate fairness and bias, and plan risk responses for specific UA workflows. UNESCO adds essential rights‑based guardrails—privacy, transparency, and inclusive governance that remind me to center student dignity and participation, especially in advising and HR scenarios. In practice, I would use NIST to structure my initiative proposals and checklists, and use UNESCO to test whether those proposals adequately protect student rights and include the people most affected

| Guidance Hints |
| :-- |
| * For NIST, prioritize the MAP function (identifying and categorizing AI risks) and the GOVERN function (establishing organizational policies and accountability). These are most immediately relevant to the Acceptable Use Guideline you will draft in Task 4.|
| * For UNESCO, the most productivity-relevant principles for higher education are: (a) right to privacy as a foundation for trust in AI-mediated learning relationships; (b) transparency and explainability as prerequisites for students making informed decisions about AI affecting their records; (c) multi-stakeholder participation as a model for inclusive AI governance involving students and staff — not only leadership. |
| * The 'Institutional scenario' column is where most practitioners struggle — resisting the temptation to write a general scenario ('AI is used in advising') and instead writing a specific one ('The advising center is considering using an AI tool to generate weekly check-in summaries from Starfish notes for 800 first-year students'). Specificity is what makes the operational implication actionable |
| * The 'Operational implication for my role' column should describe what YOU would do differently — not what the institution should do abstractly. 'I would require the vendor to provide a data processing agreement before recommending this tool to my department' is an operational implication. 'The institution should be transparent' is not. |

  

### Task 3: AI Policy Position Paper — 300 Words [30 min]
<table>
<tr>
    <td><b>Purpose</b></td>
    <td>Develop the capacity to formulate and argue for a reasoned, evidence-
grounded position on a contested AI policy question — the core
communication skill for AI Champions advising institutional governance
bodies.</td>
</tr>
</table>


**Step-by-step instructions:** <br>
1. Select one of the three contested AI policy questions from the Module 5 Scenario Set in the course platform: <br> (A) 'Should universities require mandatory disclosure of ALL AI use that substantively shaped a student assignment's content or argument?', <br> (B) 'Should AI-generated text be eligible for listed authorship credit in scholarly publications?', <br> or (C) 'Should universities restrict which AI vendors faculty may use with student data, even at the cost of limiting pedagogical innovation?' 
2. Write your position paper in the structured template below — do not write as free prose until you have completed the outline.
3. Sentence 1 (Opening / Thesis): State your position as a clear, falsifiable claim. Someone should be able to disagree with it.
4. Evidence Block 1: Cite one paper or policy from this workshop with a specific finding that supports your position.
5. Evidence Block 2: Cite a second source (paper, policy, or institutional data) with a different type of support.
6. Counterargument: State the strongest version of the opposing position — the version that is hardest to dismiss.
7. Rebuttal: Explain why your position is more defensible despite the counterargument — identify a scope condition, a competing value, or evidence the counterargument relies on.
8. Closing Sentence: Restate your position in light of the argument you have made.
9. Total: 280–320 words. Do not exceed 320 words.

**Position Paper Structured Outline:** <br>
| Policy question selected (circle): (A) Student disclosure, (B) AI authorship , (C) Vendor restrictions |
| :-- |
|(C) Vendor restrictions|

| OPENING SENTENCE — your position (falsifiable claim): |
| :-- |
| Universities **should restrict which AI vendors faculty may use with identifiable student data**, even if this limits some pedagogical innovation, because privacy, fairness, and accountability risks are structurally higher in unconstrained vendor choice.|


| EVIDENCE BLOCK 1 — source + specific finding supporting your position: |
| :-- |
|NIST’s AI RMF Core emphasizes that governance must cover “legal and regulatory requirements involving AI” and that organizations need mechanisms to inventory AI systems and manage third‑party risks across the lifecycle. In a university, unconstrained vendor use with student data makes it impossible to maintain such an inventory, assess legal compliance (FERPA, data protection), or plan decommissioning, so restricting vendors is a necessary precondition for RMF‑aligned risk management.|


| EVIDENCE BLOCK 2 — second source + different type of support: |
| :-- |
|Noy & Zhang (2023) show that generative AI (ChatGPT) significantly boosts productivity and output quality in mid‑level professional writing tasks, especially for lower‑ability workers. Their findings suggest universities can preserve most pedagogical benefits by approving a limited set of well‑governed AI tools, rather than allowing any vendor: gains come from having capable AI assistance, not from unlimited vendor choice. |


| STRONGEST COUNTERARGUMENT (steel-man the opposing view): |
| :-- |
| Restricting AI vendors may chill pedagogical innovation, particularly in disciplines where cutting‑edge tools emerge outside central procurement (e.g., niche language learning platforms or research‑grade models). Faculty could reasonably argue that academic freedom includes the right to experiment with new AI systems, and that centrally approved lists will always lag behind the frontier, disadvantaging UA students compared to peers at more permissive institutions. |


| REBUTTAL — why your position is more defensible despite the counterargument: |
| :-- |
| Academic freedom is crucial, but it is not absolute when student privacy and institutional liability are at stake; FERPA‑regulated data and high‑stakes advising records require stronger controls than low‑risk classroom experiments. Vendor restrictions can be scoped: they apply to identifiable student data and consequential systems (admissions, advising, grading), while leaving room for sandboxed or de‑identified experimentation with emerging tools. NIST’s emphasis on governance and third‑party risk, combined with UNESCO’s rights‑based privacy framing, supports a hierarchy of values where protecting students’ data and ensuring accountable AI deployment outweigh marginal gains from unconstrained vendor variety. Universities can still foster innovation by maintaining a regularly updated approved‑vendor list and fast‑track review process, aligning experimentation with enterprise risk management rather than bypassing it. |


| CLOSING SENTENCE — restate position in light of your argument: |
| :-- |
|Given the structural risks of unmanaged third‑party AI systems and the evidence that pedagogical value does not depend on unlimited vendor choice, universities should restrict AI vendors for identifiable student data, pairing those limits with rapid, well‑governed pathways for innovation. |


| Guidance Hints |
| :-- |
| * The Opening Sentence is the most important sentence in the paper. It must be a position, not an observation. 'AI use in student assignments is complex' is an observation. 'Universities should require disclosure of AI use whenever the AI substantially shaped an assignment's core argument, enforced through honor code procedures with graduated consequences' is a position. |
| * For Evidence Blocks, prioritize sources you have actually read in this workshop. Noy & Zhang (2023) on productivity, Bender et al. (2021) on risks, and NIST or UNESCO principles on governance are all fair citations. Citing papers you have not read is an academic integrity issue even in a workshop position paper. |
| *  The 'Strongest Counterargument' section is where most position papers fail. Do not construct a weak version of the opposing view. Ask: What would a thoughtful, well-informed person who disagrees with me say? Write THAT argument. This is called 'steelmanning' — it is a professional and intellectual virtue, not a rhetorical concession.|
| * 300 words is intentionally tight. Every sentence must advance your argument. Cut any sentence that only adds information without advancing the central claim. |

  

### Task 4: Unit-Level AI Acceptable Use Guideline Draft [30 min]
<table>
<tr>
    <td><b>Purpose</b></td>
    <td>Produce a practical, specific AI Acceptable Use Guideline for your unit, team,
or course — a governance artifact you can actually propose, pilot, or share
with your supervisor or committee.</td>
</tr>
</table>

**Step-by-step instructions:** <br>
1. Review your Module 3 Workflow Canvas — it identifies the AI tools and data types relevant to your work context. Use it as input for your guideline.
2. Complete the seven-section policy template below. Write 150–200 words total across all sections.
3. Purpose: Why does this unit need an AI use guideline? (1–2 sentences.)
4. Scope: Who is covered (faculty, students, staff, contractors) and for what activities?
5. Key Definitions: Define at least three terms — 'AI-generated content,' 'AI-assisted content,' and 'approved AI tool.' These distinctions drive all subsequent decisions.
6. Permitted Uses: List 3–4 specific use cases that are clearly acceptable.
7. Restricted Uses: List 3–4 specific use cases that are restricted — reference a risk category (data sensitivity, student PII, academic integrity) rather than naming specific tool brands.
8. Disclosure Requirements: When, how, and to whom should AI use be disclosed in this unit?
9. Review Date: Set a specific date no more than 12 months from the effective date.

**Unit AI Acceptable Use Guideline Template:** <br> 
|  UNIT/COURSE/TEAM NAME: Compensaion EFFECTIVE DATE: August 1, 2026 |
| :-- |
| <br> |

| PURPOSE (1–2 sentences — why this guideline is needed for this specific unit): |
| :-- |
|This guideline supports responsible AI use in Compensation by allowing limited efficiency gains while protecting applicant and employee data, pay equity, compliance, and institutional trust. It is a living document and will be reviewed within 12 months.|


| SCOPE (who is covered — be specific about roles and activities):|
| :-- |
| Applies to Compensation staff using AI in work involving current or prospective UA staff employees, including position audits, job classification, MQ/relevant experience review support, salary survey and market analysis, pay structure work, compensation communications, and internal documentation.|


| KEY DEFINITIONS • AI-generated content: • AI-assisted content: • Approved AI tool (for this unit): |
| :-- |
| AI-generated content is content whose main substance was produced by AI with minimal human revision. AI-assisted content is human-authored work supported by AI for limited tasks such as drafting, summarizing, organizing, or formatting. An approved AI tool is an AI system institutionally approved or explicitly authorized for the relevant data classification and Compensation use case.|


| PERMITTED USES (3–4 specific acceptable use cases with brief rationale): |
| :-- |
| AI-assisted drafting and summarizing of emails, templates, SOPs, market reports, job descriptions, and compensation guidance and running AI supported workflows in approved environments, with all outputs verified by Compensation staff before use.|


| RESTRICTED USES (3–4 specific restrictions — reference risk category, not tool brands):|
| :-- |
| Uploading identifiable applicant or employee data to unapproved tools; relying on AI for classification or pay decisions, inferring protected characteristics or subjective “fit,” or sharing unverified AI output as final guidance. |


| DISCLOSURE REQUIREMENTS (when, how, to whom — be actionable): |
| :-- |
| Significant AI use must be documented in unit trackers, workflow records, or major analysis memos, including the tool, purpose, and human review performed.|


| REVIEW DATE: July 31, 2027 (must be within 12 months of effective date) OWNER OF THIS <br> GUIDELINE (role, not person's name):|
| :-- |
| Director of Compensation|


| Guidance Hints |
| :-- |
| * The KEY DEFINITIONS section is where most policies fail. 'AI-generated content' and 'AI-assisted content' require different governance responses: the former implies AI produced the core substance with minimal human input; the latter implies human-directed creation with AI support for specific steps. If your guideline does not distinguish these, every subsequent provision becomes ambiguous.|
| *  RESTRICTED USES should reference risk categories from the NIST AI RMF (data sensitivity, lack of explainability, high-stakes decisions) rather than naming specific tool brands. Brand-based restrictions become outdated within months; risk-based restrictions remain valid as tools evolve. |
| * The Review Date is not bureaucratic formality — it is governance integrity. Any AI use guideline published in 2024 without a review date within 12 months will almost certainly be outdated before participants have adopted it consistently. Set the date; assign the role responsible for the review.|
| * Write for your actual audience. A guideline for a research lab using sensitive data has very different requirements from one for a writing-intensive course or a student services office. Resist the temptation to write a general-purpose document — specificity is what makes a guideline actionable. |

**Best practice: ** Share your draft guideline with one trusted colleague outside the workshop before finalizing. Their first question ('What does this mean for [specific scenario]?') will reveal where your language is insufficiently clear.

<img src="https://github.com/ginajones123/AICampusChampions/blob/1f68fac0792b3d91e1b4e0c59fd34499c711d48b/images/Screenshot%202026-07-15%20124826.png width="600" />

***

## Peer Participation Guide and Self-Assessment Rubric

### Peer Participation Guide

**What to post in the course forum:** <br>
Post your Unit AI Acceptable Use Guideline draft to the Module 5 forum. In a 2-sentence caption: (1) Name the one provision you are least confident about and why. (2) Ask the cohort one specific question you need answered to finalize it.

**How to respond to peers:** <br>
Read a peer's guideline draft whose role or unit type differs from yours. Provide structured feedback using this format: (a) One provision that is particularly well-specified — quote the specific language. (b) One gap or ambiguity you noticed — name the scenario it fails to
address. (c) One sentence answering their question.

**Discussion prompts to deepen the conversation:** <br>
* In your comparative policy analysis, which of the six evaluation dimensions showed the
lowest average score across the three policies? What does that pattern tell you about
where the higher education sector's governance consensus is least developed?
* Does your institution's current AI guidance align more closely with the NIST framework
(risk management, operational) or the UNESCO framework (rights-based, equity-
focused)? What does that alignment reflect about institutional priorities?
* In your position paper, what was the hardest part of writing the Counterargument
section? What made steelmanning the opposing view difficult (the debate tactic of interpreting an opponent's argument in its absolute strongest, most persuasive form, even if it wasn't articulated well) — and what does that
difficulty tell you about the contested values underlying the policy question?

**Forum participation norms for this module:** <br>
* When providing peer feedback on policy drafts, focus on the document's provisions —
not on whether you agree with its scope or restrictions. Policy feedback is most useful
when it addresses operational clarity, not ideological alignment.
* When citing policies in forum discussions, name the institution and document date.
Vague references ('some university policy I saw') cannot be verified or compared.
* When discussing position paper arguments, model the intellectual virtue you practiced in
the task: acknowledge what is genuinely strong in your peer's argument before offering a
counter-consideration.

### Self-Assessment Rubric
Score yourself honestly after completing all tasks. A score of 1–2 on any criterion signals
content to revisit before the next synchronous session.
<p><img src="https://github.com/UA-AI2S/AI-Champions/blob/main/images/SelfAssessmentRubric_Module5.png" width=800>

