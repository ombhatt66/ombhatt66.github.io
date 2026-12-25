# Om Bhatt Portfolio

## Publish on GitHub Pages

1. Extract this ZIP.
2. Upload the contents (not the containing folder) to the root of your GitHub repository, preserving the assets folder.
3. Enable GitHub Pages from the repository's publishing settings and select the branch containing these files, using the root folder.
4. Open the published HTTPS URL on your phone.

Use a static HTTP server for local testing, or open index.html alongside the assets directory. Do not move or rename the MP4 without updating its relative links.

- index.html: portfolio homepage
- assets/speaker-demo.mp4: H.264/AAC demonstration video, optimized for progressive playback
- assets/speaker-demo.jpg: original video poster
- .nojekyll: disables Jekyll processing for this static site

The video has native controls, inline mobile playback and a direct MP4 fallback.
