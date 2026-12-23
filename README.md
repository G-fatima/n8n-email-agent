# AI Email Agent (n8n)

An AI-powered email assistant built with [n8n](https://n8n.io). Chat with the agent, tell it who the email is for, and it writes a professional email. After you confirm, it sends the email through Gmail.

## What it does

- Starts a chat session through the n8n chat trigger.
- Asks for the details it needs before writing: **the recipient's name, your name, and a subject line** (it can write the subject for you).
- Writes a clear, professional email with no placeholders such as `[Boss Name]` or `[Your Name]`.
- Shows you the draft and asks **"Shall I send this?"**.
- Sends the email through your Gmail account after you say yes.

## Tech stack

| Part | Tool |
|------|------|
| Automation platform | n8n |
| LLM | Groq (`openai/gpt-oss-20b`) |
| Email | Gmail (Send a message tool) |
| Memory | Simple Memory (keeps the chat context) |
| Interface | n8n Chat Trigger |

## How it works

```
Chat Trigger -> AI Agent -> Groq Chat Model
                         -> Simple Memory
                         -> Gmail tool (send message)
```

1. The user sends a message in the chat.
2. The AI Agent follows its system prompt and asks for any missing details.
3. Once it has everything, it writes the email and shows the draft.
4. The agent sends the email through the Gmail tool only after the user confirms.

## Setup

1. Open n8n (Cloud or self-hosted).
2. Create a new workflow, then choose **Import from File** and select `workflow.json`.
3. Add your own credentials:
   - **Groq API** key: https://console.groq.com
   - **Gmail OAuth2** account
4. Click **Publish**, then open the chat URL to try it.

> Credentials are not included in the exported workflow. You must add your own.

## Example conversation

```
You:   Send an email about the wedding on 27 Dec 2026, barat 4 to 8 pm, to ali@example.com
Agent: I need the recipient's name, your name and a subject line.
You:   Recipient is Ali, my name is Fatima, add the subject yourself.
Agent: Subject: Wedding Invitation - 27 December 2026
       Dear Ali, ... Best regards, Fatima
       Shall I send this?
You:   yes
Agent: Your email has been sent to ali@example.com.
```

## Screenshots

### Workflow
![Workflow canvas](images/workflow.png)

### Chat demo
The agent asks for the missing details, then writes the email.

![Chat start](images/chat-start.png)

The agent shows the draft, asks for confirmation, and sends it after "yes".

![Email draft and send](images/chat-send.png)

## Safety note

The confirmation step is only an instruction in the agent's prompt. It is not a hard approval gate. If you make the chat public, anyone with the link could make the agent send email from your Gmail account. For public use, switch the Gmail tool to **Create a draft**, or add a human approval step.

## License

MIT
