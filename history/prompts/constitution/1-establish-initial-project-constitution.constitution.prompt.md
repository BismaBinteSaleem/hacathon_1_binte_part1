---
id: 1
title: Establish Initial Project Constitution
stage: constitution
date: 2025-12-08
surface: agent
model: gemini-pro
feature: none
branch: main
user: unspecified
command: /sp.constitution
labels: [constitution, setup]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
 - .specify/templates/plan-template.md
tests:
 - none
---

## Prompt

/sp.constitution

Project: AI-Native Book + RAG Chatbot on Physical AI & Humanoid Robotics

Core principles:
- Technical accuracy (ROS 2, Gazebo, Unity, Isaac, VLA)
- Clarity for CS/engineering students
- Consistency between book, code, and RAG system
- Reproducibility of all tutorials and code

Key standards:
- Verify claims with official docs
- All code must run in Claude Code
- Docusaurus structure must follow best practices
- RAG answers must use only book content or selected text
- Writing: clear, direct, engineering-focused

Constraints:
- Book: 8–12 chapters with objectives, tools, and validated code
- RAG system: FastAPI + ChatKit/Agents + Neon + Qdrant
- Metadata for chunks: chapter, heading, chunk_id
- Deployment: Book → GitHub Pages; Chatbot → hosted API
- No hallucination allowed

Success criteria:
- Published Docusaurus book
- Fully working embedded RAG chatbot
- All robotics content validated against official sources
- End-to-end reproducibility for ROS 2, Gazebo, Isaac, and VLA workflows
- Capstone: autonomous humanoid pipeline implemented and documented

## Response snapshot

Established the initial project constitution at version 1.0.0. The constitution defines the core principles, standards, constraints, and success criteria for the project. The plan template was updated to include a constitution check.

## Outcome

- ✅ Impact: High - Establishes the foundational governance for the project.
- 🧪 Tests: None
- 📁 Files: 2 files modified
- 🔁 Next prompts: Further project setup or feature specification.
- 🧠 Reflection: The process was smooth. The constitution provides a solid framework for future development.

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): None
- Next experiment (smallest change to try): None
