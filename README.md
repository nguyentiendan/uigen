# Guide
- /init : scan codebase, create summary create 
  CLAUDE.md : guide Claude through your codebase, pointing out
              - Important command
              - Architecture
              - Coding style
            Allows you to give Claude specific or custom directions 
  File CLAUDE.md có thể save dưới 3 dạng sau
  1) CLAUDE.md
   - Generate with /init : file này sẽ nằm ngay tại folder code hiện tại
   - Nội dung file này sẽ bao gồm tổng quan về project, các command dev, kiến trúc core, coding style
   - Commit to source control
   - Shared with other engineer

  2) CLAUDE.local.md
   - Not shared with other engineer
   - Dùng để hướng dẫn Claude về các thông tin local, sensitive mà bạn không muốn chia sẻ
   - Contains personal instructions and customizations for Claude

  3) ~/.claude/CLAUDE.md
   - Used with all projects on your machine  
   - Contains global instructions and preferences for Claude (for all projects)
   
   
           
# UIGen

AI-powered React component generator with live preview.

## Prerequisites

- Node.js 18+
- npm

## Setup

1. **Optional** Edit `.env` and add your Anthropic API key:

```
ANTHROPIC_API_KEY=your-api-key-here
```

The project will run without an API key. Rather than using a LLM to generate components, static code will be returned instead.

2. Install dependencies and initialize database

```bash
npm run setup
```

This command will:

- Install all dependencies
- Generate Prisma client
- Run database migrations

## Running the Application

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Usage

1. Sign up or continue as anonymous user
2. Describe the React component you want to create in the chat
3. View generated components in real-time preview
4. Switch to Code view to see and edit the generated files
5. Continue iterating with the AI to refine your components

## Features

- AI-powered component generation using Claude
- Live preview with hot reload
- Virtual file system (no files written to disk)
- Syntax highlighting and code editor
- Component persistence for registered users
- Export generated code

## Tech Stack

- Next.js 15 with App Router
- React 19
- TypeScript
- Tailwind CSS v4
- Prisma with SQLite
- Anthropic Claude AI
- Vercel AI SDK
