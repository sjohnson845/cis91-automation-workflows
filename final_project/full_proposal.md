# Final Project Proposal for CIS-091 Agentic Automation
**Fall 2026 — Stephen Johnson**

# Character Based Literacy AI: An AI-Assisted Teacher Edition

**System Name:** Character Based Literacy AI (CBL-AI)

**Description:** An n8n automation system that retrieves established literature lesson plans and uses AI to help teachers adapt instruction to their students, available time, and teaching priorities while preserving the curriculum's core instructional principles.

## 1. Problem Statement

Teachers need high-quality instructional materials that are ready to use but flexible enough to accommodate different students, reading abilities, class schedules, and instructional goals. Many curriculum systems emphasize standardized sequences and scripted instruction, limiting teachers' ability to use their professional judgment.

Character Based Literacy (CBL) is a literature-based English curriculum I developed at Santa Clara University's Markkula Center for Applied Ethics with my major coauthors, Tom Kostic and Kim McCauley, and other contributors. The program includes complete instructional materials for 115 novels and has been used extensively in juvenile justice, alternative education, and Catholic schools. Teachers continue using it today, including in Orange County community schools and Los Angeles Catholic schools.

CBL uses compelling literature to explore how characters develop over time through their choices, relationships, responsibilities, and changing understanding of themselves. Its central instructional principle is **Read, Think, Write—Every Day**.

Lessons follow the PRREE framework Gail Tompkins developed at Fresno State University: Prepare, Read, Respond, Explore, and Extend. The framework provides 11 instructional steps, but it is not scripted. Teachers are encouraged to select, modify, or replace activities to meet their students' needs.

An important feature of CBL is its writing sequence. Short daily writing exercises deliberately build toward a culminating project, such as an essay or autobiography. Students gradually develop the components of a substantial piece of writing, making the final assignment more manageable and helping them build confidence.

The proposed system will make these established materials easier to adapt while respecting teachers' professional expertise.

**Initial users:** Teachers using *The Pigman* by Paul Zindel, particularly those working with students who have significant reading challenges.

## 2. Proposed System and Architecture - Workflow

The prototype will use *The Pigman* by Paul Zindel as its initial novel. Source materials include daily lesson plans, independent-study packets, writing activities, and assessments in Word and PDF formats. A small selection of lessons will be prepared as structured records for the initial demonstration.

A teacher will submit a request through an n8n form specifying:

- The lesson or day being taught
- General student reading needs and instructional supports
- Available instructional time
- Desired focus, such as discussion, vocabulary, writing, or character analysis

The automation will retrieve the relevant original lesson and instructional guidance, then use AI to produce an adapted lesson for teacher review.

The AI-assisted lesson adaptation process will preserve the daily commitment to reading, thinking, and writing while allowing teachers to omit or modify individual PRREE activities. It will also consider the relationship between daily writing prompts and the culminating writing project established for the novel.

**Proposed Architecture Diagram – System Workflow**

![Character Based Literacy AI (CBL-AI) system workflow](CBL-AI-Workflow.png)

The minimum workflow will demonstrate input validation, data transformation, lesson retrieval, AI integration, structured output, error handling, and persistent logging. A reusable retrieval sub-workflow will separate curriculum access from lesson adaptation.

**AI-Assisted Workflow Development:** I will use pi, the AI coding agent introduced in the course, to help construct and refine n8n workflows through the n8n REST API. Pi will generate workflow configurations from detailed specifications, which I will inspect, test, and revise before use. This applies the course's agent-assisted development approach while retaining responsibility for system design and operation. Pi is a development tool, not a required component of the teacher-facing system.

## 3. External APIs and Services

**OpenRouter API:** Provides access to an AI language model that can interpret the original lesson, understand the teacher's request, and generate an appropriate instructional adaptation.

**Google Drive API:** Provides access to prepared lesson records and, in a later phase, storage for teacher-approved adaptations. Original Word documents remain the authoritative curriculum sources.

**n8n REST API:** Allows pi to create, inspect, and update workflows on the course n8n server. This API supports development and testing rather than the teacher-facing lesson adaptation process.

**n8n Data Tables:** Stores request metadata, workflow outcomes, and error information. This is an internal n8n capability rather than an external API.

## 4. AI Usage

An AI-assisted lesson adaptation process is appropriate because adapting an instructional lesson requires interpreting language, understanding context, and making recommendations that cannot easily be expressed through fixed rules.

The AI-assisted lesson adaptation process will:

- Recommend which activities to retain, shorten, replace, or omit.
- Adapt vocabulary instruction, discussion questions, and writing supports for different learners.
- Preserve intellectually challenging literary questions even when students need additional reading support, including audio-supported reading.
- Maintain the connection between daily writing and the novel's culminating writing project.
- Explain the instructional reasoning behind recommended changes.

Rule-based logic will handle input validation, lesson selection, routing, and logging. AI will handle the interpretive and generative tasks.

The AI-assisted lesson adaptation process will not replace teacher judgment. Teachers will review proposed adaptations before using them and may accept, modify, or reject the recommendations. The system will not evaluate students' moral character or make judgments about individual students.

Pi will serve a separate AI role during development: translating workflow specifications into n8n configurations. These configurations will be reviewed and tested rather than trusted automatically.

## 5. Risk Assessment and Error Handling

**AI accuracy and instructional quality:** The AI-assisted lesson adaptation process might invent details about the novel, misinterpret the original lesson, or produce an adaptation inconsistent with CBL principles. The workflow will use retrieved source materials, structured prompts, output checks, and teacher review.

**Loss of instructional coherence:** Shortening lessons might eliminate important activities or disconnect daily writing from the final project. The system will check for reading, thinking, and writing opportunities and reference the established writing sequence. It will not require every PRREE activity to appear in every adaptation.

**API or workflow failures:** External services may become unavailable, return errors, or exceed usage limits. The system will use error handling, limited retries where appropriate, and persistent logs. The original lesson will remain available if adaptation fails.

**Privacy and security:** The prototype will use fictional or general classroom profiles rather than identifiable student information. I will store API credentials securely, and workflow logs will not contain student records.

**Agent-generated workflow errors:** Pi may generate incorrect node configurations, invalid API requests, or unintended changes to existing workflows. I will use separately named development workflows, inspect generated configurations, and manually test each workflow. I will maintain backups of working versions and instruct pi not to delete, activate, or deactivate workflows.

**Teacher control:** AI-generated lessons will be clearly identified as adaptations. The original curriculum materials will remain unchanged, and teachers will retain responsibility for instructional decisions.

## 6. Expected Outcome

The final project will demonstrate a working n8n automation that retrieves selected lessons from *The Pigman*, accepts teacher requests for instructional adaptations, uses AI to generate proposed changes, and presents the results for teacher review.

The minimum working prototype will include a teacher request form, retrieval of prepared lesson materials, an OpenRouter AI call, structured output, error handling, and logging through n8n Data Tables.

If time permits, I will extend the system to support a separate teacher approval and revision workflow and automatically store approved lessons in Google Drive.

I will use pi to assist with workflow construction and modification, while independently reviewing and testing the generated workflows.

The prototype will be evaluated using several instructional scenarios, including shorter class periods, students with significant reading difficulties, alternative writing activities, and error conditions. Experienced CBL teachers may also review selected outputs for instructional usefulness and fidelity to the curriculum.

The longer-term goal is to develop Character Based Literacy AI into a freely available educational resource, potentially in cooperation with the Markkula Center for Applied Ethics. The project could eventually support additional novels, independent-study formats, and AI-assisted literary discussions.

The guiding principle is simple:

> Provide teachers with excellent, ready-to-use instructional tools, while giving them the freedom and support to make them better.

## Illustrative Lesson — *The Pigman*, Day 15: Responsibility Requires Action

Day 15 provides a useful prototype because the novel's conclusion brings its central moral questions into focus. After reading Chapter 15, students examine John's realization that no one else is to blame for their choices (John and Lorraine’s betrayal of Mr. Pignati) and that their lives will be what they make of them. Students discuss responsibility, guilt, loss, and the consequences of decisions, then write a short argument connecting the novel's conclusion to their own understanding of responsibility.

For example, a teacher might request: “Adapt Day 15 for a 30-minute class with students who have significant reading difficulties. Preserve the central discussion about responsibility and the daily writing assignment.”

The AI-assisted lesson adaptation process would use the original lesson to recommend a shorter sequence, potentially combining the timeline review and character analysis, using supported reading or read-aloud, selecting a few essential discussion questions, and preserving the writing prompt. The teacher would decide which recommendations to use.

This example demonstrates the system's central purpose: adapting instructional activities without sacrificing intellectual challenge, the integrity of the literature, or teacher judgment.

## Potential Spring 2027 Extension

Thinking ahead to proposed additions to the program at COD with the NVIDIA DGX Spark, I’d like to consider how this project might develop further in the spring. I realize this is a reach since I don’t know what options will exist at COD, and I don't know much about NVIDIA DGX Spark, but I am interested in sovereign AI.

Assuming the NVIDIA DGX Spark systems are available for student use in the spring semester, I would like to explore extending the CBL-AI project to include a locally hosted AI environment. This extension would preserve the educational purpose, instructional framework, and core automation workflow of the current project while providing an opportunity to compare cloud-based and locally hosted AI solutions. The comparative evaluation would examine instructional quality, accuracy, data privacy, performance, operating costs, resilience, and maintainability, including the ability to continue operating during internet or cloud service disruptions. This would also provide an opportunity to explore how locally hosted AI and automation systems might address growing concerns among schools and educational nonprofits about data security, privacy, and dependence on centralized technology providers. The scope and technical design of this extension would depend on the availability and configuration of the NVIDIA DGX Spark systems and the spring capstone course requirements. So this is just a first hypothesis.

**Future Architecture Diagram – System Workflow with Local AI**

![Character Based Literacy AI future local AI architecture](CBL-AI-Future-Local-AI-Workflow.png)

*Note: I used ChatGPT to prepare the diagrams in this proposal from my drawings.*
