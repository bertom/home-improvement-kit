# Example: Fictional Home

Sample Digital Twin for documentation. **Not a real address.**

## home.yaml

```yaml
id: example-cottage
schema_version: "1.0.0"
name: Example Cottage
house_type: detached
year_built: 1985
square_meters: 120
stories: 2
construction: wood frame
climate_zone: temperate-maritime
occupancy: primary
onboarding_complete: true
onboarding_date: 2025-01-15
budget_philosophy: value_focused
tools_owned:
  - cordless drill
  - multimeter
  - pipe wrench
renovation_history:
  - year: 2018
    scope: Bathroom refresh
    summary: New vanity and toilet; tile unchanged
    contractor: false
notes: South-facing garden; oil-fired heating
created_at: 2025-01-15T10:00:00Z
updated_at: 2025-06-01T10:00:00Z
```

## Sample Room: kitchen

```yaml
id: kitchen
name: Kitchen
floor: 0
type: kitchen
components:
  - kitchen-range
  - kitchen-sink-faucet
systems:
  - electrical-main
  - plumbing-supply
finishes:
  walls: painted plaster
  floor: ceramic tile
  ceiling: painted plaster
```

## Sample Issue

```yaml
id: guest-bath-dripping-tap
title: Guest bathroom tap drips after shutoff
severity: low
urgency: monitor
status: open
linked_to:
  room: guest-bathroom
symptoms:
  - Drip every 10-15 seconds after use
hypothesis: Worn cartridge or high static pressure
```

See `templates/` for blank forms.
