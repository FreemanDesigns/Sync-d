# Sync'd — Product Management Case Study

**A collaborative platform that transforms shared ideas into meaningful work.**  
*Collaboration begins with an idea.*

Independent product initiative · Active practical use · Case study reviewed December 10, 2026

[Illustrated portfolio case study](https://darrylearley.vercel.app/syncd.html) · [Professional portfolio](https://darrylearley.vercel.app/) · [Related GroupChat case study](https://github.com/FreemanDesigns/groupchat-product-case-study)

> This is a sanitized, recruiter-facing product case study, not deployable source code. Private application code, editorial content, participant information and operational records are excluded. I conceived the product and own its direction, requirements, workflow design, prioritization and acceptance criteria. Implementation has been AI-assisted.

## Product at a glance

| | |
| --- | --- |
| Product | Sync'd |
| Problem | Creative ideas, revisions and decisions become disconnected across conversations and documents. |
| Users | Creative contributors and editorial leads |
| Initial use case | Collaborative screenplay development |
| Delivery model | Two connected, mobile-first web applications |
| Product objective | Preserve creative contributions and make editorial development, decisions and follow-through easier to manage. |
| My role | Independent product owner, creative lead and AI-assisted product developer |

## 1. Discovery: a workflow problem, not a writing problem

While leading development of a screenplay, I found that creative suggestions were easy to capture but difficult to manage consistently. An idea might be pitched in conversation, revised later, evaluated against the story and eventually incorporated into a working document. Without a structured record, it was difficult to keep the original contribution, its development history and the editorial decision aligned.

Rather than introducing another general-purpose messaging channel, I conceived Sync'd as a focused workflow product. Contributors needed a low-friction way to submit and revisit ideas. Editorial leads needed a separate space to evaluate those ideas and preserve the rationale and status of decisions.

The screenplay project became the first practical use case. Sync'd is an independent product concept, applicable to other creative and editorial workflows.

### December 10, 2026 · Product discovery milestone

Funny Business showed why collaboration can begin before a document exists. A writer can contribute a premise between sessions, develop it through revisions and keep credit when an editor carries it forward. The editor can trace the selected text to a specific decision. In the first use case I checked four exported entries against their approved revisions. Incorporating those entries into the manuscript remained a human step.

This experience shaped three product pillars: Asynchronous Collaboration, Collective Productivity and Freedom to Contribute. It also raised questions about safe participation, feedback between sessions and how to connect decisions to documents across multiple projects. These are qualitative findings from one setting. The [Product Strategy & Brand Identity](PRODUCT_STRATEGY.md) records the mission, design choices, evidence boundaries and exploratory roadmap.

## 2. The solution: two complementary experiences

| Sync'd Collaborate | Sync'd Studio |
| --- | --- |
| Contributor-facing workspace | Private editorial workspace |
| Capture ideas and revisions | Review ideas and development history |
| Preserve attribution and submission history | Record development notes and editorial decisions |
| Find submissions using categories and filters | Organize, filter and manage review activity |
| View synchronized editorial decisions | Maintain control of editorial actions and archives |

The design intentionally separates contribution from editorial authority. Both experiences reference shared submission records, while access and actions remain appropriate to each role.

### Workflow concept

```mermaid
flowchart LR
    A["Collaborate: submit or revise"] --> B["Shared submission record"]
    B --> C["Studio: review and evaluate"]
    C --> D["Version-aware editorial decision"]
    D --> E["Collaborate: view status"]
    E -->|"Further development"| A
```

*Conceptual product flow, not a representation of independently verified production infrastructure.*

## 3. Product decisions and tradeoffs

| Discovery signal | Product decision | Rationale and evidence boundary |
| --- | --- | --- |
| Ideas were scattered across conversations and documents. | Create a structured submission workflow with attribution, categories and revision history. | Preserve provenance and make contributions easier to revisit. |
| Contributors and editorial leads have different needs. | Separate the contributor experience from the private editorial workspace. | Maintain a simple contributor experience and protect editorial control. |
| Revisions can change the substance of an approved idea. | Associate editorial decisions with the relevant submission revision. | A revised contribution should not automatically inherit approval for an earlier version. The private source snapshot documents policy test coverage. |
| Review decisions were difficult to scan. | Introduce color-coded decisions, filters and archive controls. | Improve visibility without redesigning the core workflow. Current behavior is owner-reported and requires broader acceptance verification. |
| External document integration introduces data-integrity and permission risks. | Keep workbook incorporation manual for now. | Do not equate editorial approval with a verified external document write. Preserve the authoritative document and avoid premature automation. |
| Continued use exposed missed submissions and limited feedback. | Define a focused release for two-way discussion and proactive activity awareness. | Address collaboration friction at its source rather than adding unrelated features. Implementation and acceptance are pending. |

## 4. Continuous discovery: closing the feedback loop

**December 3, 2026 — discovery and requirements milestone; not a shipped release.**

During ongoing use, a new contribution went unnoticed for several days. Reviewing it also exposed a more fundamental problem: I could make an editorial decision, but the existing workflow did not give me a dedicated way to explain the decision, ask questions or invite the contributor to develop the idea further.

The issue was not simply delayed review. The product supported submission and decision management but lacked an explicit two-way development step.

### Planned enhancement: Collaborative Feedback & Notifications

| Capability | Intended user benefit |
| --- | --- |
| Submission-level discussions | Ask questions, provide feedback and develop ideas without overwriting the original contribution. |
| New submission alerts | Reduce the time between contribution and editorial awareness. |
| Reply and decision notifications | Keep contributors and editorial leads informed when relevant activity occurs. |
| Home-screen unread indicators | Make new activity visible without requiring manual checks, on supported installed web apps. |
| Contextual in-app activity pop-up | Explain what changed and take the user directly to the relevant submission or conversation. |

```mermaid
flowchart TD
    A["Submit idea"] --> B["Notify reviewer"]
    B --> C["Review and discuss"]
    C --> D["Editorial decision"]
    D --> E["Notify contributor"]
    E -->|"Clarify or develop"| C
    E --> F["Continue established workflow"]
```

### Scope and acceptance strategy

This is an additive release, not a redesign. Discussion threads must preserve original content and remain independent of editorial decisions. Notifications must be routed to authorized recipients, avoid duplicates and exclude self-generated activity. Native operating-system badge behavior is preferred over custom styling; unsupported devices must have a useful in-app fallback.

Acceptance requires persistent, synchronized discussions; accurate event routing and unread behavior; preservation of existing data and permissions; successful regression checks and deployment verification. Real-device notification behavior must be verified separately from automated checks.

## 5. AI-assisted product development

I use ChatGPT to accelerate product discovery, requirements development, creative workflow analysis, implementation guidance and release planning. AI helps translate a real problem into structured requirements, but editorial judgment and product decisions remain human responsibilities.

Core collaboration and editorial work run without embedded AI. Integrated AI orchestration belongs to the future vision. The product separates AI-assisted creative development from the source of truth for submitted ideas and editorial decisions. This case study does not claim an autonomous AI editorial engine or unverified in-app AI features.

My responsibilities include:

- Identifying workflow friction through actual use.
- Defining user stories, acceptance criteria and technical constraints.
- Directing AI-assisted development and reviewing the resulting evidence.
- Prioritizing improvements against product objectives and implementation cost.
- Preserving revision history, attribution, data integrity and access boundaries.
- Distinguishing a completed requirement from a deployed, tested and accepted feature.

## 6. Validation and measurement

| Evidence or outcome | Status at this review |
| --- | --- |
| Two-app product and first practical use case | Owner-reported active use |
| Submission and editorial status synchronization | Owner-reported working behavior; independent regression verification pending |
| Revision-aware editorial policy | Private repository documents five policy tests covering decision validation, version ordering and eligibility; not rerun for this case study |
| Filters, color-coded decisions and archive workflow | Owner-reported baseline; preserve and verify during the next release |
| Discussion and notifications enhancement | Discovery and requirements complete; implementation, deployment and acceptance not yet verified |
| External workbook automation | Deferred; manual workflow retained |
| Measured time savings, engagement or collaboration improvement | Not yet measured |

### Lightweight success measures

| Measure | Definition |
| --- | --- |
| Time to initial review | Elapsed time from submission to first recorded editorial review. |
| Decision awareness | Elapsed time from a decision change to the contributor viewing the relevant activity. |
| Feedback coverage | Share of reviewed submissions receiving at least one editorial discussion reply. |
| Further development | Share of discussed submissions receiving a subsequent substantive revision or documented development outcome. |
| Notification reliability | Successful observed delivery and navigation during supported-device acceptance testing. |

These are proposed measurement definitions, not reported results. Use existing timestamps and lightweight observation where practical; avoid introducing unnecessary analytics infrastructure.

## 7. Definition of done

Sync'd is managed as a focused continuous-improvement product rather than a feature-heavy consumer platform. A release is done when:

- The intended creative workflow works across the appropriate user roles.
- Existing submissions, revisions, decisions and access restrictions remain intact.
- The release has been deployed and its relevant behavior verified.
- Device and platform limitations are documented.
- Actual users can confirm that the change solves the workflow problem.

## Takeaway

Sync'd demonstrates an independent product development cycle: identify a real operational problem, define a focused solution, use it in practice, recognize new friction and translate that learning into an actionable improvement.

The next release represents a shift from idea management toward genuine creative collaboration. Its value will be assessed through use rather than the number of features delivered.

---

**Darryl Earley II** — Product Management · Product Operations · AI-assisted product development

[Professional portfolio](https://darrylearley.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/darryl-earley-ii-3516981a6)
