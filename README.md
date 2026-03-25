# Claude Code Skill: Power BI PBIR

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) that provides guided workflows for developing Power BI Reports in the **PBIR (Power BI Report)** JSON file format.

## What This Skill Does

Once installed, Claude will automatically activate this skill when you work on Power BI Report tasks, including:

- Creating new reports on top of semantic models
- Editing visuals, pages, and bookmarks
- Aligning and laying out visuals on a canvas
- Renaming folders for readability
- Rebinding reports to different semantic models
- Deploying reports to Fabric workspaces
- Exporting reports from workspaces
- Running Best Practices Analysis (BPA) against report definitions

## File Structure

```
powerbi-pbir/
├── SKILL.md                          # Main skill definition loaded by Claude Code
├── references/
│   └── pbip.md                       # PBIP project structure reference
├── scripts/
│   ├── bpa.ps1                       # Best Practices Analyzer PowerShell script
│   └── bpa-rules-report.json         # Default BPA rules for reports
└── assets/
    └── templateReport/               # Starter report template
        ├── report/                   # PBIR report definition (pages, visuals, theme)
        ├── report.dummyModel/        # Dummy semantic model for template testing
        ├── template-report-kb.md     # Knowledge base for adapting the template
        ├── report-layout.png         # Visual of the template layout
        └── templateReport.pbip       # PBIP project file
```

## Installation

### Prerequisites

- [Claude Code](https://claude.ai/code) installed
- PowerShell 7+ (for BPA scripts)

### Steps

1. **Clone or download this repository:**

   ```bash
   git clone https://github.com/eperks-Flynnrg/claude-skill-powerbi-pbir.git
   ```

2. **Copy the skill folder into your Claude Code skills directory:**

   **Windows:**
   ```powershell
   Copy-Item -Recurse -Force ".\claude-skill-powerbi-pbir" "$env:USERPROFILE\.claude\skills\powerbi-pbir"
   ```

   **Mac/Linux:**
   ```bash
   cp -r ./claude-skill-powerbi-pbir ~/.claude/skills/powerbi-pbir
   ```

3. **Verify the skill is registered** by starting Claude Code — you should see `powerbi-pbir` listed in the available skills.

## Usage

The skill activates automatically when you ask Claude to work on PBIR files. Example prompts:

- *"Create a new report connected to my Sales semantic model"*
- *"Add a bar chart to the main page of this report"*
- *"Align all visuals on page 1"*
- *"Run best practices analysis on this report"*
- *"Deploy this report to my Fabric workspace"*

### Running BPA Manually

```powershell
.\.claude\skills\powerbi-pbir\scripts\bpa.ps1 `
  -reports "path\to\Your.Report\definition" `
  -rulesFilePath ".\.claude\skills\powerbi-pbir\scripts\bpa-rules-report.json"
```

## Related Skills

This skill focuses on **report layout and visuals only**. For related work:

| Need | Skill |
|------|-------|
| Semantic model development (tables, measures, DAX) | `powerbi-semantic-model` |
| TMDL syntax for model definition files | `powerbi-tmdl` |
| Workspace operations, deploy/export via Fabric REST | `fabric-cli` |

## Requirements

- Power BI reports must use **PBIR format** (reports with a `definition/` folder containing `report.json`, `pages/`, and `version.json`)
- PBIP format is required for local file-based development
