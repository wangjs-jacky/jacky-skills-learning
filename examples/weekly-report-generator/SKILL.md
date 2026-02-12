---
name: weekly-report-generator
description: Generate structured weekly reports in Markdown format using company template. Use when user asks to create a weekly report, summarize weekly work, or generate status updates.
---

# Weekly Report Generator

Generate professional weekly reports using the company template.

## Quick Start

Ask user for:
1. **Week number/date**: Which week to report?
2. **Work items**: What was accomplished this week?
3. **Next plans**: What's planned for next week?

Then generate report using the template.

## Workflow

1. Collect information from user
2. Copy template from `assets/weekly-report-template.md`
3. Fill in the template sections:
   - Week number
   - Completed work items
   - Work in progress
   - Next week plans
   - Blockers/issues
4. Output to `output/weekly-report-week-XX.md`

## Template Structure

The template has these sections:
- **Overview**: Week number and dates
- **Completed**: Work items finished this week
- **In Progress**: Ongoing work
- **Next Week**: Planned work
- **Blockers**: Any issues or blockers

## Resources

- `assets/weekly-report-template.md`: Company report template
- `examples/`: Sample filled reports for reference
