# CBL-AI Teacher Assistant

An AI-supported instructional planning prototype for the Character Based
Literacy (CBL) curriculum. The project demonstrates how structured
curriculum content, cloud storage, language-model services, and workflow
automation can help teachers develop supplementary instructional
adaptations while retaining professional review and decision-making
authority.

## Project Status

**Functional proof of concept --- not a production-ready educational
application.**

The prototype uses *The Pigman*, Day 15, as its demonstration lesson. It
supports teacher intake, lesson retrieval, AI-assisted adaptation
generation, HTML presentation, teacher approval, revision requests,
rejection, revision limits, and operational logging.

## Architecture

The project uses three n8n workflows:

1.  **CBL-AI Teacher Assistant -- Final Demo:** Main instructional
    workflow.
2.  **CBL Event Logger:** Writes standardized workflow events to the n8n
    Data Table `CBL Event Log`.
3.  **CBL Error Handler:** Captures unexpected workflow execution errors
    and forwards error details to the Event Logger.

The main workflow retrieves structured lesson JSON from an AWS S3
development bucket and uses OpenRouter to access the DeepSeek language
model for initial generation and revision.

See the [technical documentation](final_project/documentation.md), the
[system architecture diagram](diagrams/CBL_AI_Architecture.pdf), and the
[architecture image](diagrams/CBL_AI_Architecture.png).

## Repository Contents

``` text
CBL-AI-Teacher-Assistant/
├── README.md
├── final_project/
│   └── documentation.md
├── diagrams/
│   ├── CBL_AI_Architecture.pdf
│   └── CBL_AI_Architecture.png
└── workflows/
    ├── CBL-AI_Teacher_Assistant_Final_Demo.json
    ├── CBL_Event_Logger.json
    └── CBL_Error_Handler.json
```

## Technologies

-   **n8n:** Workflow automation, forms, routing, human review, and
    supporting sub-workflows.
-   **Amazon S3:** Structured CBL lesson storage and retrieval.
-   **OpenRouter:** Language-model API access.
-   **DeepSeek:** AI-assisted instructional generation and revision.
-   **JSON:** Structured curriculum data.
-   **Markdown and HTML:** Generated instructional resource formatting
    and presentation.
-   **n8n Data Tables:** Persistent event logging.
-   **Python:** Conversion of the original Word lesson into structured
    JSON.

## Setup and Configuration

This repository contains workflow exports for review and import. To run
the prototype, an n8n environment and appropriately configured
credentials are required.

1.  Import the main teacher-assistant workflow and the two supporting
    workflows into n8n.
2.  Configure AWS credentials with access to the S3 development bucket
    and the demonstration lesson file.
3.  Configure an OpenRouter API credential for the language model used
    by the workflow.
4.  Confirm that the `CBL Event Log` Data Table is available to the
    Event Logger.
5.  Verify the workflow-to-workflow references and form settings in the
    target n8n environment.
6.  Test the configuration with non-identifying demonstration data
    before use.

**Do not commit API keys, AWS access keys, passwords, student records,
or other confidential information to this repository.** The prototype's
intake instructions prohibit entering student names or personally
identifiable information. Production use would require additional
privacy, security, and governance controls.

## Using the Demonstration

The teacher submits instructional requirements through the intake form.
The workflow retrieves and parses the selected CBL lesson, generates a
supplementary adaptation, formats the result for teacher review, and
offers three decisions:

-   **Approve** the adaptation.
-   **Request Revisions** with additional teacher comments.
-   **Reject** the adaptation.

The workflow permits up to two automated revision cycles. Approved
resources can be printed or saved as PDF.

## Testing and Known Limitations

Development testing covered initial generation, teacher approval,
revision requests, rejection, revision-limit behavior, event logging,
and lesson validation.

Known limitations include inconsistent incorporation of all teacher
revision instructions, incomplete end-to-end verification of
invalid-data error handling, and event classifications that require
further refinement. The prototype has not undergone systematic
evaluation for accessibility, fairness, privacy, or production
reliability.

See **Section 4: Testing and Evaluation** and **Section 3: AI Governance
and Ethical Assessment** in the technical documentation for details.

## Ethical Purpose

CBL is intended to support students' moral development and help them
form a coherent moral narrative that informs their decisions and
behavior. This project seeks to use AI as a tool to expand educational
access, strengthen teacher agency, and preserve the dignity of students
and educators. Its success should be measured not simply by efficiency,
but by whether technology serves human development and educational
opportunity.

## Future Development

Planned work includes expanded lesson coverage, stronger schema
validation, improved revision verification, more complete event
histories, privacy and security controls, systematic accessibility and
fairness evaluation, and comparison of cloud-based and locally hosted
language models.

The current implementation is the starting point for a larger CBL-AI
initiative and future capstone development.

## License and Use

No license is specified in this project package. Confirm
intellectual-property and curriculum permissions before redistributing
CBL lesson materials or deploying the system beyond the demonstration
environment.
