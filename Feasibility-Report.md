# Feasibility Report

**Kenan Velagic**  
**Zander Barth**  
**Sidarth Sirimalla**

**Supervised By:** Boulbaba Abdeljaouad

---

## Table of Contents
1. [Overview](#overview)
2. [Languages](#languages)
3. [Libraries, SDKs, and APIs](#libraries-sdks-and-apis)
4. [Code Repository Organization](#code-repository-organization)
5. [System Organization](#system-organization)
6. [Development Environment](#development-environment)
7. [Non-Trivial Requirements](#non-trivial-requirements)
8. [Mockups (Conceptual)](#mockups-conceptual)
9. [Work Policies](#work-policies)
10. [Testing Strategy](#testing-strategy)
11. [Deliverables and Milestones](#deliverables-and-milestones)

---

## Overview

EduAtlas-AI is a project focused on developing an AI-assisted lesson planning and real-time instructional support system for educators. The system aims to reduce the time educators spend creating lesson plans and to provide contextual guidance during live instruction.

EduAtlas-AI integrates a cloud-based AI model with Meta smart glasses and an optional desktop or mobile application to deliver hands-free, context-aware teaching assistance.

The platform allows educators to generate lesson planners using natural language input, refine those planners through an interactive interface, and receive real-time pacing, transition, and instructional prompts while teaching. The feasibility of this project is evaluated in terms of available technologies, development effort, system integration complexity, and team expertise.

---

## Languages

The EduAtlas-AI system will utilize multiple programming languages aligned with each platform component:

- **Python**  
  Core language for AI orchestration, context enforcement, and data preprocessing. Backend services and API coordination using Flask or FastAPI (to be determined).

- **JavaScript / TypeScript (React)**  
  Electron-based frontend dashboard for lesson planning, editing, and analytics.

- **Optional Mobile Languages**  
  - Kotlin (Android)  
  - Swift (iOS)

- **Configuration & Scripting**  
  YAML, JSON, and Bash for cloud infrastructure, CI/CD, and automation.

---

## Libraries, SDKs, and APIs

### Large Language Model (LLM) Services
A trained AI model will be used for natural-language understanding, lesson generation, and instructional suggestion logic. These services enable rapid prototyping without training a model from scratch.

### Meta Wearables SDK
The Meta Wearables SDK will integrate EduAtlas-AI with Meta smart glasses, supporting voice input, heads-up display rendering, and real-time instructional cues during live teaching sessions.

### Frontend Frameworks
- **Electron + React**: Used for the lesson planning dashboard and optional application interface.

### Backend & Infrastructure
- **Python**: Manages API requests, user sessions, and service coordination.
- **Cloud Services (Optional – AWS)**: Hosting backend services, secure storage, authentication, and scaling.

### Supporting Tooling
- **GitHub**: Version control and collaboration.
- **Jira**: Sprint planning, issue tracking, and time management.

---

## Code Repository Organization

### Branching Strategy

The EduAtlas-AI repository will follow a structured Git workflow aligned with Scrum practices:

- `main`: Stable, production-ready code at the end of each sprint.
- `development`: Latest integrated features under active development.
- `feature/`: New functionality (planner generation, glasses integration, UI components).
- `bugfix/`: Fixes for identified defects.
- `documentation`: Project documentation, setup guides, and architectural references.

All merges into `main` require review and approval to maintain stability.

---

## System Organization

EduAtlas-AI follows a modular, service-oriented architecture:

### User Input Layer
- Text or voice input from educators via app or Meta glasses.

### AI Processing Layer
- Natural-language parsing of lesson goals, constraints, grade level, and subject.
- Pedagogical context enforcement for pacing and content depth.

### Backend Coordination Layer
- Python services manage requests, session state, and inter-component communication.

### Wearable Integration Layer
- Meta glasses receive real-time prompts, pacing cues, and instructional tips.

### Data & Feedback Layer
- Optional anonymized interaction data collection to improve future recommendations.

---

## Development Environment

Each team member will develop locally using standardized configuration files stored in the GitHub repository. Environments include:

- Local Python runtimes
- Cloud-based AI API credentials (development tier)
- Meta Wearables SDK emulators or test devices (as available)
- Shared environment configuration templates

CI/CD pipelines may be introduced to automate testing and deployment of backend services.

---

## Non-Trivial Requirements

### AI Instructional Accuracy
Ensuring pedagogically appropriate lesson plans and prompts requires careful prompt design, constraint layering, and iterative evaluation.

### Real-Time Wearable Feedback
Delivering timely, non-intrusive guidance via Meta glasses introduces latency, usability, and UX challenges during live instruction.

### Privacy & Ethics
The system must respect educator and student privacy. No personally identifiable student data will be stored.

### Cross-Platform Synchronization
Two-way communication between wearable devices and applications must remain consistent and low-latency.

---

## Mockups (Conceptual)

- **Lesson Planner Dashboard**: Text-based input with generated lesson outlines and editable sections.
- **Wearable Display**: Minimal prompts (pacing reminders, transitions, instructional tips).
- **Voice Interaction Flow**: Hands-free prompt requests and confirmations.

---

## Work Policies

The team will follow a Scrum-based workflow with weekly sprints:

- **Kenan Velagic**: System architecture, cloud integration, project management, and full-stack coordination.
- **Zander Barth**: Backend services, AI experimentation, and SDK integration research.
- **Sidarth Sirimalla**: Frontend development, usability considerations, and documentation support.

All members commit to a minimum of **6 hours per week** and consistent Jira updates.

---

## Testing Strategy

Testing will include:
- Code reviews for all pull requests
- Manual validation of AI-generated outputs
- Integration testing between backend services and wearable SDKs

Given the iterative Scrum schedule, emphasis is placed on incremental validation rather than heavy upfront testing.

---

## Deliverables and Milestones

### Sprint 1
- Define system architecture  
- Set up repositories and project skeleton  
- Research AI agents and workflows  

### Sprint 2
- Planner customization interface  
- Backend API integration  
- Initial Meta glasses SDK exploration  

### Sprint 3
- Wearable prompt delivery prototype  
- Voice input handling  
- Refined instructional logic  

### Sprint 4
- Usability improvements  
- Ethical and privacy review  
- Buffer for technical risk  

### Sprint 5
- Documentation  
- Final polishing and demonstrations  

### Sprint 6
- Final presentation  
- Project submission
