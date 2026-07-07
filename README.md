# 🤖 AI Voice & Automation Agent

An AI-powered low-code automation project that integrates **ElevenLabs, Twilio, Pipedream, Model Context Protocol (MCP), Cursor IDE, and external APIs** to perform real-world actions using natural-language instructions.

The project demonstrates how AI agents can go beyond traditional text-based responses and interact with external tools to perform actions such as **initiating outbound AI voice calls and retrieving train information**.

---

## 📌 Project Overview

Traditional AI assistants mainly generate text responses.

The objective of this project is to demonstrate how AI models can interact with external tools and automation workflows to perform real-world actions.

The project contains two main use cases:

### 📞 AI Voice Bot — Leo, The AI Career Advisor

Leo is an AI-powered voice agent designed to make outbound phone calls and provide career-related guidance.

The voice agent uses:

- ElevenLabs for AI voice-agent capabilities and natural speech.
- Twilio for telephony and outbound phone calls.
- Pipedream for workflow automation and API integration.
- Cursor IDE for AI-assisted development, configuration, and testing.

### 🚆 Train Information Fetcher

The Train Information Fetcher retrieves train-related information through an external train-information API or automation workflow.

The system accepts a user request, triggers the appropriate workflow/tool, fetches the requested information, and returns the result.

---

## ✨ Features

- 📞 AI-powered outbound voice calls
- 🗣️ Natural-sounding AI voice interaction
- 🤖 Natural-language-based task execution
- 🚆 Train information retrieval
- ⚡ Automated workflows using Pipedream
- 🔗 External API and tool integration
- 🧠 Model Context Protocol (MCP) integration
- 💻 AI-assisted development using Cursor IDE
- 🔐 Secure credential management
- 🧩 Modular and extensible architecture
- 🛠️ Low-code/no-code workflow implementation

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| ElevenLabs | AI voice agent and voice generation |
| Twilio | Telephony and outbound phone calls |
| Pipedream | Workflow automation and API integration |
| Cursor IDE | AI-assisted development, testing, and MCP configuration |
| Model Context Protocol (MCP) | Connecting AI clients with external tools |
| Train Information API | Retrieving train-related information |
| GitHub | Project documentation and version control |

---

## 🏗️ System Architecture

```text
                       User Request
                             │
                             ▼
                    AI Client / AI Agent
                             │
                             ▼
                   Tool / Workflow Selection
                             │
                             ▼
                    Pipedream / MCP Tools
                             │
                ┌────────────┴────────────┐
                │                         │
                ▼                         ▼
       AI Voice Call Workflow      Train Info Workflow
                │                         │
                ▼                         ▼
       ElevenLabs + Twilio         Train Information API
                │                         │
                ▼                         ▼
        Outbound Phone Call          Train Information
```

---

## 📞 AI Voice Bot — Leo

### Overview

Leo is an AI-powered career advisor capable of initiating outbound voice calls.

The objective of this feature is to demonstrate how AI agents can interact with real-world communication systems instead of only generating text responses.

### Voice Call Workflow

```text
User Request
     │
     ▼
AI Agent Processes Request
     │
     ▼
Voice Call Tool / Workflow Triggered
     │
     ▼
Pipedream Workflow or MCP Tool
     │
     ▼
ElevenLabs Voice Agent
     │
     ▼
Twilio Telephony Integration
     │
     ▼
Outbound Phone Call
     │
     ▼
User Receives the Call
```

### Step-by-Step Process

1. The user provides a request to initiate an outbound phone call.

   Example:

   ```text
   Call the user and provide career guidance about preparing for a software engineering interview.
   ```

2. The AI client processes the request.

3. Based on the configured tools or workflows, the appropriate voice-call action is triggered.

4. The request is sent to the configured Pipedream workflow, MCP tool, or ElevenLabs voice-agent integration.

5. ElevenLabs handles the AI voice-agent functionality and generates natural speech during the interaction.

6. Twilio provides the telephony infrastructure required to place the outbound phone call.

7. The configured phone number receives the call.

8. Call execution details can be verified using workflow execution logs, ElevenLabs logs, or Twilio call logs.

---

## 🚆 Train Information Fetcher

### Overview

The Train Information Fetcher allows a user to request train-related information through a natural-language command.

### Workflow

```text
User Request

"Get information for train number XXXXX"

        │
        ▼

AI Client / Agent

        │
        ▼

Train Information Tool

        │
        ▼

Pipedream Workflow / MCP Integration

        │
        ▼

Train Information API

        │
        ▼

API Response

        │
        ▼

Formatted Train Information
```

### Step-by-Step Process

1. The user enters a train-related request.

2. The AI client understands the request.

3. The appropriate train-information tool or workflow is selected.

4. The workflow sends the required parameters to the configured train-information API.

5. The external API processes the request.

6. Train information is returned.

7. The workflow formats the API response.

8. The final information is displayed to the user.

---

## 🔌 Pipedream Integration

Pipedream is used as the automation and integration layer of the project.

Depending on the configured workflow, it can:

- Receive requests.
- Connect external applications and APIs.
- Manage authentication.
- Execute workflow steps.
- Transform API responses.
- Return workflow results.
- Expose tools to compatible AI clients through MCP.

### General Workflow

```text
Request
   │
   ▼
Pipedream Trigger / MCP Tool
   │
   ▼
Input Validation
   │
   ▼
External Service or API
   │
   ▼
Process Response
   │
   ▼
Return Result
```

---

## 🧠 Model Context Protocol (MCP)

Model Context Protocol is used to connect compatible AI applications with external tools.

Instead of manually implementing every integration directly inside an application, an MCP-compatible client can connect to configured MCP servers and access the tools exposed by them.

### General MCP Flow

```text
User Prompt
     │
     ▼
AI Client
     │
     ▼
Available MCP Tools
     │
     ▼
Appropriate Tool Selected
     │
     ▼
Tool Execution
     │
     ▼
External Service / API
     │
     ▼
Result Returned
```

---

## 💻 Cursor IDE

Cursor IDE was used for AI-assisted development and experimentation.

It can be used to:

- Configure MCP servers.
- Connect available MCP tools.
- Test natural-language instructions.
- Generate and modify project files.
- Debug workflow integrations.
- Understand API responses.
- Assist with documentation.

---


## ⚙️ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Voice-Automation-Agent.git
```

Navigate to the project directory:

```bash
cd AI-Voice-Automation-Agent
```

---

### 2. Configure Required Services

Create accounts and configure the services used by your implementation:

- ElevenLabs
- Twilio
- Pipedream
- Train-information API provider
- Cursor IDE

---

### 3. Configure the AI Voice Agent

Create and configure an AI voice agent.

Depending on your implementation:

1. Create the agent.
2. Select the required voice.
3. Configure the system prompt.
4. Configure the first message.
5. Configure the language.
6. Connect the telephony integration.
7. Test the voice agent.

Example system prompt:

```text
You are Leo, an AI Career Advisor.

Your responsibility is to provide concise, professional, and helpful career guidance.

You can assist users with:

- Resume preparation
- Interview preparation
- Career planning
- Technical learning guidance
- Job search strategies

Never request passwords, authentication tokens, banking information, or other sensitive credentials.
```

---

### 4. Configure Twilio

Configure the required telephony integration.

Depending on your implementation:

1. Create or use a Twilio account.
2. Configure an eligible phone number.
3. Connect Twilio with the voice-agent workflow.
4. Configure the destination phone number.
5. Test an outbound call.

> Trial accounts and telephony providers may restrict which phone numbers can receive calls.

---

### 5. Configure Pipedream

Create the required workflows or MCP tools.

Possible workflows include:

```text
Voice Call Workflow

Trigger
   ↓
Receive Request
   ↓
Validate Input
   ↓
Trigger Voice Agent / Calling Service
   ↓
Receive Execution Result
   ↓
Return Response
```

and:

```text
Train Information Workflow

Trigger
   ↓
Receive Train Information Request
   ↓
Call Train Information API
   ↓
Process API Response
   ↓
Return Train Information
```

---

### 6. Configure MCP in Cursor

If your implementation uses MCP, connect the configured MCP server to Cursor.

After configuration:

1. Verify that the MCP server is connected.
2. Verify that the required tools are available.
3. Test the tools with a simple request.
4. Confirm successful execution using workflow logs.

---

### 7. Test the Voice Bot

Example request:

```text
Use the configured voice-call tool to initiate an outbound call and provide career guidance about preparing for a technical interview.
```

Expected result:

```text
Request Received
        ↓
Voice Workflow Triggered
        ↓
Voice Agent Started
        ↓
Twilio Initiated Outbound Call
        ↓
Phone Received Call
```

---

### 8. Test the Train Information Fetcher

Example request:

```text
Use the configured train-information tool to retrieve information for train number XXXXX.
```

Expected result:

```text
Request Received
        ↓
Train Tool Triggered
        ↓
External API Called
        ↓
Train Data Retrieved
        ↓
Result Returned
```

---

## 🔐 Environment Variables

Never commit API keys, authentication tokens, account credentials, private phone numbers, or webhook secrets to GitHub.

Create a `.env.example` file:

```env
# Twilio

TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=your_twilio_phone_number


# ElevenLabs

ELEVENLABS_API_KEY=your_elevenlabs_api_key
ELEVENLABS_AGENT_ID=your_agent_id


# Pipedream

PIPEDREAM_ENDPOINT=your_pipedream_endpoint


# Train Information API

TRAIN_API_KEY=your_train_api_key
TRAIN_API_ENDPOINT=your_train_api_endpoint
```

---

## 🔒 .gitignore

Add the following entries:

```gitignore
.env
.env.local
.env.production

*.key
*.pem

node_modules/

.vscode/
.idea/

.DS_Store
Thumbs.db
```

---



### MCP Configuration

```text
screenshots/mcp-configuration.png
```

![MCP Configuration](screenshots/mcp-configuration.png)

### Voice Agent Dashboard

```text
screenshots/voice-agent-dashboard.png
```

![Voice Agent Dashboard](screenshots/voice-agent-dashboard.png)

### Successful Call Execution

```text
screenshots/successful-call-log.png
```

![Successful Call Log](screenshots/successful-call-log.png)

### Train Information Output

```text
screenshots/train-info-output.png
```

![Train Information Output](screenshots/train-info-output.png)

---

## 🎥 Demo Video

A short demonstration video should show:

1. The user request.
2. The configured AI agent or tool.
3. Workflow execution.
4. Successful outbound call initiation.
5. The phone receiving the call.
6. Train-information request.
7. Train-information response.

### Demo

```text
Add your demo video link here.
```

---

## 🔐 Security Considerations

The project follows basic security practices:

- API credentials are not committed to GitHub.
- Authentication tokens are stored securely.
- Private phone numbers are hidden from screenshots.
- Workflow endpoints containing secrets are not publicly exposed.
- `.env` files are excluded using `.gitignore`.
- Public screenshots are sanitized before being uploaded.

---

## 🚀 Future Enhancements

- Two-way real-time AI voice conversations.
- Resume-based personalized career guidance.
- Retrieval-Augmented Generation (RAG) using resumes and career documents.
- Conversation memory.
- Call scheduling.
- Automatic call retry mechanisms.
- SMS fallback when calls are unanswered.
- Multilingual voice support.
- Call analytics dashboard.
- User authentication.
- Rate limiting.
- Workflow monitoring and alerting.

---

## 🎯 Key Learning Outcomes

Through this project, I gained practical experience with:

- AI voice agents.
- Workflow automation.
- API integration.
- Telephony systems.
- Model Context Protocol (MCP).
- Connecting AI applications with external tools.
- Low-code/no-code AI development.
- Secure credential management.
- AI-assisted development using Cursor IDE.
- Designing modular automation workflows.

---

## ⚠️ Disclaimer

This repository demonstrates an educational AI automation project.

The project should only be used to call users who have explicitly consented to receive automated calls.

The implementation may depend on third-party API availability, account permissions, regional telephony regulations, service limits, and pricing.

---

## 👩‍💻 Author

**Purimetla Meghana**



If you found this project useful, consider giving the repository a ⭐.

Contributions, suggestions, and improvements are welcome.
