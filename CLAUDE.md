# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a **Claude Code Skill** for App Store Optimization (ASO). It provides domain expertise for optimizing mobile app listings on the Apple App Store and Google Play Store.

## Skill Structure

The skill is defined in SKILL.md with YAML frontmatter:
- `name`: `optimizing-app-store-listings`
- `description`: Triggers on ASO tasks, app metadata writing, competitor analysis, app visibility improvement, and mobile app marketing queries

## File Architecture

| File | Purpose |
|------|---------|
| SKILL.md | Main skill entry point with core ASO principles, platform limits, templates, and audit checklist |
| keyword-research.md | Deep dive on keyword strategy (discovery, expansion, validation, organization) |
| visual-assets.md | Screenshot, icon, and video optimization guidance |
| competitive-analysis.md | Frameworks for analyzing competitor app store listings |
| localization.md | International ASO strategy and market-specific notes |
| examples.md | Concrete examples, case studies, and output templates |

## Key Reference Data

### Platform Character Limits (Critical)
- **Title**: 30 chars (both platforms)
- **Apple Subtitle**: 30 chars
- **Apple Keywords**: 100 chars (comma-separated, no spaces after commas)
- **Google Short Description**: 80 chars
- **Descriptions**: 4,000 chars (both platforms)

### Indexation Rules
- Apple: Title, Subtitle, and Keywords field are indexed (Description is NOT)
- Google: Title, Short Description, and Full Description are ALL indexed

## When Updating This Skill

1. Keep platform character limits accurate—these change occasionally with App Store/Play Store updates
2. Maintain the separation between strategy (SKILL.md) and deep-dive references (other files)
3. Examples in examples.md should reflect current ASO best practices
4. Localization.md market notes should be periodically validated against current regional trends
