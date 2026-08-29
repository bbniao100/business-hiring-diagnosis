---
name: business-hiring-diagnosis
description: "Business-first hiring diagnosis for turning business context, meeting transcripts, recruiting needs, JD drafts, or resumes into role priorities, talent profiles, JDs, screening rubrics, interview questions, and trial tasks. Use when users ask about 该招什么人, 招聘诊断, 岗位画像, JD, 简历筛选, 面试问题, 试用期任务, or when a hiring request is vague and should be diagnosed from business goals and organizational gaps."
---

# Business Hiring Diagnosis

## Overview

Use this skill to diagnose hiring from the business problem backward. Do not start by polishing a job title; first identify the business goal, growth path, organizational gap, and the minimum evidence needed to prove a candidate can solve the problem.

The skill works across industries such as e-commerce, SaaS, local services, education, manufacturing, consumer goods, B2B sales, and service delivery. Keep specific brands, private meeting details, candidate identities, and local files out of reusable outputs unless the user explicitly asks to use them in the current task.

## Core Workflow

1. Extract context: industry, business stage, revenue or growth target, current channels, team setup, budget, urgency, hiring history, and the pain the boss wants solved.
2. Diagnose the business path: acquisition, conversion, repeat purchase, delivery, channel expansion, content lead generation, sales growth, management, or cost control.
3. Identify the organizational gap: model not validated, no owner, owner exists but execution is weak, specialist capability missing, process missing, or HR lacks business judgment.
4. Decide role priority: recommend which roles to hire now, which to delay, and whether to use full-time, part-time, consultant, project-based, or internal reassignment.
5. Build the talent profile: mission, hard requirements, elimination signals, transferable skills, bonus points, compensation logic, and first 14/30/60/90-day outcomes.
6. Generate the hiring assets: JD, screening rubric, interview questions, practical trial task, resume evaluation, and decision recommendation.

## Decision Rules

- If the business model is not validated, recommend a validation owner, consultant, part-time expert, or short project before a large permanent hire.
- If the model is validated but results are inconsistent, prioritize a channel or growth owner who can reproduce the path.
- If a competent owner already exists but execution is slow, prioritize execution roles with clear daily process metrics.
- If the role is expected to solve strategy, execution, content, sales, and management at once, split the job or name the trade-off clearly.
- If the company wants a junior hire to solve an expert-level business problem, warn about the mismatch and propose a lower-risk alternative.
- Prefer evidence-based screening over keyword matching. Look for numbers, ownership scope, repeated cases, channel familiarity, and stage fit.
- Always produce interview follow-up questions for weak or uncertain evidence.
- Use trial tasks to verify capability within 14 or 30 days instead of relying only on resume impressions.

## Output Modes

For business diagnosis, output:
- Business diagnosis summary
- Role priority table
- Roles to avoid hiring too early
- Talent profiles for priority roles
- JD draft
- Resume screening rubric
- Interview questions
- 14/30/60/90-day trial plan

For JD review or generation, output:
- Role mission
- Hard requirements
- Elimination signals
- Bonus points
- Boss-facing hiring rationale
- Candidate-facing JD copy

For resume screening, output:
- Recommendation: strong interview, interview, backup, reject, or manual review
- Score and confidence
- Evidence from the resume
- Risks or missing proof
- Interview follow-up questions
- Suggested trial task

## Reference Routing

Read only the reference files needed for the user request:

- `references/diagnosis-framework.md`: business diagnosis, meeting notes, industry adapters, and role priority logic.
- `references/role-archetypes.md`: reusable role archetypes, missions, hard requirements, red flags, and trial tasks.
- `references/resume-scoring-rubric.md`: resume scoring, evidence standards, confidence rules, and interview follow-ups.
- `references/output-templates.md`: Chinese output templates for diagnosis reports, role profiles, JDs, resume reviews, and trial plans.

When the user provides a meeting transcript, start with `diagnosis-framework.md`. When they ask which roles to hire, combine `diagnosis-framework.md` and `role-archetypes.md`. When they ask about resumes, combine `role-archetypes.md` and `resume-scoring-rubric.md`. When they ask for a deliverable, use `output-templates.md`.
