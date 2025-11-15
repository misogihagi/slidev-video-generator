# 📽️ Slidev Video Converter

**Convert your Slidev Markdown presentations into dynamic videos** with AI-powered voice narration and seamless slide-to-video synthesis.

-----

## 🚀 Overview

This open-source tool automates the process of transforming static Slidev markdown files into polished video content. Ideal for automated content creation, e-learning materials, and hands-free presentation sharing.

  * **Slide-by-Slide Extraction**: Automatically renders each individual Slidev slide (separated by `---` in Markdown) into a high-resolution image.
  * **AI Voice Synthesis**: Generates a natural-sounding voiceover by reading the corresponding speaker notes/comments for each slide.
  * **Video Compositing**: Merges the rendered slide images with the AI-generated audio track to create a final MP4 video file.
  * **GitHub Actions Ready**: Designed for effortless integration into your CI/CD pipeline for automated video generation on every push or release.

-----

## ✨ Key Features

  * **Direct Markdown Input**: Uses your existing Slidev Markdown file as the single source of truth for both visuals and script.
  * **High-Quality Output**: Utilizes powerful rendering tools (e.g., Puppeteer) and compositing libraries (e.g., FFmpeg) for professional results.
  * **Automated Workflow**: Fully compatible with GitHub Actions to minimize manual steps.

-----

## 🛠️ Prerequisites

To run this tool, you will need:

  * Node.js (LTS recommended)
  * A Slidev project setup locally.
  * A video rendering engine (e.g., FFmpeg for compositing).
  * An API key for an **AI Text-to-Speech (TTS) service** (e.g., Google Cloud TTS, Azure Cognitive Services, etc.).

-----

## 📝 Usage Guide

### 1\. Installation

```bash
# Clone the repository
git clone [YOUR_REPOSITORY_URL]
cd slidev-ai-video-converter

# Install dependencies
npm install
```

### 2\. Configuration

Set up your API key and configuration variables. It's recommended to use a `.env` file or environment variables.

```
# Example .env file
# Rendering settings
SLIDE_WIDTH=1920
SLIDE_HEIGHT=1080

# AI Text-to-Speech API Key
# Replace with your specific provider's key
AI_TTS_API_KEY=[YOUR_AI_API_KEY]
```

### 3\. Preparing Your Slides

Write the narration text for each slide using **Slidev's speaker notes feature** (HTML comments) directly within your `slides.md` file.

```markdown
# Slide 1: Introduction

The first step in any project is planning.

---

# Slide 2: The Core Concept

...
```

### 4\. Generating the Video

Run the conversion script from your terminal:

```bash
npx slidev-video-converter generate --input ./slides.md --output ./output.mp4
```

-----

## ⚙️ GitHub Actions Integration

Automate your video creation whenever you update your slides on GitHub.

### 1\. Configure Secrets

Add your AI service API key as a repository secret in GitHub (**Settings \> Secrets and variables \> Actions**), for example, named `AI_TTS_API_KEY`.

### 2\. Create the Workflow

Create a file at `.github/workflows/video-generation.yml` with the following content:

```yaml
name: Generate Slide Video

on:
  push:
    branches:
      - main
    paths:
      - 'slides.md' # Trigger only when the slide file changes
  workflow_dispatch: # Allows for manual execution

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: ⬇️ Checkout code
        uses: actions/checkout@v4

      - name: 🛠️ Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: 📦 Install dependencies
        run: npm install

      - name: 🎬 Generate Video
        env:
          # Pass the API key securely from GitHub Secrets
          AI_TTS_API_KEY: ${{ secrets.AI_TTS_API_KEY }} 
        run: |
          # The main conversion command
          npx slidev-video-converter generate --input ./slides.md --output ./presentation.mp4

      - name: 📤 Upload Video Artifact
        uses: actions/upload-artifact@v4
        with:
          name: slide-presentation-video
          path: presentation.mp4
```

-----

## 🤝 Contributing

We welcome contributions\! Whether it's bug reports, feature requests, or pull requests, please see the `CONTRIBUTING.md` file for details on how to get started.

-----

## 📄 License

This project is licensed under the [LICENSE TYPE, e.g., MIT License].

-----

Is there anything else I can help you with, perhaps drafting the `CONTRIBUTING.md` or a sample configuration file?
