# Lab Notebook — Claude Code Slash Command

A Claude Code slash command (`/lab-notebook`) that converts raw lab notes into a structured electronic lab notebook entry and saves it as a formatted Word document (`.docx`).

## What it does

1. **Parses raw notes** — extracts or infers date, experimenter, experiment type, objective, materials, protocol steps, results, QC flags, and next steps.
2. **Generates a structured entry** — organizes everything into a standardized ELN format with tables and sections.
3. **Saves a `.docx` file** — uses `python-docx` to write a formatted Word document to `C:\Users\<you>\Documents\Lab_Notebook\`.

Output filename format: `data_{YYYY-MM-DD}_time_{HH-MM-SS}.docx`

## Installation

Copy `lab-notebook.md` into your Claude Code commands directory:

```
~/.claude/commands/lab-notebook.md       # macOS / Linux
C:\Users\<you>\.claude\commands\lab-notebook.md   # Windows
```

Requires Python and `python-docx` (auto-installed on first run if missing).

## Usage

```
/lab-notebook <your raw lab notes here>
```

Paste any freeform notes — the command handles ambiguous or incomplete information by inferring reasonable values and flagging uncertainties.

## Output sections

| Section | Description |
|---------|-------------|
| Objective | 1–3 sentence summary of the experiment goal |
| Materials & Reagents | Table of all reagents, kits, samples, primers |
| Protocol Steps | Numbered steps reconstructed from notes; deviations flagged with ⚠️ |
| Results | Raw data table + narrative summary |
| QC Flags | Missing controls, anomalous values, follow-up items (HIGH / MEDIUM / LOW severity) |
| Next Steps | Checkbox action items |
| Original Input | The raw notes preserved verbatim |
