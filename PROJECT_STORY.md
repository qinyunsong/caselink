# CaseLink: Turning fragmented case evidence into a usable research workflow

**Olivia Song · Project lead · Product design, full-stack development, testing, and demo**

Case preparation can require people to piece together a case narrative, source documents, historical examples, and jurisdiction-specific rules. CaseLink is a bilingual research prototype that brings those materials into one workflow. A user can enter case facts, examine relevant issues and sources, and prepare working documents for review by a qualified local lawyer. The application supports research and preparation; it does not make legal decisions.

## What I led

- **Product design:** Shaped the workflow around a user's next decision: what is known, what needs a source, what remains uncertain, and what material should be prepared for counsel.
- **Full-stack development:** Built the application experience across the frontend and backend, including case intake, evidence and source review, and generation of editable working documents. The codebase uses Next.js, React, and TypeScript.
- **Testing and demo:** Tested the workflow and its edge cases, documented known gaps, and demonstrated how a user moves from initial case information to a reviewable output.

## A design decision I care about

In a consequential setting, a polished answer can be misleading if its supporting evidence is incomplete. CaseLink keeps factual claims, retrieved sources, and unanswered conditions visible. It distinguishes a source opened by the system from a source verified by a person, and a planned action from one actually taken. The user can inspect and edit the resulting material before relying on it.

The current prototype combines a curated corpus of 22 public cases, 21 source documents, and 187 evidence excerpts with optional live research. Those counts describe the checked-in corpus, not the breadth of all relevant cases or a claim of legal completeness. [The developer guide](caselink/README.md) explains the application architecture and how to run the demo without paid AI calls.

![CaseLink example: working document and next-step review](caselink/docs/whats-next-2026-10-09/ui-evidence/case-1/whats-next-desktop.png)

*Example interface from a fictional case used to check the working-document workflow.*

## What this project demonstrates

I learned to turn an ambiguous problem into a sequence a user can actually complete, integrate frontend and backend work, and make the limits of automated research explicit. The most useful output is a traceable starting point for human review, with a path to revisit uncertain information as the product improves.

**Explore:** [Live demo](https://caselink-eight.vercel.app/new) · [Repository overview](README.md) · [Recorded release checks and known gaps](caselink/docs/current-release.md)

The repository preserves the original commit history. It is public for project evaluation, but no open-source license has been selected. Third-party sources and excerpts retain their own rights.
