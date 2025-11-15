Slidev Video GeneratorOverviewThis open-source tool automatically converts Markdown files created with the popular presentation framework Slidev into video files, complete with synthesized, high-quality AI voice narration.It aims to fully automate the process from presentation preparation to video publication, supporting the creation of high-quality content suitable for platforms like YouTube or educational sites.Key FeaturesSlidev Markdown Compatibility: Accepts Slidev-formatted Markdown files as direct input.Slide-by-Slide Processing: Each slide is captured as an individual image (PNG/JPEG) for sequential processing.AI Voice Synthesis: Text provided in the slide's notes/comments section is converted into natural-sounding narration using an AI Text-to-Speech (TTS) service.Video Synthesis: The captured slide images and corresponding AI narration audio are merged to generate the final video file (expected to be MP4 format).GitHub Actions Integration: Integrates into your CI/CD pipeline, allowing automatic video generation and deployment triggered by events like pushes or tag creation.How It Worksslidev export (or similar command): Slidev is used to generate static assets (images) of the slides.Note Parsing: The tool extracts the narration script (text between <!-- and -->) corresponding to each slide from the Markdown file.AI API Call: The extracted text is sent to a TTS API (e.g., Google TTS, OpenAI TTS, Azure Speech Service) to generate the audio file.FFmpeg Integration: The powerful open-source tool FFmpeg is used to combine the slide images and the generated audio files, finalizing the video output.Setup1. PrerequisitesNode.js (v18+)Slidev installed globally or locallyFFmpeg (required for video merging)An API key for your chosen AI Text-to-Speech service2. Environment VariablesSet the following environment variables to configure the AI TTS API. (Adjust variables based on the service you choose to use.)# Example for Google Cloud Text-to-Speech
export AI_TTS_API_KEY="YOUR_API_KEY"
export AI_TTS_VOICE_NAME="en-US-Standard-C"

3. InstallationThe generator tool is available as an npm package.npm install -g slidev-video-generator

UsageRun the following command within your Slidev project directory:slidev-video-generator input.md --output-dir ./dist/videos --video-name final-presentation.mp4

ArgumentDescriptionRequiredinput.mdPath to the Slidev Markdown file.Yes--output-dirOutput directory for the video and intermediate assets.No (Default: ./dist)--video-nameFilename for the output video.No (Default: presentation.mp4)Slide Note AnnotationsThe narration script that the AI reads aloud must be written inside Markdown comments directly following the slide content.---
# Title of Page 1
---

<!-- This sentence will be read aloud as the narration for the first slide. -->
Hello everyone, thank you for joining us today for this presentation.

---
# Title of Page 2
---

<!-- This is a longer narration script corresponding to the second slide. -->
On this slide, we will delve into the core technology of this project: specifically, the combination of AI voice synthesis and the powerful video processing capabilities of FFmpeg.

