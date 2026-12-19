# CBL-AI Teacher Assistant

An AI-supported instructional planning prototype for the Character Based Literacy (CBL) curriculum. The project demonstrates how structured curriculum content, cloud storage, language-model services, and workflow automation can help teachers develop supplementary instructional adaptations while retaining professional review and decision-making authority.

## Project Status

**Functional proof of concept — not a production-ready educational application.**

The prototype uses *The Pigman*, Day 15, as its demonstration lesson. It supports teacher intake, lesson retrieval, AI-assisted adaptation generation, HTML presentation, teacher approval, revision requests, rejection, revision limits, and operational logging.

## Architecture

The project uses three n8n workflows:

1. **CBL-AI Teacher Assistant — Final Demo:** Main instructional workflow. Handles teacher intake, lesson retrieval, AI-generated adaptations, presentation, approval, and revision decisions.
2. **CBL Event Logger:** Writes standardized workflow events to the n8n Data Table `CBL Event Log`.
3. **CBL Error Handler:** Captures unexpected workflow execution errors and forwards error details to the Event Logger.

The main workflow retrieves structured lesson JSON from an AWS S3 development bucket and uses OpenRouter to access the DeepSeek language model for initial generation and revision.

### Workflow Files

The three exported n8n workflows are available directly in the `workflows/` folder:

1. [CBL-AI Teacher Assistant — Final Demo](workflows/CBL-AI_Teacher_Assistant_Final_Demo.json) — Main instructional workflow.
2. [CBL Event Logger](workflows/CBL_Event_Logger.json) — Records standardized workflow events in the `CBL Event Log` Data Table.
3. [CBL Error Handler](workflows/CBL_Error_Handler.json) — Captures unexpected execution errors and forwards details to the Event Logger.

See the [technical documentation](documentation.md), the [system architecture diagram (PDF)](diagrams/CBL_AI_Architecture.pdf), and the [architecture image (PNG)](diagrams/CBL_AI_Architecture.png).

## Repository Contents

The final project deliverables are organized as follows:

```text
final_project/
├── README.md
├── proposal.md
├── documentation.md
├── diagrams/
│   ├── CBL_AI_Architecture.pdf
│   └── CBL_AI_Architecture.png
└── workflows/
    ├── CBL-AI_Teacher_Assistant_Final_Demo.json
    ├── CBL_Event_Logger.json
    └── CBL_Error_Handler.json
```

## Technologies

- **n8n:** Workflow automation, forms, routing, human review, and supporting sub-workflows.
- **Amazon S3:** Structured CBL lesson storage and retrieval.
- **OpenRouter:** API access to the language model.
- **DeepSeek:** AI-assisted instructional generation and revision.
- **JSON:** Structured curriculum data and workflow configuration.
- **Markdown and HTML:** Documentation and generated instructional resource presentation.
- **n8n Data Tables:** Persistent workflow event logging.
- **Python:** Conversion of the original Word lesson into structured JSON.

## Setup and Configuration

This repository contains workflow exports for review, import, and demonstration. Running the prototype requires an appropriately configured n8n environment and external service credentials.

### Requirements

- An accessible n8n instance.
- An AWS account and S3 access to the development bucket containing the demonstration lesson.
- An OpenRouter account and API key.
- Access to the DeepSeek model through OpenRouter.
- The n8n Data Table named `CBL Event Log`.

### Configuration Steps

1. Import the three JSON workflow files from the `workflows/` directory into n8n.
2. Configure AWS credentials with access to the S3 development bucket and demonstration lesson file.
3. Configure an OpenRouter API credential for the language model.
4. Confirm that the `CBL Event Log` Data Table is available to the Event Logger workflow.
5. Verify workflow-to-workflow references, form settings, and error-handler configuration in the target n8n environment.
6. Test the configuration with non-identifying demonstration data before use.

**Security warning:** Do not commit API keys, AWS access keys, passwords, student records, or other confidential information to this repository.

The prototype's intake instructions prohibit entering student names or personally identifiable information. Production use would require additional privacy, security, accessibility, and governance controls.

## Using the Demonstration

The teacher submits instructional requirements through the intake form. The workflow retrieves and parses the selected CBL lesson, generates a supplementary adaptation, formats the result for teacher review, and offers three decisions:

- **Approve:** Accept the adaptation.
- **Request Revisions:** Submit additional teacher comments for another generation cycle.
- **Reject:** Decline the adaptation.

The workflow permits up to two automated revision cycles. Approved resources can be printed or saved as PDF.

The teacher remains responsible for reviewing instructional quality, accuracy, appropriateness, and alignment with the original CBL methodology.

## Testing and Known Limitations

Development testing covered:

- Initial adaptation generation.
- Teacher approval.
- Revision requests.
- Rejection.
- Revision-limit behavior.
- Event logging.
- Lesson validation.

Known limitations include inconsistent incorporation of all teacher revision instructions, incomplete end-to-end verification of invalid-data error handling, and event classifications that require further refinement.

The prototype has not undergone systematic evaluation for accessibility, fairness, privacy, or production reliability.

See **Section 4: Testing and Evaluation** and **Section 3: AI Governance and Ethical Assessment** in the [technical documentation](documentation.md) for additional details.

## Ethical Purpose

CBL is intended to support students' moral development and help them form a coherent moral narrative that informs their decisions and behavior.

This project seeks to use AI as a tool to expand educational access, strengthen teacher agency, and preserve the dignity of students and educators. Its success should be measured not simply by efficiency, but by whether technology serves human development and educational opportunity.

## Future Development

Planned work includes:

- Expanded lesson coverage.
- Stronger schema validation.
- Improved revision verification.
- More complete event histories.
- Additional privacy and security controls.
- Systematic accessibility and fairness evaluation.
- Comparison of cloud-based and locally hosted language models.

The current implementation is a starting point for a larger CBL-AI initiative and future capstone development.

## License and Use

No license is specified in this project package. Confirm intellectual-property and curriculum permissions before redistributing CBL lesson materials or deploying the system beyond the demonstration environment.
