# CBL-AI Teacher Assistant

## Technical Documentation

| Document information | Details                                            |
|----------------------|----------------------------------------------------|
| **Developer**        | Stephen Johnson                                    |
| **Course**           | AI Automation, College of the Desert               |
| **Term**             | Fall 2026                                          |
| **Version**          | 1.0                                                |
| **Project status**   | Functional proof of concept — not production-ready |

------------------------------------------------------------------------

# 1. System Overview

## Purpose and Educational Context

The CBL-AI Teacher Assistant was developed as a functional proof of
concept for integrating artificial intelligence and workflow automation
into the established Character Based Literacy (CBL) curriculum. Although
developed within the context of an AI Automation course, the project
represents the initial stage of a broader initiative to support teachers
in adapting instructional materials to diverse student learning needs
while preserving curricular integrity and professional teacher judgment.

Character Based Literacy emphasizes reading, thinking, and writing every
day. Its instructional framework provides a structured approach to
literacy development, critical thinking, character development, and
ethical reflection. The automation assists teachers in adapting existing
instructional materials rather than replacing the original curriculum or
the professional judgment of the teacher. Potential applications include
differentiated instruction, accessibility, individual student
accommodations, and augmentative and alternative communication (AAC).

The prototype uses Day 15 of *The Pigman* as its instructional source. A
separately developed Python program converts the original Microsoft Word
lesson into structured JSON, providing machine-readable instructional
content for the automation.

## System Architecture

The system integrates structured curriculum data, cloud storage,
artificial intelligence, workflow automation, human review, and
centralized event logging. The diagram below summarizes the main
workflow and its supporting logging and error-handling workflows.

<figure>
<img src="diagrams/CBL_AI_Architecture.png"
alt="CBL-AI Teacher Assistant System Architecture" />
<figcaption aria-hidden="true">CBL-AI Teacher Assistant System
Architecture</figcaption>
</figure>

*Figure 1. CBL-AI Teacher Assistant system architecture. The
accompanying architecture document is available as
[CBL_AI_Architecture.pdf](diagrams/CBL_AI_Architecture.pdf).*

## Workflow Inventory

| Workflow                                  | Purpose                                                                                                                                                                                                                     |
|-------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [**CBL-AI Teacher Assistant - Final Demo**](workflows/CBL-AI_Teacher_Assistant_Final_Demo.json) | Main instructional workflow. It collects teacher input, retrieves and validates lesson data, generates an AI-assisted adaptation, formats the result, and presents it for teacher review, approval, rejection, or revision. |
| [**CBL Event Logger**](workflows/CBL_Event_Logger.json)                      | Reusable sub-workflow that receives standardized event information and writes records to the persistent n8n Data Table named `CBL Event Log`.                                                                               |
| [**CBL Error Handler**](workflows/CBL_Error_Handler.json)                     | Error-triggered workflow that captures unexpected execution failures, prepares a standardized error record, and sends it to the CBL Event Logger.                                                                           |

Separating instructional processing, event logging, and error handling
supports modularity and provides a foundation for future maintenance and
expansion.

# 2. Technical Implementation

## External APIs and Services

| Service                          | Purpose                                                                                                      | Authentication or access                                                      |
|----------------------------------|--------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| **Amazon Web Services (AWS) S3** | Stores and supplies the structured CBL lesson file used by the main workflow.                                | AWS credentials configured and managed through n8n.                           |
| **OpenRouter**                   | Provides API access to the language model used for initial instructional adaptation and subsequent revision. | OpenRouter API key stored in n8n credentials.                                 |
| **n8n Data Tables**              | Provides persistent storage for operational event records.                                                   | Internal n8n workflow access; the logger writes to the `CBL Event Log` table. |

The language model configured for the prototype is
`deepseek/deepseek-v4.1-flash-1017`. Credentials are managed through n8n
rather than embedded directly in workflow prompts or code. The workflow
exports do not contain the secret credential values.

## Data Flow and Transformation

1.  **Teacher intake.** The n8n Teacher Intake Form collects the
    instructional focus, student learning needs, available instructional
    time, and additional teacher instructions. The form explicitly tells
    users not to enter student names or personally identifiable
    information.
2.  **Lesson retrieval.** The main workflow retrieves
    `pigman_day_15_test.json` from the AWS S3 development bucket
    `resultsmatter-cbl-development`.
3.  **Parsing and validation.** The downloaded file is parsed into JSON.
    The validation step checks for the expected lesson object and lesson
    identifier. Invalid or incomplete data is routed to a
    validation-error logging path rather than continuing to AI
    generation.
4.  **Input combination and AI generation.** Valid lesson content is
    combined with the teacher’s intake information and passed to the
    OpenRouter language model.
5.  **Formatting.** The generated Markdown is converted to HTML and
    styled for teacher-facing presentation.
6.  **Teacher review.** The teacher reviews the adaptation and chooses
    to approve it, request revisions, or reject it.
7.  **Revision and completion.** Revision requests are sent to a
    revision-focused AI prompt. The workflow limits automated revision
    to two cycles. Once that limit is reached, the latest version is
    retained and further changes are left to the teacher.
8.  **Logging.** Significant events and errors are sent to the CBL Event
    Logger and stored in the `CBL Event Log` Data Table.

The prototype presents the completed resource to the teacher. It does
not automatically publish instructional materials to a learning
management system or make student placement, eligibility, or other
consequential educational decisions.

## AI Use, Prompt Design, and Rationale

AI is used for the parts of the task that require interpreting teacher
directions and developing context-sensitive instructional adaptations.
Rule-based workflow logic is used for predictable operations such as
retrieving the lesson, parsing JSON, checking required data, routing
decisions, enforcing revision limits, formatting output, and recording
events. This division keeps deterministic operations under workflow
control while using a language model for the flexible instructional
drafting task.

### Initial instructional-generation prompt

The `Generate CBL Adaptations` node uses a defined prompt that positions
the model as an instructional design assistant specializing in Character
Based Literacy. The prompt directs the model to create a supplementary,
teacher-facing resource based on the original lesson and the teacher’s
intake information.

The prompt’s principal requirements are to:

- Preserve the original lesson objectives, instructional intent,
  literary content, moral reasoning, and the CBL **Read, Think, Write**
  approach.
- Treat adaptations as supplementary resources; do not replace, rewrite,
  or simplify the original lesson.
- Maintain opportunities for critical thinking, interpretation,
  discussion, and independent reasoning.
- Distinguish accommodations that provide access from modifications that
  change learning expectations.
- Avoid inventing lesson content, quotations, objectives, or literary
  evidence; identify missing information rather than guessing.
- Use the original lesson’s five PRREE components — Prepare, Read,
  Respond, Explore, and Extend — and select at least one appropriate
  activity from each component.
- Consider the teacher’s selected instructional focus, described
  learning needs, available time, and additional directions.
- Recognize that the lesson’s 11 activities are a flexible collection
  from which teachers select according to instructional purpose and
  available time, not a mandatory set that must all be completed.

The prompt emphasizes the original CBL approach: students should
continue to engage with the literary text, think critically about it,
and write in response. Accommodations may support access and expression
without automatically lowering intellectual expectations. The structured
lesson JSON is included in the model input to ground the adaptation in
the actual curriculum rather than relying only on the model’s general
knowledge.

### Revision prompt

The `Revise CBL Adaptation` node receives the existing adaptation, the
teacher’s decision, and the teacher’s comments. It instructs the model
to return the complete revised resource rather than a summary. It
requires the model to implement each requested change visibly, preserve
previously accepted material, maintain the CBL objectives and PRREE
framework, and avoid unsupported facts or invented passages. It also
requires a final comparison of the teacher’s comments against the
revised document so that missing requested changes can be identified
before the response is returned.

The revision prompt includes a workflow-supplied revision label and
directs the model to preserve the label and previously accepted changes
across subsequent revisions. Testing showed that the model did not
always implement every requested change consistently. This is an
identified limitation, not a capability that should be assumed to work
perfectly.

## Human-in-the-Loop Decision Making

The teacher remains responsible for determining whether the generated
resource is educationally appropriate. The Teacher Review & Approval
form provides three decisions:

- **Approve:** The approved adaptation proceeds to the final
  teacher-facing display.
- **Request Revisions:** The adaptation and teacher feedback are
  returned to the language model for revision.
- **Reject:** The process ends with a rejection confirmation; the
  adaptation is not approved.

A maximum of two automated revision cycles is implemented to prevent
indefinite processing and limit unnecessary API consumption. When the
limit is reached, the workflow displays a message explaining that the
latest version has been retained and further changes must be made
manually by the teacher. The automation is intended to assist
professional decision-making, not replace it.

## Error Handling and Operational Logging

The prototype includes several reliability mechanisms:

- AWS S3 retrieval is configured to retry on failure, with a wait
  between attempts.
- Lesson JSON is parsed and checked for required lesson data and a
  lesson identifier before AI generation.
- Invalid lesson data follows a separate validation-error route and is
  sent to the Event Logger.
- The CBL Error Handler uses an n8n Error Trigger to capture unexpected
  workflow failures.
- Event logging is separated into a reusable sub-workflow.
- Automated revision is limited to two cycles.

The CBL Event Logger receives five fields:

| Field       | Description                                                                                                                |
|-------------|----------------------------------------------------------------------------------------------------------------------------|
| `workflow`  | Name or identifier of the originating workflow.                                                                            |
| `event`     | Event classification, such as `adaptation_generated`, `teacher_approved`, `lesson_validation_failed`, or `workflow_error`. |
| `lesson_id` | Identifier of the associated lesson, where available.                                                                      |
| `details`   | Descriptive information about the event or error.                                                                          |
| `status`    | Outcome indicator, such as `success` or `error`.                                                                           |

The logger’s `Receive CBL Log Event` node passes the data to
`Write CBL Event Log`, which writes it to the n8n Data Table
`CBL Event Log`.

The CBL Error Handler follows the sequence **Error Trigger → Prepare
Error Log → Event Logger**. It records the originating workflow,
classifies the event as `workflow_error`, sets the status to `error`,
and includes the last executed node and error message in the details
field. When the lesson identifier is unavailable, the error record uses
`unknown`.

The validation-error route similarly records `lesson_validation_failed`
with an error status and a description indicating that required lesson
data or the lesson identifier was missing after parsing. During
development, type-comparison configuration problems in this validation
node were identified and corrected. The valid-data path was subsequently
tested successfully. Complete end-to-end verification of every
invalid-data condition remains an area for further testing.

The current implementation also has limitations in event coverage and
classification. Not every possible teacher action or workflow transition
is yet represented by a fully verified, dynamically generated event
record. These limitations should be addressed before production
deployment.

# 3. AI Governance and Ethical Assessment

The following ratings are a formative self-assessment of the current
prototype, not an independent audit or certification of production
readiness.

| Governance principle |    Score | Justification                                                                                                                                                                                                                                                               |
|----------------------|---------:|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Transparency**     | **8/10** | The curriculum source, workflow structure, AI instructions, and teacher-review process are identifiable. More detailed model-output histories and revision records would improve traceability.                                                                              |
| **Accountability**   | **8/10** | Teachers retain authority to approve, revise, or reject generated materials. Production deployment would require stronger user authentication, defined institutional responsibilities, and more complete decision auditing.                                                 |
| **Fairness**         | **7/10** | The system is explicitly intended to support diverse learning needs while preserving instructional rigor. Systematic evaluation across disability categories, language backgrounds, and student populations remains necessary.                                              |
| **Privacy**          | **7/10** | The intake form prohibits personally identifiable information, and credentials are managed separately from workflow logic. Automated detection of sensitive information, stronger access controls, retention policies, and provider data-handling reviews remain necessary. |
| **Reliability**      | **6/10** | Core generation, review, revision, and logging capabilities are implemented. Inconsistent compliance with revision requests, limited validation coverage, and incomplete verification of all error paths prevent a higher rating.                                           |

## Ethical Considerations

AI-generated instructional resources may contain inaccuracies,
inappropriate assumptions about students, or recommendations that
unintentionally reduce academic expectations. Of particular concern is
the distinction between providing access to instruction and modifying
instructional expectations. Students with disabilities should not
automatically receive less intellectually challenging instruction simply
because they require accommodations. The prompts therefore emphasize
curricular integrity, appropriate accommodations, and teacher judgment.
Nevertheless, prompt instructions alone cannot guarantee equitable or
educationally appropriate outcomes.

Student privacy is another significant concern. Although the prototype
instructs teachers not to provide personally identifiable information, a
production system would require technical safeguards in addition to user
instructions. The system should not independently determine student
eligibility for services, establish individualized educational goals, or
make consequential educational decisions.

## Requirements Before Production Deployment

Future development should include full JSON schema validation and
expanded curriculum coverage; automated detection and protection of
sensitive student information; role-based access controls and secure
teacher authentication; more comprehensive event logging and revision
histories; systematic testing of instructional accuracy, accessibility,
and fairness; stronger verification of requested AI revisions; improved
error recovery and teacher-facing notifications; and evaluation of
cloud-based and locally hosted language models for quality, privacy,
performance, and cost.

These improvements will form part of the continuing development of the
larger CBL-AI initiative.

## The Human Purpose of CBL-AI

Character Based Literacy (CBL) is designed to support the moral
development of students and help them form a coherent moral narrative
that informs their decisions, actions, and behavior throughout their
lives. This project extends that purpose into the ethical use of
technology. It seeks not only to use automation to improve education,
but also to conduct education ethically, promote justice, and ensure
that technological innovation serves human dignity.

The project attempts to advance educational opportunity by making
high-quality instruction more accessible, particularly to students who
are less likely to receive it because of poverty, disability,
involvement in the juvenile justice system, or other adverse life
circumstances. It also seeks to give teachers greater voice and control
over instructional decisions while using AI to tailor educational
experiences to individual student needs and improve opportunities for
success. AI can be a weapon, a threat, or a tool. This project
deliberately seeks to use it as a tool in the service of students and
teachers.

Although ethical decision-making can be approached from different
philosophical traditions, a fundamental question is whether people are
treated as individuals possessing inherent dignity and agency or merely
as objects to be evaluated, managed, and controlled. This distinction is
especially important in education, where both institutional systems and
automated technologies can reduce people to data points, performance
measures, or administrative outcomes. A foundational principle of human
dignity is that people should never be treated merely as means to an
end, but always as ends in themselves. This project seeks to ensure that
students and teachers remain the purpose of education, rather than
becoming instruments of institutional efficiency or technological
achievement.

Efficiency has an important place in education and automation, but it
must not come at the expense of engagement, access, and dignity. The
purpose of this project is to use the best available technologies to
strengthen all three while respecting the rights and legitimate
interests of every stakeholder, including students, parents, teachers,
schools, and society. Ethical implementation also requires attention to
how benefits and burdens are distributed. Students and teachers should
not bear a disproportionate share of the risks and unintended
consequences of automation. As the people at the heart of education,
they should receive the greatest share of its benefits.

CBL is fundamentally a virtue-ethics program. It asks not simply whether
an action produces a desired outcome, but what kind of people we become
through our choices and actions. That question applies equally to our
use of technology. If we are not careful, we risk becoming more like
machines and less like human beings. What makes technology human-serving
is not simply its technical sophistication, but whether people
understand how it works, understand the curriculum and educational
purposes it serves, and retain meaningful freedom to accept, reject, or
challenge its use. Only then can its adoption represent a genuinely
informed and ethical choice.

These are the fundamental ethical questions underlying the CBL-AI
initiative. Its success should ultimately be measured not simply by
efficiency, productivity, or the capabilities of its technology, but by
whether it advances educational opportunity, strengthens human
relationships and agency, promotes moral development, and treats every
person involved as an end in themselves.

# 4. Testing and Evaluation

Testing was conducted iteratively during development using the
structured Day 15 lesson from *The Pigman*. The cases below summarize
the principal test paths exercised during development. Results
distinguish successful workflow execution from instructional quality or
complete verification of every edge case.

| Test case                               | Input or action                                                                       | Expected result                                                                                                                                                                                             | Actual result                                                                                                                                                                                                                                   |
|-----------------------------------------|---------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1. Initial instructional generation** | Submit the teacher intake form with valid lesson data and instructional requirements. | Retrieve and validate the lesson, generate an adaptation grounded in CBL content, format it, and present it for review.                                                                                     | The end-to-end valid-data path completed successfully during testing. The generated resource was displayed for teacher review.                                                                                                                  |
| **2. Teacher approval**                 | Select **Approve** on the review form.                                                | Complete the approval path and display the approved resource.                                                                                                                                               | The approval path was exercised. The workflow includes a teacher-approval logging path; complete event coverage remains a refinement item.                                                                                                      |
| **3. Teacher-requested revision**       | Select **Request Revisions** and enter specific feedback.                             | Return a complete revised adaptation that visibly implements the teacher’s requested changes.                                                                                                               | Revised resources were generated, but the model did not consistently incorporate every requested change. This test demonstrated the revision capability and an important quality limitation.                                                    |
| **4. Teacher rejection**                | Select **Reject** on the review form.                                                 | End the process without approving the adaptation and display a rejection confirmation.                                                                                                                      | The rejection path was exercised and the confirmation step was reached.                                                                                                                                                                         |
| **5. Revision limit**                   | Continue requesting revisions until the configured maximum is reached.                | Permit no more than two automated revisions, retain the latest version, and display the maximum-revisions message.                                                                                          | The revision-limit path was implemented and demonstrated during development. Further changes after the limit are assigned to the teacher.                                                                                                       |
| **6. Event logger**                     | Send a standardized event containing workflow, event, lesson ID, details, and status. | Write the event to the persistent `CBL Event Log` Data Table.                                                                                                                                               | The Event Logger was independently tested with a sample `Pigman_Day15` event and successfully wrote a record to the Data Table.                                                                                                                 |
| **7. Validation and error handling**    | Exercise the lesson-data validation and error-processing path.                        | Identify missing or invalid lesson data, stop the normal generation path, and record a validation failure. Unexpected execution errors should be captured by the Error Handler and forwarded to the logger. | Type-comparison configuration errors were identified and corrected during development. Subsequent valid-data processing succeeded. The invalid-data path and all unexpected-error scenarios have not yet been exhaustively verified end to end. |

## Evaluation of Results

Testing demonstrated the feasibility of combining structured curriculum
content, AI-assisted instructional design, and automated teacher review
within a single workflow. The most significant instructional limitation
was the variability of AI responses during revision. Although the model
generated revised instructional resources, it did not consistently
incorporate every requested change. This reinforces the importance of
human oversight and the need for stronger revision verification.

The prototype also demonstrated the value of separating operational
logging and error handling from the primary instructional workflow. The
Event Logger was independently tested, and the validation configuration
problems encountered during development were useful in identifying the
need for more rigorous type and schema validation. Additional testing
and refinement are necessary to ensure that all failure conditions and
teacher decisions are accurately recorded.

# 5. Conclusion

The CBL-AI Teacher Assistant establishes a functional foundation for the
continued development of AI-assisted Character Based Literacy
instructional resources. The project demonstrates the integration of
Python-generated structured curriculum data, AWS cloud storage,
language-model APIs, n8n automation, human-in-the-loop decision-making,
and persistent operational logging.

Its primary accomplishment is demonstrating that AI automation can
support differentiated and accessible instruction while preserving the
structure of an established curriculum and the professional authority of
teachers. The current implementation is a proof of concept rather than a
production-ready educational application. Its successes and identified
limitations provide a practical foundation for subsequent capstone
development and the broader implementation of the CBL-AI initiative.
