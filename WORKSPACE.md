# GitHub Pages Homepage Workspace

This folder is the working project for Kai Liu's GitHub.io homepage.

## Current Setup

- Template: `sproogen/modern-resume-theme`
- Engine: Jekyll, compatible with GitHub Pages
- Local branch: `main`
- Remote default branch detected: `master`
- Visual direction: light, concise, polished, not decorative
- Deployment mode: GitHub Pages, deploy from branch root

## Content Sources

- Enriched English source profile: `resume.md`
- Repository-facing overview: `README.md`
- Homepage content configuration: `_config.yml`
- Local project evidence stays outside this repository.

## Page Structure

The English profile in [resume.md](resume.md) feeds the copy in [_config.yml](_config.yml). The research list uses [section-research.html](_includes/section-research.html).

- [E3-Nav](projects/lander-nav/index.md) retains its original URL. The page includes three manuscript figures and the RGB and top-down videos.
- [SFRL](projects/sfrl/index.md) includes the task illustration and framework. The review PDF is excluded.
- [PhysArtGen](projects/physartgen/index.md) uses a browser-compatible H.264 derivative and links the original HEVC video.
- The [VLA survey](projects/vla-survey/index.md) includes the architecture taxonomy and a link to the published article on CNKI.

## Local Assets

Use the corresponding subfolder of `assets/projects/` for figures, video files and posters. Keep local paths, manuscript PDFs and review identifiers out of published content. Review submission status and asset permissions before publishing.

## Deployment Note

When the content is ready, push this folder to a GitHub repository named:

```text
krona12.github.io
```

In the repository's Pages settings, choose **Deploy from a branch**, then select `master` and the repository root.

Expected public URL:

```text
https://krona12.github.io
```
