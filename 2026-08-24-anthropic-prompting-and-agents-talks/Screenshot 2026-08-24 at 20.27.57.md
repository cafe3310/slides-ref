# Prompting 101 | Code w/ Claude

Presented at Code w/ Claude by @anthropic-ai on May 22, 2025 in San Francisco, CA, USA.

## Workbench Case Study: Accident Report Form Analysis - v4
- **Model**: `claude-sonnet-4-20250514`
- **Technique**: XML task breakdown + Multimodal input analysis (`form-numbered.jpg` + `<sketch_image>`)
- **Systematic Structure**:
  - `<task id=3>`: List any boxes that appear to have been corrected... `</task id=3>`
  - `<task id=4>`: Next, review the sketch `<sketch_image>` of the accident... determine findings in format: `</task id=4>`
- **Structured Output**:
  - Model generates `<form_analysis>` step-by-step checklist of checkboxes before synthesizing findings.
