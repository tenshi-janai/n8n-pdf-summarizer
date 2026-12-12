# PDF Summarizer

**Drop a PDF into a Google Drive folder and get its summary by email.**
Built September 2025.

A Google Drive trigger checks a folder every minute. When a file is created there, the workflow downloads it, extracts the PDF text, has an AI agent on Google Gemini summarize it (the prompt asks for fewer than five sentences), and sends the summary through Gmail. If no text can be extracted, the prompt has the model reply with an error message instead.

![Workflow canvas](screenshots/canvas.jpg)

## Nodes

| # | Node | Type | Role |
|---|---|---|---|
| 1 | Google Drive Trigger | Drive Trigger | Polls one folder every minute for created files |
| 2 | Download file | Google Drive | Downloads the new file by ID |
| 3 | Extract from File | Extract From File | Extracts PDF text |
| 4 | AI Agent | LangChain Agent | Prompt asks for a summary of fewer than 5 sentences, or an error message if the text is empty |
| 5 | Google Gemini Chat Model | Gemini | Language model (`models/gemini-2.5-flash`) |
| 6 | Simple Memory | Window Buffer Memory | Keyed by `$execution.id` |
| 7 | Send a message | Gmail | HTML email with the file name and summary |

## Stack

n8n · AI Agent (LangChain) · Google Gemini 2.5 Flash · Google Drive · Gmail

## Screenshots

| Drive trigger | Extract from File |
|---|---|
| ![Drive trigger](screenshots/drive-trigger-node.jpg) | ![Extract from File](screenshots/extract-from-file-node.jpg) |

| AI Agent | Gemini chat model |
|---|---|
| ![AI Agent](screenshots/ai-agent-node.jpg) | ![Gemini](screenshots/gemini-model-node.jpg) |

![Email result](screenshots/email-summary.jpg)

Full documentation: [docs/documentation.pdf](docs/documentation.pdf). The n8n printout of the workflow is [docs/workflow-export.pdf](docs/workflow-export.pdf).

## Setup

1. Import `workflow.json` into n8n.
2. Add Google Drive and Gmail (OAuth2) credentials and a Google Gemini API key.
3. Set the trigger's folder and the Gmail recipient to your own.
4. Activate the workflow.

## Known limitations

- Only PDFs are handled. Any other file type reaches the agent with empty text and returns the error message.
- Simple Memory is keyed per execution, so it always starts empty and adds nothing. It can be removed.
- Polling every minute means up to a minute of delay. Subfolders are not watched.

## Author

Angel Lee Sotes
