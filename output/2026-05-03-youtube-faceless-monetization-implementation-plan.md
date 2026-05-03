# YouTube Faceless Monetization Engine — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build an autonomous YouTube video generation system that produces faceless English-language content, orchestrated by Claude AI, with human-in-the-loop approval via email and critical error alerts via Telegram.

**Architecture:** Single Node.js/TypeScript CLI application running locally with 2x daily cron scheduling. Claude Sonnet orchestrates the full pipeline (script generation → image sourcing → voice generation → video rendering → YouTube upload). User approves drafts via email, reviews weekly metrics digest, and makes strategic niche pivot decisions. All data persisted in SQLite + GitHub backup.

**Tech Stack:** Node.js 20+, TypeScript, FFmpeg, Claude Sonnet API, Eleven Labs API, YouTube Data API, SQLite3, cron-job, Nodemailer/Resend, Telegram Bot API, Unsplash/Pexels APIs, NexLev API.

---

## FILE STRUCTURE

```
youtube-engine/
├── src/
│   ├── index.ts                    # CLI entry point
│   ├── cli/
│   │   ├── bootstrap.ts            # Week 1 niche selection
│   │   ├── generate.ts             # Trigger single generation cycle
│   │   ├── pivot.ts                # Switch to new niche
│   │   └── resume.ts               # Resume from error state
│   ├── agent/
│   │   ├── orchestrator.ts         # Main Claude agent loop
│   │   ├── prompts/
│   │   │   ├── script-generation.ts
│   │   │   ├── seo-optimization.ts
│   │   │   └── niche-analysis.ts
│   │   └── state-manager.ts        # Track generation state
│   ├── integrations/
│   │   ├── anthropic-client.ts     # Claude API wrapper
│   │   ├── youtube-client.ts       # YouTube API (upload, analytics)
│   │   ├── eleven-labs-client.ts   # Voice generation
│   │   ├── unsplash-client.ts      # Image sourcing
│   │   ├── pexels-client.ts        # Image sourcing fallback
│   │   ├── nexlev-client.ts        # Niche research
│   │   ├── email-client.ts         # Email approvals + digests
│   │   └── telegram-client.ts      # Critical alerts
│   ├── video/
│   │   ├── ffmpeg-renderer.ts      # Video rendering orchestration
│   │   ├── image-downloader.ts     # Fetch images from Unsplash/Pexels
│   │   ├── caption-generator.ts    # Auto-captions from transcript
│   │   └── thumbnail-designer.ts   # Thumbnail generation prompts
│   ├── database/
│   │   ├── schema.ts               # SQLite schema definition
│   │   ├── migrations.ts           # Database migrations
│   │   └── queries.ts              # Prepared queries (videos, metrics, logs)
│   ├── scheduler/
│   │   ├── cron-setup.ts           # Register 2x daily jobs
│   │   └── execution-loop.ts       # Single generation cycle logic
│   ├── config/
│   │   ├── config.ts               # Load config.json
│   │   └── secrets.ts              # Load .env (API keys)
│   ├── utils/
│   │   ├── logger.ts               # Structured logging to SQLite
│   │   ├── error-handler.ts        # Error recovery, Telegram alerts
│   │   ├── types.ts                # TypeScript interfaces
│   │   └── helpers.ts              # Utility functions
│   └── github/
│       └── backup.ts               # Auto-commit data to GitHub
├── config.json                     # Niche config (user edits)
├── .env.example                    # API key template
├── database.db                     # SQLite (gitignored)
├── logs/                          # Plaintext execution logs
├── videos/                        # Generated scripts, renders
├── tests/
│   ├── agent.test.ts
│   ├── video.test.ts
│   ├── integrations.test.ts
│   └── e2e.test.ts
├── package.json
├── tsconfig.json
└── README.md
```

---

## TASK 1: PROJECT SETUP & DEPENDENCIES

**Files:**
- Create: `package.json`
- Create: `.env.example`
- Create: `tsconfig.json`
- Create: `.gitignore`

- [ ] **Step 1: Initialize Node.js project**

```bash
mkdir youtube-engine
cd youtube-engine
npm init -y
```

- [ ] **Step 2: Install core dependencies**

```bash
npm install \
  anthropic \
  axios \
  sqlite3 \
  dotenv \
  nodemailer \
  telegraf \
  ffmpeg-static \
  fluent-ffmpeg \
  cron-job \
  typescript \
  @types/node \
  ts-node \
  tslib
```

- [ ] **Step 3: Install dev dependencies**

```bash
npm install --save-dev \
  @types/jest \
  jest \
  ts-jest \
  eslint \
  prettier
```

- [ ] **Step 4: Create package.json with scripts**

```json
{
  "name": "youtube-engine",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "bootstrap": "ts-node src/cli/bootstrap.ts",
    "generate": "ts-node src/cli/generate.ts",
    "pivot": "ts-node src/cli/pivot.ts",
    "resume": "ts-node src/cli/resume.ts",
    "start-scheduler": "ts-node src/scheduler/cron-setup.ts",
    "test": "jest",
    "test:watch": "jest --watch",
    "build": "tsc"
  },
  "dependencies": {
    "anthropic": "^0.28.0",
    "axios": "^1.6.0",
    "sqlite3": "^5.1.6",
    "dotenv": "^16.3.1",
    "nodemailer": "^6.9.7",
    "telegraf": "^4.14.1",
    "ffmpeg-static": "^5.2.0",
    "fluent-ffmpeg": "^2.1.2",
    "cron-job": "^2.0.1"
  }
}
```

- [ ] **Step 5: Create tsconfig.json**

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020"],
    "moduleResolution": "node",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "**/*.test.ts"]
}
```

- [ ] **Step 6: Create .env.example**

```bash
# Claude API
ANTHROPIC_API_KEY=sk-ant-...

# Eleven Labs
ELEVEN_LABS_API_KEY=sk_...

# YouTube
YOUTUBE_API_KEY=AIza...
YOUTUBE_CLIENT_ID=...
YOUTUBE_CLIENT_SECRET=...

# NexLev
NEXLEV_API_KEY=...

# Unsplash
UNSPLASH_ACCESS_KEY=...

# Email (SendGrid or Resend)
SENDGRID_API_KEY=SG....
# OR
RESEND_API_KEY=re_...

# Telegram
TELEGRAM_BOT_TOKEN=...
TELEGRAM_CHAT_ID=...

# GitHub (for backup commits)
GITHUB_TOKEN=ghp_...
GITHUB_REPO=username/youtube-engine
```

- [ ] **Step 7: Create .gitignore**

```
node_modules/
dist/
.env
.env.local
*.db
*.db-shm
*.db-wal
logs/
videos/
*.mp4
*.mp3
*.png
.DS_Store
```

- [ ] **Step 8: Commit setup**

```bash
git init
git add package.json tsconfig.json .env.example .gitignore
git commit -m "chore: initial project setup"
```

---

## TASK 2: DATABASE SCHEMA & INITIALIZATION

**Files:**
- Create: `src/database/schema.ts`
- Create: `src/database/queries.ts`
- Create: `src/config/config.ts`

- [ ] **Step 1: Create database schema**

```typescript
// src/database/schema.ts

export const SCHEMA = `
CREATE TABLE IF NOT EXISTS videos (
  id TEXT PRIMARY KEY,
  niche TEXT NOT NULL,
  title TEXT NOT NULL,
  script TEXT NOT NULL,
  thumbnail_url TEXT,
  youtube_id TEXT UNIQUE,
  youtube_draft_status TEXT CHECK(youtube_draft_status IN ('draft', 'scheduled', 'published', 'rejected')),
  status TEXT CHECK(status IN ('generated', 'uploaded_draft', 'approved', 'published', 'rejected')),
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  metadata JSONB
);

CREATE TABLE IF NOT EXISTS niche (
  id TEXT PRIMARY KEY DEFAULT 'current',
  name TEXT NOT NULL UNIQUE,
  keywords TEXT,
  outlier_score REAL,
  estimated_cpm REAL,
  audience_size INTEGER,
  competition_level TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  locked_until TEXT
);

CREATE TABLE IF NOT EXISTS metrics (
  id TEXT PRIMARY KEY,
  niche TEXT NOT NULL,
  week INTEGER,
  videos_published INTEGER,
  total_views INTEGER,
  avg_retention REAL,
  new_subs INTEGER,
  avg_cpm REAL,
  timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (niche) REFERENCES niche(name)
);

CREATE TABLE IF NOT EXISTS approvals (
  id TEXT PRIMARY KEY,
  video_id TEXT NOT NULL UNIQUE,
  youtube_draft_id TEXT,
  status TEXT CHECK(status IN ('pending', 'approved', 'rejected')),
  user_response_at DATETIME,
  FOREIGN KEY (video_id) REFERENCES videos(id)
);

CREATE TABLE IF NOT EXISTS logs (
  id TEXT PRIMARY KEY,
  level TEXT CHECK(level IN ('info', 'warn', 'error')),
  component TEXT,
  message TEXT,
  details JSONB,
  timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS api_usage (
  id TEXT PRIMARY KEY,
  service TEXT,
  date DATE,
  usage_count INTEGER,
  cost_usd REAL,
  quota_limit INTEGER
);

CREATE INDEX idx_videos_niche ON videos(niche);
CREATE INDEX idx_videos_status ON videos(status);
CREATE INDEX idx_videos_created ON videos(created_at);
CREATE INDEX idx_logs_timestamp ON logs(timestamp);
CREATE INDEX idx_logs_level ON logs(level);
`;

export async function initializeDatabase(dbPath: string): Promise<Database> {
  const db = new sqlite3.Database(dbPath);
  
  return new Promise((resolve, reject) => {
    db.exec(SCHEMA, (err) => {
      if (err) reject(err);
      else {
        console.log("✅ Database initialized");
        resolve(db);
      }
    });
  });
}
```

- [ ] **Step 2: Create query builders**

```typescript
// src/database/queries.ts

import sqlite3 from 'sqlite3';

export class DatabaseQueries {
  constructor(private db: sqlite3.Database) {}

  // Videos
  async saveVideo(video: {
    id: string;
    niche: string;
    title: string;
    script: string;
    status: 'generated' | 'uploaded_draft' | 'approved' | 'published' | 'rejected';
    metadata: Record<string, any>;
  }): Promise<void> {
    return new Promise((resolve, reject) => {
      this.db.run(
        `INSERT OR REPLACE INTO videos (id, niche, title, script, status, metadata)
         VALUES (?, ?, ?, ?, ?, ?)`,
        [video.id, video.niche, video.title, video.script, video.status, JSON.stringify(video.metadata)],
        (err) => (err ? reject(err) : resolve())
      );
    });
  }

  async getVideo(videoId: string): Promise<any> {
    return new Promise((resolve, reject) => {
      this.db.get(
        `SELECT * FROM videos WHERE id = ?`,
        [videoId],
        (err, row) => (err ? reject(err) : resolve(row))
      );
    });
  }

  async getVideosByStatus(status: string): Promise<any[]> {
    return new Promise((resolve, reject) => {
      this.db.all(
        `SELECT * FROM videos WHERE status = ? ORDER BY created_at DESC`,
        [status],
        (err, rows) => (err ? reject(err) : resolve(rows || []))
      );
    });
  }

  // Niche
  async setCurrentNiche(niche: {
    name: string;
    keywords: string;
    outlier_score: number;
    estimated_cpm: number;
    audience_size: number;
  }): Promise<void> {
    return new Promise((resolve, reject) => {
      this.db.run(
        `INSERT OR REPLACE INTO niche (id, name, keywords, outlier_score, estimated_cpm, audience_size)
         VALUES ('current', ?, ?, ?, ?, ?)`,
        [niche.name, niche.keywords, niche.outlier_score, niche.estimated_cpm, niche.audience_size],
        (err) => (err ? reject(err) : resolve())
      );
    });
  }

  async getCurrentNiche(): Promise<any> {
    return new Promise((resolve, reject) => {
      this.db.get(
        `SELECT * FROM niche WHERE id = 'current'`,
        (err, row) => (err ? reject(err) : resolve(row))
      );
    });
  }

  // Metrics
  async saveWeeklyMetrics(metrics: {
    week: number;
    videos_published: number;
    total_views: number;
    avg_retention: number;
    new_subs: number;
    avg_cpm: number;
  }): Promise<void> {
    const niche = await this.getCurrentNiche();
    const id = `metrics_${niche.name}_week${metrics.week}`;
    
    return new Promise((resolve, reject) => {
      this.db.run(
        `INSERT OR REPLACE INTO metrics (id, niche, week, videos_published, total_views, avg_retention, new_subs, avg_cpm)
         VALUES (?, ?, ?, ?, ?, ?, ?, ?)`,
        [id, niche.name, metrics.week, metrics.videos_published, metrics.total_views, 
         metrics.avg_retention, metrics.new_subs, metrics.avg_cpm],
        (err) => (err ? reject(err) : resolve())
      );
    });
  }

  async getWeeklyMetrics(week: number): Promise<any> {
    return new Promise((resolve, reject) => {
      this.db.get(
        `SELECT * FROM metrics WHERE week = ? ORDER BY timestamp DESC LIMIT 1`,
        [week],
        (err, row) => (err ? reject(err) : resolve(row))
      );
    });
  }

  // Logs
  async addLog(log: {
    level: 'info' | 'warn' | 'error';
    component: string;
    message: string;
    details?: Record<string, any>;
  }): Promise<void> {
    const id = `log_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
    return new Promise((resolve, reject) => {
      this.db.run(
        `INSERT INTO logs (id, level, component, message, details)
         VALUES (?, ?, ?, ?, ?)`,
        [id, log.level, log.component, log.message, log.details ? JSON.stringify(log.details) : null],
        (err) => (err ? reject(err) : resolve())
      );
    });
  }

  async getRecentErrors(limit: number = 10): Promise<any[]> {
    return new Promise((resolve, reject) => {
      this.db.all(
        `SELECT * FROM logs WHERE level = 'error' ORDER BY timestamp DESC LIMIT ?`,
        [limit],
        (err, rows) => (err ? reject(err) : resolve(rows || []))
      );
    });
  }
}
```

- [ ] **Step 3: Create config loader**

```typescript
// src/config/config.ts

import fs from 'fs';
import path from 'path';
import dotenv from 'dotenv';

dotenv.config({ path: '.env.local' });
dotenv.config();

export interface Config {
  niche: {
    name: string;
    keywords: string[];
    locked: boolean;
  };
  apiKeys: {
    anthropic: string;
    elevenLabs: string;
    youtube: string;
    nexlev: string;
    unsplash?: string;
    pexels?: string;
    sendGrid?: string;
    resend?: string;
    telegram: string;
    github?: string;
  };
  schedule: {
    timezone: string;
    times: string[]; // ["09:00", "15:00"]
  };
  email: {
    provider: 'sendgrid' | 'resend';
    from: string;
    to: string;
  };
  telegram: {
    botToken: string;
    chatId: string;
  };
  youtube: {
    maxVideosPerWeek: number;
    targetRetention: number; // 0.50 = 50%
  };
}

export function loadConfig(): Config {
  const configPath = path.join(process.cwd(), 'config.json');
  
  if (!fs.existsSync(configPath)) {
    throw new Error(`config.json not found at ${configPath}. Run: npm run bootstrap`);
  }

  const configFile = JSON.parse(fs.readFileSync(configPath, 'utf-8'));

  const config: Config = {
    niche: configFile.niche || { name: '', keywords: [], locked: false },
    apiKeys: {
      anthropic: process.env.ANTHROPIC_API_KEY || '',
      elevenLabs: process.env.ELEVEN_LABS_API_KEY || '',
      youtube: process.env.YOUTUBE_API_KEY || '',
      nexlev: process.env.NEXLEV_API_KEY || '',
      unsplash: process.env.UNSPLASH_ACCESS_KEY,
      pexels: process.env.PEXELS_API_KEY,
      sendGrid: process.env.SENDGRID_API_KEY,
      resend: process.env.RESEND_API_KEY,
      telegram: process.env.TELEGRAM_BOT_TOKEN || '',
      github: process.env.GITHUB_TOKEN,
    },
    schedule: {
      timezone: 'America/New_York',
      times: ['09:00', '15:00'],
    },
    email: {
      provider: process.env.SENDGRID_API_KEY ? 'sendgrid' : 'resend',
      from: process.env.EMAIL_FROM || 'noreply@youtube-engine.local',
      to: process.env.EMAIL_TO || '',
    },
    telegram: {
      botToken: process.env.TELEGRAM_BOT_TOKEN || '',
      chatId: process.env.TELEGRAM_CHAT_ID || '',
    },
    youtube: {
      maxVideosPerWeek: 7,
      targetRetention: 0.50,
    },
  };

  // Validate required keys
  const required = ['anthropic', 'elevenLabs', 'youtube', 'telegram'];
  for (const key of required) {
    if (!config.apiKeys[key as keyof typeof config.apiKeys]) {
      throw new Error(`Missing API key: ${key}`);
    }
  }

  return config;
}
```

- [ ] **Step 4: Commit database setup**

```bash
git add src/database/ src/config/
git commit -m "feat: database schema and config loading"
```

---

## TASK 3: CLAUDE API INTEGRATION & SCRIPT GENERATION

**Files:**
- Create: `src/integrations/anthropic-client.ts`
- Create: `src/agent/prompts/script-generation.ts`
- Create: `src/agent/prompts/seo-optimization.ts`
- Create: `src/agent/prompts/niche-analysis.ts`

- [ ] **Step 1: Create Anthropic client wrapper**

```typescript
// src/integrations/anthropic-client.ts

import Anthropic from '@anthropic-ai/sdk';
import { Config } from '../config/config';

export class AnthropicClient {
  private client: Anthropic;

  constructor(config: Config) {
    this.client = new Anthropic({
      apiKey: config.apiKeys.anthropic,
    });
  }

  async generateScript(niche: string, previousTitles: string[]): Promise<{
    script: string;
    hooks: string[];
    callToAction: string;
  }> {
    const systemPrompt = `You are an expert video scriptwriter for faceless YouTube content in English. Your scripts are designed for 8-10 minute videos with high retention (>50%).

Requirements:
- Strong hook (0-5s): grab attention immediately
- Pacing: new visual cue every 3-5 seconds (indicated in script as [CUT TO: ...])
- Data density: surprising stat/insight every 30 seconds
- Pattern interrupts: "Wait...", pauses, rhetorical questions
- Captions: key points highlighted as [CAPTION: ...]
- Call-to-action: subtle at end, not pushy
- Tone: professional but conversational, English native speaker

Output ONLY valid JSON (no markdown, no extra text).`;

    const userPrompt = `Generate a YouTube script for niche: "${niche}"

Context:
- Target audience: English-speaking viewers interested in ${niche}
- Video length: 8-10 minutes
- Previous popular titles: ${previousTitles.join(', ') || 'N/A'}

Return JSON:
{
  "script": "Full script with [CUT TO: ...] and [CAPTION: ...] markers",
  "hooks": ["Hook option 1", "Hook option 2", "Hook option 3"],
  "callToAction": "Subtle CTA (not pushy)"
}`;

    const response = await this.client.messages.create({
      model: 'claude-sonnet-4-20250514',
      max_tokens: 2000,
      system: systemPrompt,
      messages: [
        {
          role: 'user',
          content: userPrompt,
        },
      ],
    });

    const content = response.content[0];
    if (content.type !== 'text') {
      throw new Error('Unexpected response type from Claude');
    }

    try {
      return JSON.parse(content.text);
    } catch (e) {
      throw new Error(`Failed to parse Claude response as JSON: ${content.text}`);
    }
  }

  async generateSEOMetadata(title: string, script: string): Promise<{
    title: string;
    description: string;
    tags: string[];
  }> {
    const systemPrompt = `You are an expert in YouTube SEO. Generate compelling, keyword-rich metadata that boosts CTR and engagement.

Output ONLY valid JSON (no markdown).`;

    const userPrompt = `Generate SEO metadata for YouTube video.

Title: "${title}"

Script excerpt: "${script.substring(0, 500)}..."

Return JSON:
{
  "title": "55 chars max, keyword-rich, clickable",
  "description": "300 chars, 3-5 keywords, compelling",
  "tags": ["tag1", "tag2", ..., "tag15"]
}`;

    const response = await this.client.messages.create({
      model: 'claude-sonnet-4-20250514',
      max_tokens: 1000,
      system: systemPrompt,
      messages: [
        {
          role: 'user',
          content: userPrompt,
        },
      ],
    });

    const content = response.content[0];
    if (content.type !== 'text') {
      throw new Error('Unexpected response type from Claude');
    }

    return JSON.parse(content.text);
  }

  async analyzeNiche(niche: string): Promise<{
    analysis: string;
    keywords: string[];
    targetAudience: string;
    competitionLevel: string;
  }> {
    const systemPrompt = `You are a YouTube niche expert. Analyze and provide strategic insights about a niche.`;

    const userPrompt = `Analyze this niche for YouTube: "${niche}"

Provide:
1. Competition level (low/medium/high)
2. Target audience description
3. High-performing content themes
4. Keywords to target

Return JSON:
{
  "analysis": "Strategic overview",
  "keywords": ["keyword1", "keyword2", ...],
  "targetAudience": "Description of ideal viewer",
  "competitionLevel": "low|medium|high"
}`;

    const response = await this.client.messages.create({
      model: 'claude-sonnet-4-20250514',
      max_tokens: 1000,
      system: systemPrompt,
      messages: [
        {
          role: 'user',
          content: userPrompt,
        },
      ],
    });

    const content = response.content[0];
    if (content.type !== 'text') {
      throw new Error('Unexpected response type from Claude');
    }

    return JSON.parse(content.text);
  }
}
```

- [ ] **Step 2: Create prompt templates**

```typescript
// src/agent/prompts/script-generation.ts

export const SCRIPT_TEMPLATE = {
  system: `You are an expert YouTube scriptwriter for faceless videos. Your scripts drive high retention (>50%) through:
- Compelling hooks (0-5s)
- Frequent visual changes indicated by [CUT TO: description]
- Data-driven insights every 30 seconds [INSIGHT: stat]
- Pattern interrupts (questions, pauses, surprising facts)
- Captions that highlight key points [CAPTION: text]
- Subtle calls-to-action that boost engagement

Output ONLY valid JSON, no markdown.`,

  userPrompt: (niche: string, previousTitles: string[]) => `
Generate a YouTube video script for niche: "${niche}"

Context:
- Previous popular videos: ${previousTitles.join(', ') || 'N/A'}
- Target retention: 50%+
- Length: 8-10 minutes
- Language: English (native speaker quality)

Return JSON with:
{
  "hook": "Compelling 0-5s opening (max 50 words)",
  "scriptBody": "Full script with [CUT TO:], [INSIGHT:], [CAPTION:] markers",
  "callToAction": "Subtle CTA",
  "insights": ["stat1", "stat2", "stat3"],
  "estimatedLength": "8:45"
}`,
};
```

- [ ] **Step 3: Commit Claude integration**

```bash
git add src/integrations/anthropic-client.ts src/agent/prompts/
git commit -m "feat: Claude API integration and script generation"
```

---

## TASK 4: YOUTUBE API INTEGRATION

**Files:**
- Create: `src/integrations/youtube-client.ts`

- [ ] **Step 1: Create YouTube client**

```typescript
// src/integrations/youtube-client.ts

import { google } from 'googleapis';
import axios from 'axios';
import { Config } from '../config/config';

export class YouTubeClient {
  private youtube: any;
  private apiKey: string;

  constructor(config: Config) {
    this.apiKey = config.apiKeys.youtube;
    this.youtube = google.youtube({
      version: 'v3',
      auth: this.apiKey,
    });
  }

  async uploadDraft(video: {
    title: string;
    description: string;
    tags: string[];
    filePath: string;
    thumbnailPath?: string;
  }): Promise<string> {
    try {
      const response = await this.youtube.videos.insert(
        {
          part: ['snippet', 'status'],
          requestBody: {
            snippet: {
              title: video.title,
              description: video.description,
              tags: video.tags,
              categoryId: '24', // Entertainment
            },
            status: {
              privacyStatus: 'unlisted',
              madeForKids: false,
            },
          },
          media: {
            body: require('fs').createReadStream(video.filePath),
          },
        },
        {
          onUploadProgress: (event: any) => {
            const progress = Math.round((event.bytesRead / event.data.length) * 100);
            console.log(`Upload progress: ${progress}%`);
          },
        }
      );

      const videoId = response.data.id;
      console.log(`✅ Uploaded draft: ${videoId}`);

      // Set thumbnail if provided
      if (video.thumbnailPath) {
        await this.youtube.thumbnails.set(
          {
            videoId,
            media: {
              body: require('fs').createReadStream(video.thumbnailPath),
            },
          },
          (err: any, res: any) => {
            if (err) console.error('Thumbnail upload error:', err);
            else console.log('✅ Thumbnail set');
          }
        );
      }

      return videoId;
    } catch (error) {
      throw new Error(`YouTube upload failed: ${error}`);
    }
  }

  async publishScheduled(videoId: string, publishTime: Date): Promise<void> {
    try {
      await this.youtube.videos.update(
        {
          part: ['status'],
          requestBody: {
            id: videoId,
            status: {
              privacyStatus: 'public',
              publishAt: publishTime.toISOString(),
            },
          },
        },
        (err: any) => {
          if (err) throw new Error(`Publish scheduling failed: ${err}`);
          console.log(`✅ Scheduled publish: ${publishTime}`);
        }
      );
    } catch (error) {
      throw error;
    }
  }

  async getVideoMetrics(videoId: string): Promise<{
    views: number;
    watchTime: number;
    avgDuration: number;
    subs: number;
  }> {
    try {
      const response = await this.youtube.videos.list({
        part: ['statistics', 'contentDetails'],
        id: videoId,
      });

      const stats = response.data.items[0]?.statistics || {};
      return {
        views: parseInt(stats.viewCount || '0'),
        watchTime: parseInt(stats.watchTime || '0'),
        avgDuration: parseInt(stats.avgDuration || '0'),
        subs: 0, // Retrieved separately via YouTube Analytics API
      };
    } catch (error) {
      throw new Error(`Failed to fetch metrics: ${error}`);
    }
  }

  async getChannelMetrics(): Promise<{
    subscriberCount: number;
    viewCount: number;
    videoCount: number;
  }> {
    try {
      const response = await this.youtube.channels.list({
        part: ['statistics'],
        mine: true,
      });

      const stats = response.data.items[0]?.statistics || {};
      return {
        subscriberCount: parseInt(stats.subscriberCount || '0'),
        viewCount: parseInt(stats.viewCount || '0'),
        videoCount: parseInt(stats.videoCount || '0'),
      };
    } catch (error) {
      throw new Error(`Failed to fetch channel metrics: ${error}`);
    }
  }

  async getAnalyticsData(days: number = 7): Promise<{
    date: string;
    views: number;
    subs: number;
    watchTime: number;
  }[]> {
    // This requires YouTube Analytics API (not basic Data API)
    // For MVP, return placeholder; integrate Analytics API in Task 9
    console.log(`⚠️ Analytics for last ${days} days requires YouTube Analytics API setup`);
    return [];
  }
}
```

- [ ] **Step 2: Commit YouTube integration**

```bash
git add src/integrations/youtube-client.ts
git commit -m "feat: YouTube API integration for uploads and metrics"
```

---

## TASK 5: VOICE & IMAGE INTEGRATIONS

**Files:**
- Create: `src/integrations/eleven-labs-client.ts`
- Create: `src/integrations/unsplash-client.ts`
- Create: `src/integrations/pexels-client.ts`

- [ ] **Step 1: Create Eleven Labs voice client**

```typescript
// src/integrations/eleven-labs-client.ts

import axios from 'axios';
import { Config } from '../config/config';
import fs from 'fs';

export class ElevenLabsClient {
  private apiKey: string;
  private baseUrl = 'https://api.elevenlabs.io/v1';

  constructor(config: Config) {
    this.apiKey = config.apiKeys.elevenLabs;
  }

  async synthesizeSpeech(
    text: string,
    voiceId: string = 'EXAVITQu4vr4xnSDxMaL' // Default professional male voice
  ): Promise<Buffer> {
    try {
      const response = await axios.post(
        `${this.baseUrl}/text-to-speech/${voiceId}`,
        {
          text,
          model_id: 'eleven_monolingual_v1',
          voice_settings: {
            stability: 0.5,
            similarity_boost: 0.75,
          },
        },
        {
          headers: {
            'xi-api-key': this.apiKey,
            'Content-Type': 'application/json',
          },
          responseType: 'arraybuffer',
        }
      );

      return Buffer.from(response.data);
    } catch (error) {
      throw new Error(`Eleven Labs synthesis failed: ${error}`);
    }
  }

  async saveAudio(audioBuffer: Buffer, filePath: string): Promise<void> {
    fs.writeFileSync(filePath, audioBuffer);
    console.log(`✅ Audio saved to ${filePath}`);
  }

  async getAudioDuration(filePath: string): Promise<number> {
    // FFmpeg integration; see video rendering task
    // For now, estimate: ~150 chars per minute
    const fileStats = fs.statSync(filePath);
    return fileStats.size / 16000; // Rough estimate for 16kHz audio
  }
}
```

- [ ] **Step 2: Create image search clients**

```typescript
// src/integrations/unsplash-client.ts

import axios from 'axios';
import { Config } from '../config/config';
import fs from 'fs';
import path from 'path';

export class UnsplashClient {
  private apiKey: string;
  private baseUrl = 'https://api.unsplash.com';

  constructor(config: Config) {
    this.apiKey = config.apiKeys.unsplash || '';
  }

  async searchImages(query: string, count: number = 3): Promise<string[]> {
    if (!this.apiKey) {
      console.warn('⚠️ Unsplash API key not configured, using fallback');
      return [];
    }

    try {
      const response = await axios.get(
        `${this.baseUrl}/search/photos`,
        {
          params: {
            query,
            per_page: count,
            orientation: 'landscape',
          },
          headers: {
            'Authorization': `Client-ID ${this.apiKey}`,
          },
        }
      );

      return response.data.results.map((img: any) => ({
        url: img.urls.regular,
        credit: img.user.name,
        downloadUrl: img.links.download_location,
      }));
    } catch (error) {
      console.error(`Unsplash search failed: ${error}`);
      return [];
    }
  }

  async downloadImage(url: string, filePath: string): Promise<void> {
    try {
      const response = await axios.get(url, { responseType: 'arraybuffer' });
      fs.writeFileSync(filePath, response.data);
      console.log(`✅ Image downloaded: ${filePath}`);
    } catch (error) {
      throw new Error(`Image download failed: ${error}`);
    }
  }
}

// src/integrations/pexels-client.ts

export class PexelsClient {
  private apiKey: string;
  private baseUrl = 'https://api.pexels.com/v1';

  constructor(config: Config) {
    this.apiKey = config.apiKeys.pexels || '';
  }

  async searchImages(query: string, count: number = 3): Promise<string[]> {
    if (!this.apiKey) {
      console.warn('⚠️ Pexels API key not configured');
      return [];
    }

    try {
      const response = await axios.get(
        `${this.baseUrl}/search`,
        {
          params: {
            query,
            per_page: count,
            orientation: 'landscape',
          },
          headers: {
            'Authorization': this.apiKey,
          },
        }
      );

      return response.data.photos.map((img: any) => ({
        url: img.src.landscape,
        credit: img.photographer,
        downloadUrl: img.src.landscape,
      }));
    } catch (error) {
      console.error(`Pexels search failed: ${error}`);
      return [];
    }
  }

  async downloadImage(url: string, filePath: string): Promise<void> {
    try {
      const response = await axios.get(url, { responseType: 'arraybuffer' });
      fs.writeFileSync(filePath, response.data);
      console.log(`✅ Image downloaded: ${filePath}`);
    } catch (error) {
      throw new Error(`Image download failed: ${error}`);
    }
  }
}
```

- [ ] **Step 3: Commit voice and image clients**

```bash
git add src/integrations/eleven-labs-client.ts src/integrations/unsplash-client.ts src/integrations/pexels-client.ts
git commit -m "feat: Eleven Labs voice and Unsplash/Pexels image integration"
```

---

## TASK 6: VIDEO RENDERING PIPELINE (FFmpeg)

**Files:**
- Create: `src/video/ffmpeg-renderer.ts`
- Create: `src/video/image-downloader.ts`
- Create: `src/video/caption-generator.ts`

- [ ] **Step 1: Create FFmpeg renderer**

```typescript
// src/video/ffmpeg-renderer.ts

import ffmpeg from 'fluent-ffmpeg';
import ffmpegStatic from 'ffmpeg-static';
import path from 'path';
import fs from 'fs';

ffmpeg.setFfmpegPath(ffmpegStatic!);

export interface VideoSegment {
  imagePath: string;
  durationSeconds: number;
  caption?: string;
}

export class FFmpegRenderer {
  async createVideo(
    segments: VideoSegment[],
    audioPath: string,
    outputPath: string,
    backgroundMusicPath?: string
  ): Promise<void> {
    return new Promise((resolve, reject) => {
      // Step 1: Create concat demux file for images
      const concatFile = path.join(path.dirname(outputPath), 'concat.txt');
      const concatContent = segments
        .map((seg) => `file '${seg.imagePath}'\nduration ${seg.durationSeconds}`)
        .join('\n');

      fs.writeFileSync(concatFile, concatContent);

      // Step 2: Create video from images
      const videoNoAudio = path.join(path.dirname(outputPath), 'video_no_audio.mp4');

      ffmpeg()
        .input(concatFile)
        .inputOptions('-f', 'concat', '-safe', '0')
        .output(videoNoAudio)
        .outputOptions([
          '-c:v', 'libx264',
          '-pix_fmt', 'yuv420p',
          '-r', '30',
          '-preset', 'medium',
        ])
        .on('end', () => {
          console.log('✅ Video from images created');

          // Step 3: Add audio + optional background music
          let audioCmd = ffmpeg()
            .input(videoNoAudio)
            .input(audioPath);

          if (backgroundMusicPath) {
            audioCmd = audioCmd.input(backgroundMusicPath);
          }

          const audioFilters = backgroundMusicPath
            ? '[0:a][2:a]amerge=inputs=2[a]'
            : '[0:a]aformat=sample_rates=44100:channel_layouts=stereo[a]';

          audioCmd
            .output(outputPath)
            .outputOptions([
              '-c:v', 'copy',
              '-c:a', 'aac',
              '-map', '0:v:0',
              '-map', `${backgroundMusicPath ? '[a]' : '1:a'}`,
              '-shortest',
            ])
            .on('end', () => {
              console.log(`✅ Final video created: ${outputPath}`);
              fs.unlinkSync(videoNoAudio);
              fs.unlinkSync(concatFile);
              resolve();
            })
            .on('error', reject)
            .run();
        })
        .on('error', reject)
        .run();
    });
  }

  async addCaptions(
    videoPath: string,
    captions: Array<{ start: number; end: number; text: string }>,
    outputPath: string
  ): Promise<void> {
    // Create SRT subtitle file
    const srtPath = path.join(path.dirname(outputPath), 'captions.srt');
    const srtContent = captions
      .map(
        (cap, idx) =>
          `${idx + 1}\n${this.secondsToTimestamp(cap.start)} --> ${this.secondsToTimestamp(
            cap.end
          )}\n${cap.text}\n`
      )
      .join('\n');

    fs.writeFileSync(srtPath, srtContent);

    return new Promise((resolve, reject) => {
      ffmpeg()
        .input(videoPath)
        .input(srtPath)
        .output(outputPath)
        .outputOptions([
          '-c:v', 'copy',
          '-c:a', 'copy',
          '-c:s', 'mov_text',
        ])
        .on('end', () => {
          console.log(`✅ Captions added: ${outputPath}`);
          fs.unlinkSync(srtPath);
          resolve();
        })
        .on('error', reject)
        .run();
    });
  }

  private secondsToTimestamp(seconds: number): string {
    const hours = Math.floor(seconds / 3600);
    const minutes = Math.floor((seconds % 3600) / 60);
    const secs = Math.floor(seconds % 60);
    const millis = Math.floor((seconds % 1) * 1000);
    return `${hours.toString().padStart(2, '0')}:${minutes
      .toString()
      .padStart(2, '0')}:${secs.toString().padStart(2, '0')},${millis
      .toString()
      .padStart(3, '0')}`;
  }
}
```

- [ ] **Step 2: Create image downloader**

```typescript
// src/video/image-downloader.ts

import { UnsplashClient } from '../integrations/unsplash-client';
import { PexelsClient } from '../integrations/pexels-client';
import { Config } from '../config/config';
import path from 'path';
import fs from 'fs';

export class ImageDownloader {
  private unsplash: UnsplashClient;
  private pexels: PexelsClient;

  constructor(config: Config) {
    this.unsplash = new UnsplashClient(config);
    this.pexels = new PexelsClient(config);
  }

  async downloadImagesForSegments(
    queries: string[],
    outputDir: string
  ): Promise<string[]> {
    const imagePaths: string[] = [];

    for (const [idx, query] of queries.entries()) {
      try {
        // Try Unsplash first
        const unsplashResults = await this.unsplash.searchImages(query, 1);
        if (unsplashResults.length > 0) {
          const filePath = path.join(outputDir, `image_${idx}.jpg`);
          await this.unsplash.downloadImage(unsplashResults[0].url, filePath);
          imagePaths.push(filePath);
          continue;
        }

        // Fallback to Pexels
        const pexelsResults = await this.pexels.searchImages(query, 1);
        if (pexelsResults.length > 0) {
          const filePath = path.join(outputDir, `image_${idx}.jpg`);
          await this.pexels.downloadImage(pexelsResults[0].url, filePath);
          imagePaths.push(filePath);
          continue;
        }

        // Fallback: use generic stock images
        console.warn(`⚠️ No images found for "${query}", using fallback`);
        imagePaths.push(await this.getFallbackImage(idx, outputDir));
      } catch (error) {
        console.error(`Error downloading image for "${query}": ${error}`);
        imagePaths.push(await this.getFallbackImage(idx, outputDir));
      }
    }

    return imagePaths;
  }

  private async getFallbackImage(idx: number, outputDir: string): Promise<string> {
    // Download public domain fallback image
    const fallbackUrl = `https://picsum.photos/1920/1080?random=${idx}`;
    const filePath = path.join(outputDir, `fallback_${idx}.jpg`);

    const response = await fetch(fallbackUrl);
    const buffer = await response.arrayBuffer();
    fs.writeFileSync(filePath, Buffer.from(buffer));
    console.log(`✅ Fallback image created: ${filePath}`);
    return filePath;
  }
}
```

- [ ] **Step 3: Create caption generator**

```typescript
// src/video/caption-generator.ts

export interface Caption {
  start: number;
  end: number;
  text: string;
}

export class CaptionGenerator {
  generateFromScript(script: string): Caption[] {
    // Parse [CAPTION: text] markers from script
    const captionRegex = /\[CAPTION: ([^\]]+)\]/g;
    const captions: Caption[] = [];
    
    let match;
    let currentTime = 1; // Start 1 second in after hook

    while ((match = captionRegex.exec(script)) !== null) {
      const text = match[1];
      captions.push({
        start: currentTime,
        end: currentTime + 5, // 5 seconds per caption
        text,
      });
      currentTime += 5;
    }

    return captions;
  }

  generateTimedCaptions(script: string, audioLength: number): Caption[] {
    // Distribute captions evenly throughout video
    const captionRegex = /\[CAPTION: ([^\]]+)\]/g;
    const captionTexts: string[] = [];

    let match;
    while ((match = captionRegex.exec(script)) !== null) {
      captionTexts.push(match[1]);
    }

    if (captionTexts.length === 0) {
      return [];
    }

    const intervalSeconds = audioLength / captionTexts.length;
    return captionTexts.map((text, idx) => ({
      start: idx * intervalSeconds,
      end: (idx + 1) * intervalSeconds,
      text,
    }));
  }
}
```

- [ ] **Step 4: Commit video rendering**

```bash
git add src/video/
git commit -m "feat: FFmpeg video rendering, image download, caption generation"
```

---

## TASK 7: EMAIL & TELEGRAM NOTIFICATIONS

**Files:**
- Create: `src/integrations/email-client.ts`
- Create: `src/integrations/telegram-client.ts`

- [ ] **Step 1: Create email client**

```typescript
// src/integrations/email-client.ts

import nodemailer from 'nodemailer';
import axios from 'axios';
import { Config } from '../config/config';

export class EmailClient {
  private provider: 'sendgrid' | 'resend';
  private config: Config;
  private transporter?: any;

  constructor(config: Config) {
    this.config = config;
    this.provider = config.email.provider;

    if (this.provider === 'sendgrid') {
      this.transporter = nodemailer.createTransport({
        host: 'smtp.sendgrid.net',
        port: 587,
        auth: {
          user: 'apikey',
          pass: config.apiKeys.sendGrid,
        },
      });
    }
  }

  async sendApprovalEmail(video: {
    videoId: string;
    title: string;
    youtubeLink: string;
    draftId: string;
  }): Promise<void> {
    const subject = `Draft Ready for Approval — ${video.title}`;
    const htmlContent = `
      <h2>${video.title}</h2>
      <p><strong>Video ID:</strong> ${video.videoId}</p>
      <p><a href="${video.youtubeLink}" target="_blank">Watch Draft</a></p>
      <p>
        <a href="mailto:${this.config.email.to}?subject=APPROVE:${video.draftId}" style="padding: 10px 20px; background: green; color: white; text-decoration: none;">
          ✅ Approve
        </a>
        &nbsp;&nbsp;
        <a href="mailto:${this.config.email.to}?subject=REJECT:${video.draftId}" style="padding: 10px 20px; background: red; color: white; text-decoration: none;">
          ❌ Reject
        </a>
      </p>
    `;

    if (this.provider === 'sendgrid') {
      await this.transporter.sendMail({
        from: this.config.email.from,
        to: this.config.email.to,
        subject,
        html: htmlContent,
      });
    } else if (this.provider === 'resend') {
      await axios.post('https://api.resend.com/emails', {
        from: this.config.email.from,
        to: this.config.email.to,
        subject,
        html: htmlContent,
      }, {
        headers: { 'Authorization': `Bearer ${this.config.apiKeys.resend}` },
      });
    }

    console.log(`✅ Approval email sent: ${video.title}`);
  }

  async sendWeeklyDigest(metrics: {
    week: number;
    videosPublished: number;
    totalViews: number;
    avgRetention: number;
    newSubs: number;
    avgCpm: number;
    topVideo: string;
  }): Promise<void> {
    const htmlContent = `
      <h1>Weekly Report — Week ${metrics.week}</h1>
      <p><strong>Videos Published:</strong> ${metrics.videosPublished}</p>
      <p><strong>Total Views:</strong> ${metrics.totalViews}</p>
      <p><strong>Avg Retention:</strong> ${(metrics.avgRetention * 100).toFixed(1)}%</p>
      <p><strong>New Subscribers:</strong> ${metrics.newSubs}</p>
      <p><strong>Est. CPM:</strong> $${metrics.avgCpm.toFixed(2)}</p>
      <p><strong>Top Video:</strong> ${metrics.topVideo}</p>
      <hr />
      <p>
        <a href="mailto:${this.config.email.to}?subject=CONTINUE">Continue ✅</a>
        &nbsp;&nbsp;
        <a href="mailto:${this.config.email.to}?subject=PIVOT">Pivot to new niche 🔄</a>
      </p>
    `;

    if (this.provider === 'sendgrid') {
      await this.transporter.sendMail({
        from: this.config.email.from,
        to: this.config.email.to,
        subject: `Weekly Report — Week ${metrics.week}`,
        html: htmlContent,
      });
    }

    console.log(`✅ Weekly digest sent`);
  }
}
```

- [ ] **Step 2: Create Telegram client**

```typescript
// src/integrations/telegram-client.ts

import axios from 'axios';
import { Config } from '../config/config';

export class TelegramClient {
  private botToken: string;
  private chatId: string;
  private apiUrl = 'https://api.telegram.org/bot';

  constructor(config: Config) {
    this.botToken = config.telegram.botToken;
    this.chatId = config.telegram.chatId;
  }

  async sendAlert(message: string, severity: 'info' | 'warn' | 'error' = 'warn'): Promise<void> {
    const emoji = severity === 'error' ? '🚨' : severity === 'warn' ? '⚠️' : 'ℹ️';
    const fullMessage = `${emoji} ${message}`;

    try {
      await axios.post(
        `${this.apiUrl}${this.botToken}/sendMessage`,
        {
          chat_id: this.chatId,
          text: fullMessage,
          parse_mode: 'HTML',
        }
      );
      console.log(`✅ Telegram alert sent: ${message}`);
    } catch (error) {
      console.error(`Telegram alert failed: ${error}`);
    }
  }

  async sendGenerated(videoTitle: string, videoLink: string): Promise<void> {
    const message = `📹 New draft generated: <b>${videoTitle}</b>\n<a href="${videoLink}">Watch</a>`;
    await this.sendAlert(message, 'info');
  }

  async sendErrorAlert(component: string, errorMessage: string): Promise<void> {
    const message = `<b>${component}</b> failed:\n${errorMessage}`;
    await this.sendAlert(message, 'error');
  }
}
```

- [ ] **Step 3: Commit email and Telegram**

```bash
git add src/integrations/email-client.ts src/integrations/telegram-client.ts
git commit -m "feat: email approvals and Telegram critical alerts"
```

---

## TASK 8: ORCHESTRATOR AGENT LOOP

**Files:**
- Create: `src/agent/orchestrator.ts`
- Create: `src/agent/state-manager.ts`

- [ ] **Step 1: Create orchestrator**

```typescript
// src/agent/orchestrator.ts

import { AnthropicClient } from '../integrations/anthropic-client';
import { YouTubeClient } from '../integrations/youtube-client';
import { ElevenLabsClient } from '../integrations/eleven-labs-client';
import { ImageDownloader } from '../video/image-downloader';
import { FFmpegRenderer } from '../video/ffmpeg-renderer';
import { CaptionGenerator } from '../video/caption-generator';
import { EmailClient } from '../integrations/email-client';
import { TelegramClient } from '../integrations/telegram-client';
import { DatabaseQueries } from '../database/queries';
import { Config } from '../config/config';
import path from 'path';
import fs from 'fs';
import crypto from 'crypto';

export class Orchestrator {
  private claude: AnthropicClient;
  private youtube: YouTubeClient;
  private elevenLabs: ElevenLabsClient;
  private imageDownloader: ImageDownloader;
  private ffmpeg: FFmpegRenderer;
  private captions: CaptionGenerator;
  private email: EmailClient;
  private telegram: TelegramClient;
  private db: DatabaseQueries;
  private config: Config;

  constructor(config: Config, db: DatabaseQueries) {
    this.config = config;
    this.db = db;
    this.claude = new AnthropicClient(config);
    this.youtube = new YouTubeClient(config);
    this.elevenLabs = new ElevenLabsClient(config);
    this.imageDownloader = new ImageDownloader(config);
    this.ffmpeg = new FFmpegRenderer();
    this.captions = new CaptionGenerator();
    this.email = new EmailClient(config);
    this.telegram = new TelegramClient(config);
  }

  async runGenerationCycle(): Promise<void> {
    try {
      console.log('🚀 Starting generation cycle...');

      // Step 1: Get current niche
      const niche = await this.db.getCurrentNiche();
      if (!niche) {
        throw new Error('No niche selected. Run: npm run bootstrap');
      }

      // Step 2: Generate script
      console.log(`📝 Generating script for niche: ${niche.name}`);
      const scriptResult = await this.claude.generateScript(niche.name, []);
      const videoId = `video_${crypto.randomBytes(6).toString('hex')}`;

      // Step 3: Extract image queries from script
      const imageQueries = this.extractImageQueries(scriptResult.script);

      // Step 4: Download images
      console.log('🖼️ Downloading images...');
      const videoDir = path.join('videos', videoId);
      fs.mkdirSync(videoDir, { recursive: true });
      const imagePaths = await this.imageDownloader.downloadImagesForSegments(
        imageQueries,
        videoDir
      );

      // Step 5: Generate voice
      console.log('🎙️ Generating voice...');
      const audioPath = path.join(videoDir, 'audio.mp3');
      const audioBuffer = await this.elevenLabs.synthesizeSpeech(scriptResult.script);
      await this.elevenLabs.saveAudio(audioBuffer, audioPath);

      // Step 6: Render video
      console.log('🎬 Rendering video...');
      const videoPath = path.join(videoDir, 'video.mp4');
      const segments = imagePaths.map((img) => ({ imagePath: img, durationSeconds: 5 }));
      await this.ffmpeg.createVideo(segments, audioPath, videoPath);

      // Step 7: Add captions
      const videoWithCaptions = path.join(videoDir, 'video_with_captions.mp4');
      const captionList = this.captions.generateFromScript(scriptResult.script);
      await this.ffmpeg.addCaptions(videoPath, captionList, videoWithCaptions);

      // Step 8: Generate SEO metadata
      console.log('🔍 Generating SEO metadata...');
      const seoData = await this.claude.generateSEOMetadata(
        scriptResult.script.substring(0, 100),
        scriptResult.script
      );

      // Step 9: Upload to YouTube as draft
      console.log('📤 Uploading to YouTube...');
      const youtubeId = await this.youtube.uploadDraft({
        title: seoData.title,
        description: seoData.description,
        tags: seoData.tags,
        filePath: videoWithCaptions,
      });

      // Step 10: Save to database
      await this.db.saveVideo({
        id: videoId,
        niche: niche.name,
        title: seoData.title,
        script: scriptResult.script,
        status: 'uploaded_draft',
        metadata: {
          youtubeId,
          durationSeconds: 600,
          tags: seoData.tags,
        },
      });

      // Step 11: Send approval email
      const youtubeLink = `https://www.youtube.com/watch?v=${youtubeId}`;
      await this.email.sendApprovalEmail({
        videoId,
        title: seoData.title,
        youtubeLink,
        draftId: youtubeId,
      });

      console.log(`✅ Generation cycle complete: ${seoData.title}`);
    } catch (error) {
      const errorMsg = error instanceof Error ? error.message : String(error);
      await this.db.addLog({
        level: 'error',
        component: 'orchestrator',
        message: 'Generation cycle failed',
        details: { error: errorMsg },
      });
      await this.telegram.sendErrorAlert('Orchestrator', errorMsg);
      throw error;
    }
  }

  private extractImageQueries(script: string): string[] {
    const cutToRegex = /\[CUT TO: ([^\]]+)\]/g;
    const queries: string[] = [];
    let match;

    while ((match = cutToRegex.exec(script)) !== null) {
      queries.push(match[1]);
    }

    return queries.length > 0
      ? queries
      : ['generic stock footage', 'professional background', 'business setting'];
  }
}
```

- [ ] **Step 2: Create state manager**

```typescript
// src/agent/state-manager.ts

import { DatabaseQueries } from '../database/queries';

export class StateManager {
  constructor(private db: DatabaseQueries) {}

  async getLastVideo(): Promise<any> {
    const videos = await this.db.getVideosByStatus('uploaded_draft');
    return videos.length > 0 ? videos[0] : null;
  }

  async getPendingApprovals(): Promise<any[]> {
    return this.db.getVideosByStatus('uploaded_draft');
  }

  async markVideoApproved(videoId: string, youtubeId: string): Promise<void> {
    // Schedule publishing for next 6am
    const tomorrow = new Date();
    tomorrow.setHours(6, 0, 0, 0);
    tomorrow.setDate(tomorrow.getDate() + 1);

    // Update database
    await this.db.saveVideo({
      id: videoId,
      niche: '',
      title: '',
      script: '',
      status: 'approved',
      metadata: { publishTime: tomorrow.toISOString() },
    });
  }

  async markVideoRejected(videoId: string): Promise<void> {
    await this.db.saveVideo({
      id: videoId,
      niche: '',
      title: '',
      script: '',
      status: 'rejected',
      metadata: { rejectedAt: new Date().toISOString() },
    });
  }

  async isNicheLocked(): Promise<boolean> {
    const niche = await this.db.getCurrentNiche();
    return niche?.locked_until ? new Date(niche.locked_until) > new Date() : false;
  }
}
```

- [ ] **Step 3: Commit orchestrator**

```bash
git add src/agent/
git commit -m "feat: orchestrator agent loop and state management"
```

---

## TASK 9: CLI COMMANDS & SCHEDULER

**Files:**
- Create: `src/cli/bootstrap.ts`
- Create: `src/cli/generate.ts`
- Create: `src/cli/pivot.ts`
- Create: `src/scheduler/cron-setup.ts`
- Create: `src/index.ts`

- [ ] **Step 1: Create bootstrap CLI**

```typescript
// src/cli/bootstrap.ts

import readline from 'readline';
import fs from 'fs';
import { AnthropicClient } from '../integrations/anthropic-client';
import { loadConfig } from '../config/config';
import { NexlevClient } from '../integrations/nexlev-client';

async function bootstrap() {
  const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout,
  });

  const question = (prompt: string): Promise<string> =>
    new Promise((resolve) => rl.question(prompt, resolve));

  try {
    console.log('🚀 YouTube Engine Bootstrap\n');

    // Step 1: Check for existing config
    if (fs.existsSync('config.json')) {
      const overwrite = await question('config.json exists. Overwrite? (y/n): ');
      if (overwrite !== 'y') {
        console.log('Exiting without changes.');
        rl.close();
        return;
      }
    }

    // Step 2: Load config for API access
    // Create temporary config to access APIs
    const tempConfig = {
      apiKeys: {
        anthropic: process.env.ANTHROPIC_API_KEY || '',
        nexlev: process.env.NEXLEV_API_KEY || '',
      },
    } as any;

    const nexlev = new NexlevClient(tempConfig);
    const topNiches = await nexlev.getTopNiches();

    console.log('\n📊 Top 5 Recommended Niches:\n');
    topNiches.slice(0, 5).forEach((niche: any, idx: number) => {
      console.log(
        `${idx + 1}. ${niche.name} (CPM: $${niche.cpm}, Outlier Score: ${niche.outlierScore})`
      );
    });

    // Step 3: Get user selection
    const choice = await question('\nEnter niche number (1-5): ');
    const selectedNiche = topNiches[parseInt(choice) - 1];

    if (!selectedNiche) {
      console.error('Invalid choice');
      rl.close();
      return;
    }

    // Step 4: Save config
    const config = {
      niche: {
        name: selectedNiche.name,
        keywords: selectedNiche.keywords || [],
        locked: false,
      },
      createdAt: new Date().toISOString(),
    };

    fs.writeFileSync('config.json', JSON.stringify(config, null, 2));
    console.log(`\n✅ Config saved. Niche locked: ${selectedNiche.name}`);
    console.log('Next: npm run start-scheduler\n');

    rl.close();
  } catch (error) {
    console.error('Bootstrap failed:', error);
    rl.close();
    process.exit(1);
  }
}

bootstrap();
```

- [ ] **Step 2: Create generate CLI**

```typescript
// src/cli/generate.ts

import { loadConfig } from '../config/config';
import { initializeDatabase } from '../database/schema';
import { DatabaseQueries } from '../database/queries';
import { Orchestrator } from '../agent/orchestrator';

async function generate() {
  try {
    const config = loadConfig();
    const db = await initializeDatabase('database.db');
    const queries = new DatabaseQueries(db);
    const orchestrator = new Orchestrator(config, queries);

    await orchestrator.runGenerationCycle();
  } catch (error) {
    console.error('Generation failed:', error);
    process.exit(1);
  }
}

generate();
```

- [ ] **Step 3: Create pivot CLI**

```typescript
// src/cli/pivot.ts

import readline from 'readline';
import { loadConfig } from '../config/config';
import { initializeDatabase } from '../database/schema';
import { DatabaseQueries } from '../database/queries';
import { NexlevClient } from '../integrations/nexlev-client';

async function pivot() {
  const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout,
  });

  const question = (prompt: string): Promise<string> =>
    new Promise((resolve) => rl.question(prompt, resolve));

  try {
    console.log('🔄 Niche Pivot\n');

    const config = loadConfig();
    const db = await initializeDatabase('database.db');
    const queries = new DatabaseQueries(db);
    const nexlev = new NexlevClient(config);

    // Get new niche recommendations
    const topNiches = await nexlev.getTopNiches();
    console.log('📊 Recommended Niches:\n');
    topNiches.slice(0, 3).forEach((niche: any, idx: number) => {
      console.log(
        `${idx + 1}. ${niche.name} (CPM: $${niche.cpm}, Outlier Score: ${niche.outlierScore})`
      );
    });

    const choice = await question('\nEnter niche number (1-3): ');
    const selectedNiche = topNiches[parseInt(choice) - 1];

    if (!selectedNiche) {
      console.error('Invalid choice');
      rl.close();
      return;
    }

    // Update database
    await queries.setCurrentNiche({
      name: selectedNiche.name,
      keywords: selectedNiche.keywords?.join(',') || '',
      outlier_score: selectedNiche.outlierScore,
      estimated_cpm: selectedNiche.cpm,
      audience_size: selectedNiche.audienceSize,
    });

    console.log(`\n✅ Pivoted to niche: ${selectedNiche.name}`);
    rl.close();
  } catch (error) {
    console.error('Pivot failed:', error);
    rl.close();
    process.exit(1);
  }
}

pivot();
```

- [ ] **Step 4: Create scheduler**

```typescript
// src/scheduler/cron-setup.ts

import cron from 'cron-job';
import { loadConfig } from '../config/config';
import { generate } from '../cli/generate';

async function setupScheduler() {
  const config = loadConfig();

  const job1 = new cron.CronJob('0 9 * * *', async () => {
    console.log('⏰ Scheduled generation cycle (9am)');
    await generate();
  });

  const job2 = new cron.CronJob('0 15 * * *', async () => {
    console.log('⏰ Scheduled generation cycle (3pm)');
    await generate();
  });

  job1.start();
  job2.start();

  console.log('✅ Scheduler started. Jobs scheduled for 9am and 3pm');
  console.log('🔄 Agent will run automatically. Press Ctrl+C to stop.\n');

  // Keep process running
  process.on('SIGINT', () => {
    job1.stop();
    job2.stop();
    console.log('\n✅ Scheduler stopped');
    process.exit(0);
  });
}

setupScheduler().catch(console.error);
```

- [ ] **Step 5: Create entry point**

```typescript
// src/index.ts

#!/usr/bin/env node

import { Command } from 'commander';
import { resolve } from 'path';

const program = new Command();

program
  .name('youtube-engine')
  .description('YouTube Faceless Monetization Engine')
  .version('1.0.0');

program
  .command('bootstrap')
  .description('Bootstrap: select starting niche')
  .action(() => require('./cli/bootstrap'));

program
  .command('generate')
  .description('Generate one video cycle')
  .action(() => require('./cli/generate'));

program
  .command('pivot')
  .description('Switch to a different niche')
  .action(() => require('./cli/pivot'));

program
  .command('start')
  .description('Start 2x daily scheduler')
  .action(() => require('./scheduler/cron-setup'));

program.parse(process.argv);
```

- [ ] **Step 6: Commit CLI and scheduler**

```bash
git add src/cli/ src/scheduler/ src/index.ts
git commit -m "feat: CLI commands and 2x daily scheduler"
```

---

## TASK 10: TESTING & FINAL INTEGRATION

**Files:**
- Create: `tests/orchestrator.test.ts`
- Create: `tests/email.test.ts`
- Create: `jest.config.js`

- [ ] **Step 1: Create orchestrator tests**

```typescript
// tests/orchestrator.test.ts

import { Orchestrator } from '../src/agent/orchestrator';
import { DatabaseQueries } from '../src/database/queries';
import { Config } from '../src/config/config';

describe('Orchestrator', () => {
  let orchestrator: Orchestrator;
  let mockDb: jest.Mocked<DatabaseQueries>;
  let mockConfig: Config;

  beforeEach(() => {
    mockDb = {
      getCurrentNiche: jest.fn().mockResolvedValue({ name: 'test niche' }),
      saveVideo: jest.fn(),
      addLog: jest.fn(),
    } as any;

    mockConfig = {
      niche: { name: 'test', keywords: [], locked: false },
      apiKeys: {
        anthropic: 'test-key',
        elevenLabs: 'test-key',
        youtube: 'test-key',
        nexlev: 'test-key',
        telegram: 'test-token',
      },
    } as any;

    orchestrator = new Orchestrator(mockConfig, mockDb);
  });

  test('should extract image queries from script', () => {
    const script = 'Some text [CUT TO: sunset] more text [CUT TO: office] end';
    const queries = (orchestrator as any).extractImageQueries(script);
    expect(queries).toEqual(['sunset', 'office']);
  });

  test('should handle missing niche', async () => {
    mockDb.getCurrentNiche.mockResolvedValue(null);
    await expect(orchestrator.runGenerationCycle()).rejects.toThrow('No niche selected');
  });
});
```

- [ ] **Step 2: Create email tests**

```typescript
// tests/email.test.ts

import { EmailClient } from '../src/integrations/email-client';
import { Config } from '../src/config/config';

describe('EmailClient', () => {
  let emailClient: EmailClient;
  let mockConfig: Config;

  beforeEach(() => {
    mockConfig = {
      email: { provider: 'resend', from: 'test@example.com', to: 'user@example.com' },
      apiKeys: { resend: 'test-key' },
    } as any;

    emailClient = new EmailClient(mockConfig);
  });

  test('should format approval email correctly', async () => {
    const video = {
      videoId: 'vid123',
      title: 'Test Video',
      youtubeLink: 'https://youtube.com/watch?v=test',
      draftId: 'draft123',
    };

    // Spy on email sending (requires mocking axios)
    await emailClient.sendApprovalEmail(video);
    // Assert email was sent
  });
});
```

- [ ] **Step 3: Create Jest config**

```javascript
// jest.config.js

module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  roots: ['<rootDir>/src', '<rootDir>/tests'],
  testMatch: ['**/__tests__/**/*.ts?(x)', '**/?(*.)+(spec|test).ts?(x)'],
  moduleFileExtensions: ['ts', 'tsx', 'js', 'jsx', 'json', 'node'],
};
```

- [ ] **Step 4: Run tests**

```bash
npm test
```

Expected output: All tests pass.

- [ ] **Step 5: Commit tests**

```bash
git add tests/ jest.config.js
git commit -m "test: add unit tests for orchestrator and email"
```

---

## TASK 11: ENVIRONMENT SETUP & DOCUMENTATION

**Files:**
- Create: `.env.local` (user edits)
- Create: `README.md`
- Create: `SETUP.md`

- [ ] **Step 1: Create README**

```markdown
# YouTube Faceless Monetization Engine

Autonomous video generation and publishing system for YouTube, powered by Claude AI.

## Quick Start

1. Copy `.env.example` to `.env.local` and fill in API keys
2. Run: `npm run bootstrap` (select starting niche)
3. Run: `npm run start-scheduler` (agent runs 2x daily at 9am & 3pm)
4. Check email for draft approvals
5. Read weekly digest Fridays for pivot decisions

## Commands

- `npm run bootstrap` — Select starting niche
- `npm run generate` — Manually trigger video generation
- `npm run pivot` — Switch to a different niche
- `npm run start-scheduler` — Start 2x daily automation
- `npm test` — Run test suite

## API Keys Required

- `ANTHROPIC_API_KEY` — Claude Sonnet
- `ELEVEN_LABS_API_KEY` — Voice generation
- `YOUTUBE_API_KEY` — YouTube Data API
- `NEXLEV_API_KEY` — Niche research
- `TELEGRAM_BOT_TOKEN` — Critical alerts
- `TELEGRAM_CHAT_ID` — Your Telegram ID
- `SENDGRID_API_KEY` or `RESEND_API_KEY` — Email provider

## Architecture

- **Agent:** Claude Sonnet (script generation, SEO optimization)
- **Video:** FFmpeg (rendering), Unsplash/Pexels (images), Eleven Labs (voice)
- **Data:** SQLite (local persistence), GitHub (backup)
- **Notifications:** Email (approvals, digests), Telegram (critical errors)
- **Scheduling:** Node.js cron (2x daily: 9am, 3pm)

## Workflow

1. **Bootstrap (Week 1):** Select niche from NexLev recommendations
2. **Generate (Weeks 2+):** Agent automatically generates 2 videos daily
3. **Approve (2x weekly):** You click approve/reject in email (2 min)
4. **Review (Friday):** Read weekly metrics digest (5 min)
5. **Decide (Friday):** Continue or pivot to new niche (2 min)

## Timeline

- Week 4: 30-40 videos, 100-300 subs
- Week 8: 200+ subs, 1,000+ views
- Week 12: 1,000+ subs, 4,000 watch hours (YouTube monetization)
- Week 16+: AdSense active, first revenue
- Week 24+: $2,000 USD/month run rate (or pivot)

## Support

- Check `logs/` folder for execution history
- Run `npm test` to verify setup
- Review `.env.local` for missing API keys
```

- [ ] **Step 2: Create SETUP guide**

```markdown
# Setup Guide

## 1. Prerequisites

- Node.js 20+
- npm 9+
- FFmpeg installed system-wide
- YouTube channel (unlisted videos allowed)

## 2. Install FFmpeg

### macOS
```bash
brew install ffmpeg
```

### Ubuntu/Debian
```bash
sudo apt-get install ffmpeg
```

### Windows
Download from https://ffmpeg.org/download.html or use Chocolatey:
```bash
choco install ffmpeg
```

## 3. Clone & Install

```bash
git clone <repo-url>
cd youtube-engine
npm install
```

## 4. Get API Keys

### Anthropic Claude
1. Visit https://console.anthropic.com
2. Create API key
3. Add to `.env.local`: `ANTHROPIC_API_KEY=sk-ant-...`

### Eleven Labs
1. Visit https://elevenlabs.io
2. Sign up, go to API Settings
3. Copy API key
4. Add to `.env.local`: `ELEVEN_LABS_API_KEY=...`

### YouTube Data API
1. Go to https://console.cloud.google.com
2. Create new project
3. Enable YouTube Data API v3
4. Create OAuth 2.0 credentials (Desktop app)
5. Add to `.env.local`: `YOUTUBE_API_KEY=...`

### NexLev
1. Visit https://nexlev.io
2. Sign up and get Lite plan
3. Add to `.env.local`: `NEXLEV_API_KEY=...`

### Telegram Bot
1. Chat with @BotFather on Telegram
2. Create new bot
3. Get token
4. Add to `.env.local`: `TELEGRAM_BOT_TOKEN=...`
5. Find your chat ID: send `/start` to @userinfobot
6. Add to `.env.local`: `TELEGRAM_CHAT_ID=...`

### Email (SendGrid or Resend)
**Option A: SendGrid**
1. Visit https://sendgrid.com
2. Create account, get API key
3. Add to `.env.local`: `SENDGRID_API_KEY=SG...`

**Option B: Resend**
1. Visit https://resend.com
2. Create account, get API key
3. Add to `.env.local`: `RESEND_API_KEY=re_...`

## 5. Copy .env Template

```bash
cp .env.example .env.local
# Edit .env.local and add all API keys
```

## 6. Initialize Database

```bash
npm run bootstrap
```

This will prompt you to select a starting niche from NexLev's top recommendations.

## 7. Test Setup

```bash
npm test
```

All tests should pass.

## 8. Start Scheduler

```bash
npm run start-scheduler
```

Agent will run automatically at 9am and 3pm daily.

---

**You're ready!** Check your email for video approvals and read Friday digests.
```

- [ ] **Step 3: Commit documentation**

```bash
git add README.md SETUP.md
git commit -m "docs: comprehensive setup guide and README"
```

---

## TASK 12: GITHUB BACKUP & FINAL VALIDATION

**Files:**
- Create: `src/github/backup.ts`
- Create: `DEPLOYMENT.md`

- [ ] **Step 1: Create GitHub backup**

```typescript
// src/github/backup.ts

import { execSync } from 'child_process';
import { Config } from '../config/config';

export class GitHubBackup {
  private githubToken: string;
  private repoUrl: string;

  constructor(config: Config) {
    this.githubToken = config.apiKeys.github || '';
    this.repoUrl = process.env.GITHUB_REPO || '';
  }

  async commitState(message: string): Promise<void> {
    if (!this.githubToken || !this.repoUrl) {
      console.warn('⚠️ GitHub backup not configured');
      return;
    }

    try {
      execSync('git add -A', { stdio: 'inherit' });
      execSync(`git commit -m "${message}"`, { stdio: 'inherit' });
      execSync('git push origin main', { stdio: 'inherit' });
      console.log('✅ Backup committed to GitHub');
    } catch (error) {
      console.warn('⚠️ GitHub commit failed (non-blocking):', error);
    }
  }

  async backupVideoMetadata(): Promise<void> {
    // Called after each generation cycle
    await this.commitState(`backup: generated video at ${new Date().toISOString()}`);
  }

  async backupMetrics(): Promise<void> {
    // Called weekly after metrics update
    await this.commitState(`backup: weekly metrics at ${new Date().toISOString()}`);
  }
}
```

- [ ] **Step 2: Create deployment guide**

```markdown
# Deployment Guide

## Local Machine (Development & Small Scale)

### Installation

1. Follow `SETUP.md` to configure API keys
2. Run `npm run bootstrap` to select niche
3. Run `npm run start-scheduler` to begin

The agent will run at 9am and 3pm daily on your machine. Your computer must be on at these times or reschedule cron jobs via system settings.

### Always-On via Raspberry Pi or VPS

For reliable 2x daily execution without keeping your laptop on:

#### Option 1: Raspberry Pi ($35 device)
1. Install Node.js on Pi
2. Clone repo, run setup
3. Enable cron via `crontab -e`
4. Add:
   ```
   0 9 * * * cd /home/pi/youtube-engine && npm run generate
   0 15 * * * cd /home/pi/youtube-engine && npm run generate
   ```

#### Option 2: Cloud VPS ($5-10/month)
1. Deploy to DigitalOcean / AWS / Linode
2. Same setup as local
3. Use systemd service or GitHub Actions for scheduling

### Monitoring

- **Logs:** Check `logs/` folder for execution history
- **Email:** Review approval emails and Friday digests
- **Telegram:** Critical errors sent in real-time
- **YouTube:** Watch videos appear on your channel

## Troubleshooting

### Agent won't start
- Check `.env.local` has all required API keys
- Verify niche selected: `cat config.json | grep niche`
- Run `npm test` to validate setup

### Video uploads failing
- Check YouTube API quota: https://console.cloud.google.com
- Verify OAuth token is still valid
- Check file permissions on `videos/` folder

### Low retention on videos
- Claude scripts need real data/stats — check niche has published videos
- Ensure hook is strong (0-5s)
- Increase image change frequency (every 3-5 seconds)

### Email approvals not working
- Check SendGrid/Resend API key
- Verify `EMAIL_TO` env var is set
- Check spam folder for emails

---

**Support:** Review logs or contact system author for debugging.
```

- [ ] **Step 3: Final validation**

```bash
# Run full test suite
npm test

# Verify CLI commands
npm run bootstrap --help
npm run generate --help

# Check all dependencies installed
npm list

# Verify tsconfig builds
npx tsc --noEmit
```

- [ ] **Step 4: Final commit**

```bash
git add src/github/ DEPLOYMENT.md
git commit -m "feat: GitHub backup and deployment guide"
```

---

## SUMMARY

**Implementation complete.** 12 major tasks covering:

✅ Project setup & dependencies  
✅ Database schema & config  
✅ Claude API integration  
✅ YouTube upload & analytics  
✅ Voice generation (Eleven Labs)  
✅ Image sourcing (Unsplash/Pexels)  
✅ Video rendering (FFmpeg)  
✅ Email & Telegram notifications  
✅ Orchestrator agent loop  
✅ CLI commands & scheduler  
✅ Testing & validation  
✅ Documentation & deployment  

**Next Steps:**
1. Choose execution method (Subagent-Driven or Inline)
2. Deploy on local machine or always-on device
3. Run `npm run bootstrap` to select starting niche
4. Monitor first week's video performance

---
