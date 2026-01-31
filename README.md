# ASO Agent Skill for Claude Code

A Claude Code skill providing domain expertise for **App Store Optimization (ASO)**—helping you optimize mobile app listings for the Apple App Store and Google Play Store.

## What is This?

This is a [Claude Code Skill](https://docs.anthropic.com/en/docs/claude-code/skills)—a collection of markdown files that give Claude specialized knowledge about ASO. When activated, Claude can help you:

- Write optimized app titles, subtitles, and descriptions
- Research and prioritize keywords
- Audit existing app store listings
- Analyze competitor apps
- Create localized metadata for international markets
- Design screenshot and video strategies

## Installation

### Option 1: Clone to your project

```bash
git clone https://github.com/yourusername/aso-agent-skill.git .claude/skills/aso
```

### Option 2: Add as a git submodule

```bash
git submodule add https://github.com/yourusername/aso-agent-skill.git .claude/skills/aso
```

### Option 3: Copy files directly

Copy the contents of this repository into `.claude/skills/aso/` in your project.

## Usage

Once installed, Claude Code will automatically activate this skill when you ask about:

- ASO or App Store Optimization
- Writing app titles, descriptions, or keywords
- Analyzing competitor apps
- Improving app visibility or organic downloads
- App store rankings or metadata optimization
- Mobile app marketing

### Example Prompts

```
"Help me write an App Store listing for my meditation app"

"Audit my current Google Play metadata and suggest improvements"

"Research keywords for a fitness app targeting beginners"

"How should I localize my app for the Japanese market?"

"Analyze the top 5 competitors in the habit tracking category"
```

## File Structure

| File | Description |
|------|-------------|
| [SKILL.md](SKILL.md) | Main entry point—core principles, platform limits, templates, audit checklist |
| [keyword-research.md](keyword-research.md) | Deep dive on keyword discovery, expansion, validation, and organization |
| [visual-assets.md](visual-assets.md) | Screenshot, icon, and app preview video optimization |
| [competitive-analysis.md](competitive-analysis.md) | Frameworks for analyzing competitor listings |
| [localization.md](localization.md) | International ASO strategy and market-specific guidance |
| [examples.md](examples.md) | Concrete examples, case studies, and output templates |

