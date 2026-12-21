# Mob Levels

ServerMMO includes a mob-level system. Mob levels are enabled and tuned by the server configuration.

## What affects mob levels?

The default configuration describes a weighted calculation using:

- Distance from world spawn.
- Local difficulty.
- Nearby player gear score.
- World age (days elapsed).

The configuration also includes an MMO-skill contribution to gear score. This means player progression can be one input into the gear score used by the mob-level system.

## Seeing mob levels

The system has a configurable broadcast radius and refresh interval for mob-level displays. The exact presentation depends on the server's enabled configuration.

## Important

Mob-level scaling is server-configurable. The defaults are not a promise that every server uses the same maximum level, weights, or broadcast range. Follow the values and behavior on the server you are playing.
