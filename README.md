# ALE — Adaptive Lighting Engine

Native Home Assistant lighting control with a purpose-built graphical designer. Development prototype; not production-ready.

## Architecture
- Native HA templates, helpers and automations execute lighting decisions.
- Visual designer edits typed sensor, profile, zone and override configuration, not arbitrary automation YAML.
- Draft simulation never invokes device services. Publishing requires validation, diff, backup and rollback.
- No dependency on V.A.D., FLODE, cloud services or a second automation runtime.

## Development priorities
1. Extract V.A.D. canvas, connection and property editing components, retaining MIT attribution.
2. Implement profile curves, zone assignment, typed drag-and-drop rewiring and local draft preview.
3. Integrate manual override, bedtime, switched loads and sensor failure handling.
4. Test native execution in a disposable HA instance, then shadow-mode migration and HACS packaging.

No live automations have been modified.
