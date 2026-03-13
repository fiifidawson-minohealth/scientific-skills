1. Global (all projects) — recommended                                                                                                                                                                                 
                                                                                                                                                                                                                           # Symlink or clone into your personal skills directory                                                                                                                                                                   mkdir -p ~/.claude/skills                                                                                                                                                                                                # Option A: symlink the whole collection                                                                                                                                                                                 ln -s /c/Users/minom/devdawson/GitHub/scientific-skills/scientific-skills/* ~/.claude/skills/                                                                                                                                                                                                                                                                                                                                                   
  # Option B: symlink only specific skills you want
  ln -s /c/Users/minom/devdawson/GitHub/scientific-skills/scientific-skills/rdkit ~/.claude/skills/rdkit


2. Project-level (just this project)

  # From your project root
  mkdir -p .claude/skills
  ln -s /path/to/scientific-skills/scientific-skills/rdkit .claude/skills/rdkit


  How It Works

  - Claude Code auto-discovers skills from `~/.claude/skills/ (personal)` and `.claude/skills/ (project-level)`
  - Each skill directory must contain a SKILL.md with YAML frontmatter (name, description) + markdown instructions
  - Skills are invoked either:
    - Manually: /skill-name (like a slash command)
    - Automatically: Claude reads the description field and triggers the skill when relevant

  Priority Order (highest → lowest)

  1. Enterprise managed
  2. Personal (~/.claude/skills/)
  3. Project (.claude/skills/)
  4. Plugin