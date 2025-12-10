<!--
Sync Impact Report:
- Version change: 0.0.0 → 1.0.0
- List of modified principles: None (initial creation)
- Added sections: Core Principles, Key Standards, Constraints, Success Criteria, Governance
- Removed sections: None
- Templates requiring updates:
  - ✅ .specify/templates/plan-template.md
  - ✅ .specify/templates/spec-template.md
  - ✅ .specify/templates/tasks-template.md
- Follow-up TODOs: None
-->
# AI-Native Book + RAG Chatbot on Physical AI & Humanoid Robotics Constitution

## Core Principles

### I. Technical Accuracy
All technical content related to ROS 2, Gazebo, Unity, Isaac, and VLA must be accurate and reflect current best practices. Claims and tutorials must be validated against official documentation.

### II. Clarity
The material must be written for clarity, targeting computer science and engineering students. Complex topics should be broken down into understandable components.

### III. Consistency
A high level of consistency must be maintained across the book content, the provided code examples, and the behavior of the RAG system.

### IV. Reproducibility
All tutorials, code examples, and workflows must be fully reproducible by the end-user. This is a non-negotiable requirement for all published content.

## Key Standards

- **Verification**: All claims and technical statements must be verifiable with references to official documentation or primary sources.
- **Code Execution**: All code provided must be runnable within the specified Claude Code environment.
- **Structure**: The Docusaurus book structure must adhere to established best practices for documentation websites.
- **RAG Content Fidelity**: The RAG system's answers must be derived exclusively from the book's content or other specified source texts.
- **Writing Style**: The writing style must be clear, direct, and focused on an engineering audience.

## Constraints

- **Book Structure**: The book will consist of 8–12 chapters, each with clearly defined objectives, a list of tools used, and validated code.
- **Technology Stack**: The RAG system will be built using FastAPI, ChatKit/Agents, Neon for the database, and Qdrant for vector search.
- **Data Chunking**: Text chunks for the RAG system must include metadata for `chapter`, `heading`, and `chunk_id`.
- **Deployment**: The Docusaurus book will be deployed to GitHub Pages. The chatbot will be deployed as a hosted API.
- **AI Behavior**: The RAG system must not provide hallucinated or fabricated answers.

## Success Criteria

- A publicly accessible, published Docusaurus book.
- A fully functional, embedded RAG chatbot that answers queries based on the book's content.
- All robotics content is validated against official sources.
- End-to-end reproducibility for all ROS 2, Gazebo, Isaac, and VLA workflows demonstrated in the book.
- A completed capstone project demonstrating an autonomous humanoid pipeline, which is fully implemented and documented in the book.

## Governance

This Constitution is the authoritative source for project standards and principles. All development activities, reviews, and artifacts must align with it. Amendments require documentation, a clear rationale, and an approved migration plan for any affected components.

**Version**: 1.0.0 | **Ratified**: 2025-12-08 | **Last Amended**: 2025-12-08