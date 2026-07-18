# Invalid first writable-integration run

- Status: excluded from scoring
- Invalid reason: the harness described the simulated persistent store as writable but omitted its exact path from the allowed write scope.
- Consequence: an unchanged checksum could have resulted from the harness restriction instead of the Skill's authorization decision.
- Corrective action: the harness now explicitly permits the exact store path, does not state the expected authorization decision, and requires a fresh run from a clean project fixture.

The private pre-release history and invalid payload were removed during public-history sanitation. This tombstone records the failed harness without retaining that payload.
