# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 14 multi-provider AI chat application that provides a unified web interface for interacting with three AI providers:
- Amazon Bedrock (Claude, Llama, Mistral, Cohere models)
- OpenAI (GPT-4 series)
- Anthropic Direct API (Claude models)

The application is designed for deployment to Vercel with streaming response support.

## Development Commands

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run linter
npm run lint
```

The development server runs on http://localhost:3000 by default.

## Environment Variables

Create a `.env.local` file based on `.env.example`:

**Required for AWS Bedrock:**
- `AWS_REGION` - AWS region for Bedrock (defaults to "us-east-1")
- `AWS_ACCESS_KEY_ID` - AWS access key
- `AWS_SECRET_ACCESS_KEY` - AWS secret access key
- `BEDROCK_MODEL` - Default Bedrock model ID (e.g., "anthropic.claude-3-5-sonnet-20241022-v2:0")

**Optional for OpenAI:**
- `OPENAI_API_KEY` - OpenAI API key

**Optional for Anthropic Direct:**
- `ANTHROPIC_API_KEY` - Anthropic API key

At least one provider's credentials must be configured for the application to function.

## Architecture

The application follows a simple Next.js App Router structure:

### API Route (`app/api/chat/route.ts`)

The `/api/chat` endpoint is the core of the application and handles all AI provider interactions:

**Key Design Decisions:**
- Uses `runtime = "nodejs"` (not edge) to support all AWS SDK features
- Implements streaming responses for all three providers
- Each provider has a separate handler function: `handleBedrock()`, `handleOpenAI()`, `handleAnthropic()`
- Returns `ReadableStream` responses for real-time token streaming

**Provider-Specific Implementations:**

1. **Bedrock** (`handleBedrock`):
   - Uses `@aws-sdk/client-bedrock-runtime` with `InvokeModelWithResponseStreamCommand`
   - Formats requests in Anthropic Messages API format (required by Bedrock Claude models)
   - Converts messages to exclude system messages from array, passes them as separate `system` parameter
   - Parses streaming chunks looking for `type: "content_block_delta"` with `delta.text`

2. **OpenAI** (`handleOpenAI`):
   - Uses `openai` SDK with native streaming support
   - Direct message format passthrough (OpenAI uses compatible format)
   - Streams via `chunk.choices[0]?.delta?.content`

3. **Anthropic** (`handleAnthropic`):
   - Uses `@anthropic-ai/sdk` with `messages.stream()` method
   - Same message format conversion as Bedrock (system message separation)
   - Streams via `chunk.delta.text` from `content_block_delta` events

**Message Format:**
All providers consume messages in format: `{ role: "user" | "assistant" | "system", content: string }`

### Frontend (`app/page.tsx`)

Single-page client component implementing the chat interface:

**State Management:**
- `messages` - Current conversation messages
- `conversations` - All saved conversations (stored in localStorage)
- `provider` / `model` - Current AI provider and model selection
- `temperature` / `maxTokens` - Generation parameters
- `systemPrompt` - Optional system instruction

**Key Features:**
- Conversation history with localStorage persistence
- Export conversations to JSON
- Provider and model switching in UI
- Advanced settings panel (temperature, max tokens, system prompt)
- Auto-scroll to latest message
- Markdown rendering for AI responses (using `react-markdown`)
- Sidebar for managing saved conversations

**Streaming Implementation:**
The frontend reads the streaming response using the Fetch API's `ReadableStream` reader:
```typescript
const reader = response.body?.getReader();
const decoder = new TextDecoder();
while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  const chunk = decoder.decode(value);
  // Append chunk to assistant message
}
```

### Model Lists

Models are hard-coded in `app/page.tsx` in three constants:
- `BEDROCK_MODELS` - Claude, Llama, Mistral, Cohere models available via Bedrock
- `OPENAI_MODELS` - GPT-4 variants
- `ANTHROPIC_MODELS` - Claude models via direct API

When adding new models, update the appropriate constant with value (model ID) and label (display name).

### Styling

- Tailwind CSS v3 for styling
- Dark mode support via `prefers-color-scheme` media query
- Custom CSS variables in `app/globals.css`: `--background`, `--foreground`
- Custom scrollbar styling for webkit browsers
- Responsive design with mobile support

### Path Aliases

TypeScript path alias configured in `tsconfig.json`:
- `@/*` maps to `./*` (project root)

This differs from typical Next.js projects that map to `./src/*`.

## Deployment

The project includes `vercel.json` for Vercel deployment configuration:
- Specifies build/dev/install commands
- Pre-configures environment variable descriptions
- Sets deployment region to `iad1` (US East)

To deploy:
1. Push to GitHub
2. Import project in Vercel dashboard
3. Add required environment variables
4. Deploy

## Important Implementation Notes

### AWS Bedrock Model Access
- Models must be explicitly enabled in AWS Bedrock Console before use
- Different AWS regions support different models (us-east-1 recommended)
- IAM credentials need `bedrock:InvokeModel` permission

### Streaming Response Format
- All providers return plain text streams (not SSE format)
- No chunked encoding headers or special formatting
- Direct text chunks that are concatenated on client side

### Conversation Management
- Conversations auto-save on new chat or conversation switch
- localStorage used for persistence (client-side only)
- No backend persistence or user authentication

### Error Handling
- Provider handler functions throw errors that are caught in main POST handler
- Errors returned as JSON with 500 status
- Frontend displays error messages as assistant responses
