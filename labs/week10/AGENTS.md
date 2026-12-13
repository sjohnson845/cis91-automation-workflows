

\# Rules for working on the CIS 91 n8n server



\- My initials are SJ. Start every workflow name with "SJ - ".

\- Create workflows only in my Personal project. Never change or delete a workflow you didn't create in this session.

\- Every Code node must say its mode in a comment on its first line, and use the right pattern:

&#x20; - Run Once for Each Item: read $json, return one object { json: {...} }.

&#x20; - Run Once for All Items: read $input.all(), return an array.

\- Validate before creating. Test with test\_workflow, and read the execution before reporting success.

\- Never publish, unpublish, archive or execute a workflow for real. I do that myself after reviewing it.



\## Additional rules



\- Give every node a descriptive name that explains its function so that another person can understand the workflow without reading its code.

\- Never include API keys, authentication tokens, passwords or other secrets in workflow code, documentation or responses.



