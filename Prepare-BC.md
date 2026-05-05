
## `Boundary-Conditions.md`

```markdown
# Boundary Conditions

Boundary conditions are defined in `bc.dat`.

## Main boundary types

- `land`
- `slip`
- `flow`
- `interior`
- `section`
- `open`
- `bubbler`

## Common uses

| Type | Use |
|---|---|
| `flow` | Inflows and outflows |
| `open` | Open water boundary |
| `section` | Environmental forcing regions |
| `bubbler` | Bubble plume destratification |
| `slip` | Free-slip wall boundary |
| `land` | No-slip land boundary |

## Example

```text
107 flow_xp river_inflow
3:10 4:5 10:14