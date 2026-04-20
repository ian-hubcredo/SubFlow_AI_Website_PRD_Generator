# Tool - Write Website PRD

## Overview

A reusable sub-workflow tool that takes scraped website content and generates a comprehensive Product Requirements Document (PRD) for a website redesign. It uses Gemini 2.5 Pro to analyze the existing site structure, infer the target audience and goals, and produce a detailed PRD formatted for AI website builders like Lovable.dev. The PRD includes project overview, visual style guide (colors, typography), and a page-by-page section breakdown with content and layout specifications.

## How It Works

```
Execute Workflow Trigger (website_content) -> Gemini 2.5 Pro (analyze content + generate PRD with visual style, layout, sections) -> Set result
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Workflow Trigger\nwebsite_content"] --> B["Gemini 2.5 Pro\nAnalyze + Generate PRD\n(Style, Layout, Sections)"]
    B --> C["Set Result\nprd_result"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style C fill:#274C36,color:#fff
```

## Integrations

- **Google Gemini (2.5 Pro)** - Website analysis and PRD generation

## Setup

1. Import `Tool_Write_Website_PRD.json` into your n8n instance.
2. Configure Google Gemini credentials.
3. Call from a parent workflow using the Execute Workflow node, passing website_content (markdown) as input.
