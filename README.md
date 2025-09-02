# AWS Bedrock Agent Chat Application

A beautiful React chat application for interacting with AWS Bedrock agents, featuring a modern blue and white UI.

## Setup Instructions

### 1. Create Project Directory
```bash
mkdir bedrock-chat-app
cd bedrock-chat-app
```

### 2. Copy Files
Create the following directory structure and copy the corresponding files:

```
bedrock-chat-app/
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── README.md
├── public/
│   └── index.html
└── src/
    ├── App.js
    ├── App.css
    ├── index.js
    └── BedrockChatApp.js
```

### 3. Install Dependencies
```bash
npm install
```

### 4. Configure AWS Bedrock
Update the `config` object in `src/BedrockChatApp.js` with your actual AWS Bedrock details:

```javascript
const [config, setConfig] = useState({
  region: 'your-aws-region',
  agentId: 'your-agent-id',
  agentAliasId: 'your-agent-alias-id',
  sessionId: `session-${Date.now()}`,
  accessKeyId: 'your-access-key',
  secretAccessKey: 'your-secret-key',
  sessionToken: 'your-session-token' // optional
});
```

### 5. Implement AWS Integration
Replace the mock `callBedrockAgent` function with actual AWS SDK calls. Uncomment and modify the example code in the function:

```javascript
import { BedrockAgentRuntimeClient, InvokeAgentCommand } from "@aws-sdk/client-bedrock-agent-runtime";

const client = new BedrockAgentRuntimeClient({
  region: config.region,
  credentials: {
    accessKeyId: config.accessKeyId,
    secretAccessKey: config.secretAccessKey,
    sessionToken: config.sessionToken
  }
});

const command = new InvokeAgentCommand({
  agentId: config.agentId,
  agentAliasId: config.agentAliasId,
  sessionId: config.sessionId,
  inputText: message
});

const response = await client.send(command);
return response.completion;
```

### 6. Run the Application
```bash
npm start
```

The application will open in your browser at `http://localhost:3000`.

## Features

- 🎨 Beautiful blue and white theme
- 💬 Modern chat bubble interface
- 📱 Responsive design
- ⚡ Real-time message updates
- 🔄 Loading states and error handling
- 🗑️ Clear chat functionality
- ⌨️ Enter key to send messages
- 📜 Auto-scroll to latest messages

## AWS Bedrock Requirements

Before using this application, ensure you have:

1. **AWS Account** with Bedrock access
2. **Bedrock Agent** created and deployed
3. **AWS Credentials** with appropriate permissions
4. **Agent ID and Alias ID** from your Bedrock console

## Security Note

For production use, consider:
- Using AWS Cognito for authentication
- Implementing proper credential management
- Adding rate limiting and error boundaries
- Using environment variables for configuration

## Development

- Built with React 18
- Styled with Tailwind CSS
- Icons from Lucide React
- AWS SDK v3 compatible

## License

This project is provided as-is for demonstration purposes.