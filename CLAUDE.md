# CLAUDE.md

## Repository Overview

`lannok/images` is an image asset repository used for storing and serving images (e.g., for use in documentation, READMEs, wikis, or web projects).

## Repository Structure

Images should be organized in directories by purpose or project:

```
/
├── CLAUDE.md          # This file – guidance for AI assistants
├── README.md          # Repository description (if needed)
└── <category>/        # Image directories organized by topic/project
```

## Conventions

- **File naming**: Use lowercase with hyphens for filenames (e.g., `project-logo.png`, `screenshot-dashboard.png`). Avoid spaces and special characters.
- **Formats**: Prefer `.png` for screenshots and diagrams, `.svg` for icons and vector graphics, `.jpg`/`.jpeg` for photos. Use `.webp` when smaller file size is preferred.
- **Organization**: Group related images in descriptive subdirectories.
- **Size**: Keep individual image files reasonable in size. Compress large images before committing.

## Git Workflow

- **Default branch**: `master`
- **Commit messages**: Use clear, descriptive messages (e.g., "Add dashboard screenshots for docs site").
- **Binary files**: This repo primarily holds binary image assets. Be mindful that git does not diff binaries efficiently — avoid unnecessary re-commits of unchanged images.

## For AI Assistants

- This is an asset repository, not a code project. There are no build steps, tests, or linters.
- When adding images, follow the naming and organization conventions above.
- Do not delete or overwrite existing images without explicit user confirmation, as they may be referenced externally via URL.
