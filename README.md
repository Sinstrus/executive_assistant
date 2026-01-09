# Executive Assistant - Claude Code Project

Personal executive assistant powered by Claude Code for task automation, research, and communication drafting.

## Overview

This project provides a structured framework for Claude Code to act as an executive assistant, handling:

- **Research tasks** - Agentic web research with structured deliverables
- **Communication drafts** - Emails, SMS, LinkedIn messages in my voice
- **Action planning** - Breaking down projects into concrete steps
- **Document creation** - Reports, briefs, summaries

## Setup

### Prerequisites

- [Claude Code](https://docs.anthropic.com/claude-code) installed
- Claude API access (via subscription or API key)

### Installation

```bash
# Clone the repository
git clone https://github.com/[username]/executive_assistant.git
cd executive_assistant

# Add your profile files
cp /path/to/your/resume.md profile/resume.md
cp /path/to/your/linkedin_profile.txt profile/linkedin_profile.txt
```

### Configuration

1. Update `profile/resume.md` with your current resume
2. Update `profile/linkedin_profile.txt` with your LinkedIn profile text
3. Customize `CLAUDE.md` instructions for your:
   - Communication style
   - Technical domain keywords
   - Scheduling links
   - Output preferences

## Usage

### Start Claude Code in this directory

```bash
cd ~/projects/executive_assistant
claude
```

Claude will automatically read `CLAUDE.md` for instructions.

### Example Tasks

**Research task:**
```
Research biosecurity think tanks from this page: [URL]
Find reports from the last 5 years that align with my technical background.
Identify the authors and create a prioritized contact list.
```

**Draft communication:**
```
Draft an email to [Name] at [Organization].
Context: We met at [Event], discussed [Topic].
Goal: Set up a follow-up call to discuss [Opportunity].
```

**Action planning:**
```
Create an action plan for transitioning from industry to policy work.
Include: networking targets, skill gaps, timeline, resources.
```

## Folder Structure

```
executive_assistant/
├── CLAUDE.md              # Main instructions for Claude Code
├── README.md              # This file
├── profile/               # Personal context files (gitignored)
│   ├── resume.md          # Your resume
│   └── linkedin_profile.txt
├── prompts/               # Reusable task prompt templates
│   ├── research_think_tanks.md
│   ├── draft_introduction_email.md
│   └── ...
├── templates/             # Output format templates
│   ├── research_brief.md
│   ├── contact_list.md
│   └── ...
├── outputs/               # Generated deliverables (gitignored)
│   └── YYYYMMDD_*.md
└── tasks/                 # Task logs and tracking (optional)
```

## Key Features

### Voice Matching
Claude is trained on examples of my communication style (email, SMS, LinkedIn) to produce drafts that sound like me.

### Agentic Research
For research tasks, Claude will:
1. Start at a provided URL
2. Systematically explore linked organizations/pages
3. Extract relevant information (reports, authors, dates)
4. Cross-reference with my technical background
5. Produce structured output with recommendations

### Profile-Aware Context
Every task execution starts with loading my resume and LinkedIn profile, ensuring responses are personalized and relevant to my background.

## Customization

### Adding Your Voice Samples

Edit `CLAUDE.md` and update the communication style sections with your own examples:

```markdown
### Email Style
**Example:**
[Paste 2-3 real emails you've sent that represent your style]
```

### Domain Keywords

Update the "Technical Domain Keywords" section to match your expertise:

```markdown
**Core Expertise:**
- [Your field 1]
- [Your field 2]
...
```

### Output Formats

Customize the output templates in `CLAUDE.md` or add new templates to `templates/`.

## Privacy Notes

- `profile/` and `outputs/` directories are gitignored by default
- Never commit API keys or sensitive personal information
- Review all outputs before sending/sharing

## License

Personal use. Feel free to fork and adapt for your own executive assistant setup.
