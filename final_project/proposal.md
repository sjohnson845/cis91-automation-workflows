# Summary Project Proposal for CIS-091 Agentic Automation
**Fall 2026 — Stephen Johnson**

# Character Based Literacy AI: An AI-Assisted Teacher Edition

**System description:** An n8n automation system that retrieves established Character Based Literacy (CBL) lessons and uses AI to help teachers adapt instruction to their students, available time, and teaching priorities while preserving the curriculum’s core instructional principles.

## 1. Problem and Intended Users

Teachers need strong, ready-to-use instructional materials that can also be adapted to different reading abilities, class schedules, and learning needs. CBL is a literature-based English curriculum I developed at Santa Clara University’s Markkula Center for Applied Ethics with major coauthors Tom Kostic and Kim McCauley. It includes materials for 115 novels and has been used in juvenile justice, alternative education, and Catholic schools. Its central principle is “Read, Think, Write—Every Day.”

CBL uses the PRREE framework—Prepare, Read, Respond, Explore, and Extend—organized around 11 instructional steps. PRREE is flexible, not scripted: teachers may select, modify, or replace activities. Daily writing deliberately builds toward a culminating project, such as an essay or autobiography. CBL-AI will make these established materials easier to adapt without displacing teacher judgment. Initial users are teachers using *The Pigman* by Paul Zindel, particularly those working with students who have significant reading challenges.

## 2. Proposed System and Architecture

The prototype will use *The Pigman* as its initial novel. The system will prepare selected daily lesson plans, independent-study packets, writing activities, and assessments as structured records for retrieval. A teacher submits an n8n Form Trigger request identifying the lesson or day, student reading needs and supports, available instructional time, and desired focus.

The workflow validates and structures the inputs, invokes a reusable lesson-retrieval sub-workflow, retrieves the original lesson and guidance, and sends that material, along with the teacher’s request, to an AI model. The system checks the proposed adaptation, presents it to the teacher, and logs it. The teacher reviews the recommendation and decides whether and how to use it. The process preserves daily reading, thinking, and writing; allows individual PRREE activities to be omitted or modified; and maintains the link between daily writing prompts and the novel’s culminating project. The system-workflow diagram illustrates retrieval, AI generation, output validation, error handling, teacher review, and an optional approval, revision, and saving loop.

![CBL-AI System Workflow](CBL-AI-Workflow.png)

## 3. APIs, Services, and AI Use

OpenRouter API provides access to an AI language model to interpret the original lesson and generate a context-sensitive instructional adaptation. Google Drive API provides access to prepared lesson records and, in a later phase, storage for teacher-approved adaptations; original documents remain the authoritative curriculum sources. The n8n REST API is used by the pi AI coding agent during development to create, inspect, and update workflows; it is not part of the teacher-facing adaptation process. n8n Data Tables provide persistent internal logging of request metadata, workflow outcomes, and error information.

AI is well-suited to interpreting language and context and generating recommendations—tasks not easily captured by fixed rules. It will recommend activities to retain, shorten, replace, or omit; adapt vocabulary, discussion, and writing supports; preserve intellectually challenging literary questions; and explain its reasoning. Rule-based logic will handle validation, lesson selection, routing, and logging.

## 4. Technical Approach and Course Requirements

The build will be structured to meet the course’s minimum technical and design requirements: at least 15 workflow nodes; at least two external services (OpenRouter and Google Drive); an AI/LLM integration; data transformation and validation; conditional routing; error handling and appropriate retries; persistent execution logging in n8n Data Tables; a real Form Trigger; an Execute Workflow sub-workflow; and a human-in-the-loop teacher review and decision point. API credentials will be managed through n8n’s Credential Manager. The prototype will use fictional or general classroom profiles, not identifiable student information.

## 5. Risk Assessment and Safeguards

Potential risks include inaccurate or invented content, loss of instructional coherence, API or workflow failures, privacy or credential exposure, errors in AI-generated workflow configurations, and loss of teacher control. Responses include grounding AI generation in retrieved source lessons; using structured prompts, output checks, and teacher review; checking for reading, thinking, and writing opportunities and preserving the culminating-project connection; using error handling, appropriate retries, and persistent logs; keeping original lessons available if adaptation fails; using general or fictional learner profiles and excluding student records from logs; and inspecting and testing pi-generated configurations in separately named development workflows while retaining backups. AI-generated lessons will be identified as proposed adaptations. Original curriculum materials will remain unchanged, and teachers will retain responsibility for instructional decisions.

## 6. Expected Outcome and Evaluation

The final project will demonstrate a working n8n automation that accepts a teacher request, retrieves a selected lesson, uses AI to generate a proposed adaptation, validates and presents it for teacher review, and records execution information. The minimum prototype includes the request form, prepared lesson retrieval, OpenRouter integration, structured output, error handling, and persistent logging. A separate approval and revision loop and automatic storage of approved adaptations in Google Drive are planned extensions if time permits.

Evaluation scenarios will include shorter class periods, significant reading difficulties, alternative writing activities, and error conditions. Experienced CBL teachers may also review selected outputs for instructional usefulness and fidelity to the curriculum.

## 7. Development Method and Longer-Term Direction

The pi AI coding agent introduced in the course will assist with constructing and refining n8n workflows through the n8n REST API. Generated configurations will be inspected, tested, and revised; pi is a development aid, not a teacher-facing component. The longer-term goal is a freely available educational resource, with possible support for additional novels, independent-study formats, and AI-assisted literary discussions.

![Future Local AI Architecture](CBL-AI-Future-Local-AI-Workflow.png)
