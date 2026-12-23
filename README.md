# Kai Liu Personal Homepage

This repository is the local workspace for Kai Liu's GitHub Pages personal homepage. The site is based on a light, concise Jekyll resume theme and focuses on embodied intelligence, vision-language navigation, VLA models, and computer vision.

## Profile Source

The primary content source is [`resume.md`](resume.md). It contains:

- English biography and education background
- Research interests
- Four research papers with figures, demonstrations and results
- Education and academic record

The website should be updated from `resume.md` first, then reflected in the Jekyll homepage configuration and project pages.

## Page Structure

The English profile in [resume.md](resume.md) feeds the copy in [_config.yml](_config.yml). The research list uses [section-research.html](_includes/section-research.html).

- [E3-Nav](projects/lander-nav/index.md) retains its original URL. The page includes three manuscript figures and the RGB and top-down videos.
- [SFRL](projects/sfrl/index.md) includes the task illustration and framework. The review PDF is excluded.
- [PhysArtGen](projects/physartgen/index.md) uses a browser-compatible H.264 derivative and links the original HEVC video.
- The [VLA survey](projects/vla-survey/index.md) includes the architecture taxonomy and a link to the published article on CNKI.

## Local Assets

Use the corresponding subfolder of `assets/projects/` for figures, video files and posters. Keep local paths, manuscript PDFs and review identifiers out of published content. Review submission status and asset permissions before publishing.

## Deployment

When ready, push this folder to a GitHub repository named:

```text
krona12.github.io
```

Then enable GitHub Pages with **Deploy from a branch** as the source. Use the `master` branch and the repository root.

Expected public URL:

```text
https://krona12.github.io
```

## Template Credit

The original visual base comes from [`sproogen/modern-resume-theme`](https://github.com/sproogen/modern-resume-theme), released under the MIT License.
