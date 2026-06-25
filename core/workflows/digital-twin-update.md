# Workflow: Digital Twin Update

Structured persistence after any significant interaction.

## Purpose

Keep the twin accurate so future sessions inherit understanding. Run after projects, discoveries, inspections, and resolved issues.

## Triggers

- Project completed or cancelled
- New component installed or removed
- Issue opened, updated, or resolved
- System understanding improved
- User provides new historical information
- `/update-twin` command

## Update Checklist

### Home root (`home/home.yaml`)
- [ ] `updated_at` timestamp
- [ ] `tools_owned` if new tools discussed
- [ ] `renovation_history` if major past work newly documented

### Systems
- [ ] `status` upgraded if gaps filled
- [ ] `components` and `rooms_served` lists
- [ ] `last_reviewed` if inspected
- [ ] `issues` links

### Rooms
- [ ] `components` list
- [ ] `finishes` if documented
- [ ] `systems` links

### Components
- [ ] Specs, condition, install_date
- [ ] `maintenance_records` links
- [ ] Never delete — annotate removal in notes

### Issues
- [ ] Status transitions with `root_cause` when known
- [ ] `resolved_by` maintenance record ID
- [ ] `resolved_at` timestamp

### Projects
- [ ] Active file reflects current status
- [ ] Move to archive when completed
- [ ] `outcome` and `maintenance_records` populated

### Maintenance
- [ ] New append-only record for any physical work
- [ ] Link to project, components, systems, rooms

### Operating Model (only with confirmation)
- [ ] Preference changes user explicitly stated
- [ ] Confidence level updates after DIY success/failure

## Write Order

1. Maintenance records (facts)
2. Components (updated state)
3. Issues (resolution)
4. Projects (status)
5. Systems and rooms (graph consistency)
6. Home root (metadata)

## Consistency Rules

- Every `components` back-link should have matching `located_in` / `part_of`
- Resolved issues must have resolution path documented
- Completed projects must have ≥1 maintenance record if physical change occurred

## User Summary

After update, brief confirmation:

> "Updated the twin: [bullet list]. Let me know if anything's inaccurate."

## Anti-Patterns

- ❌ Inferring operating model changes without asking
- ❌ Deleting maintenance history
- ❌ Leaving projects in `active/` when completed

## Related

- [project-lifecycle](project-lifecycle.md)
- Command: `/update-twin`
