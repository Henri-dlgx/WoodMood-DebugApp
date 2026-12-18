# Fleet alerts: plan (not built yet)

Goal: get a message on Henri's phone when any stove shows a condition that is bad,
without anyone having the Debug app open. This is an ops channel for Henri, separate
from the 6 customer notifications the stoves already send.

## Where the checks run

| Option | Good | Bad |
|---|---|---|
| **A. Fly.io push relay** (already up, already holds one `status/#` subscription per stove) | Sees every message live, seconds of delay; already sends push | One more job on a box that also serves customers; must keep state across restarts |
| B. Supabase `pg_cron` every minute over `logs` | No new server; SQL over history (trends, "silent for 10 min") | Up to a minute late; free-plan cron limits; needs an Edge Function to send |
| C. HomeServer `logger.py` (Tailscale) | Already subscribed to MQTT, full CSV history | Home internet or power down = no alerts, exactly when you need them |

**Proposal: A for the live rules, plus one small B job as the watchdog** (B checks that
every stove that was burning has rows in the last 10 min, so a dead relay or a dead
EMQX rule is caught too). Send with **ntfy** to a private topic (the stoves already use
ntfy, so the phone app is there). Every alert fired is also written to a Supabase
`alerts` table, so the Debug app Fleet tab can list open alerts.

## How a rule behaves

Each rule, per stove: a condition, a **for** time (must hold this long before it fires,
so one bad sample never pages), a **clear** condition (hysteresis, so it does not
flap), and a **repeat** time (remind if still bad). States: OK → pending → firing →
resolved. A message goes out on *firing* and on *resolved*. Bench stoves
are muted by default; any stove can be muted for N hours.

## Conditions

Thresholds marked **?** need Henri's numbers.

### Probe / sensors
| Rule | Condition | For | Level |
|---|---|---|---|
| Impossible fire reading | `stove_temp` outside −50…1100 °C (e.g. 2147483647, a failed read) | 3 samples in 5 min | High |
| Fire reads 0 | `stove_temp` ≤ 5 °C while `system_state` is `auto` or `startup` | 2 min | High |
| Probe frozen | same exact `stove_temp` for every sample while `auto` (a real fire always moves by 0.25 °C) | 20 min | Medium |
| Impossible jump | more than 150 °C change between samples ≤ 30 s apart, 3 times in 10 min (the 511 °C plateau and single-bit garbage seen on a failing probe in Dec 2026) | — | Medium |
| Probe fault flag | firmware `tc` fault flag set (build 103 and later) | 1 min | High |
| Electronics hot | `chip_temp` above 85 °C **?** | 5 min | Medium |
| Room sensor lost | `room_temp_ok` false while `auto` | 30 min | Low |

### Fire and feeding (where "blockage" shows up)
| Rule | Condition | For | Level |
|---|---|---|---|
| Fault | `system_state` = `fault` (message includes `fault_msg`, side) | at once | High |
| Mechanism stuck | `seq` not idle for longer than a whole insertion takes (**?** ~3 min) — jam, blockage, or the latched motor-busy freeze | — | High |
| Log did not land | after an insertion (`last_insert_ago_sec` resets), fire does not rise at least 20 °C **?** within 15 min while logs are left — log stuck in the chute or trapdoor (the Nov 2026 right-side non-delivery case) | — | High |
| Fire went out | dead-fire diag code, or fire under 180 °C in `auto` | at once | Medium |
| Too hot | `stove_temp` above **?** °C | 2 min | High |
| Warm-up failed | in `startup` and fire never reached 70 °C | 45 min **?** | Medium |
| Door left open | main door open (diag 2) while `auto` | 10 min | Medium |
| Out of logs | `log_l + log_r` = 0 while `auto` | 15 min | Low (customer is told already) |
| Stuck reason | the same warn/crit diag code | 30 min | Low |

### Stove health
| Rule | Condition | For | Level |
|---|---|---|---|
| Stove silent while burning | no `status/full` for 10 min and the last one said `auto`/`startup` | — | High |
| Stove silent | same, last state standby | 6 h | Low |
| Reboot loop | `uptime` reset 3 times in 30 min, or a new `status/crash` sequence | — | High |
| Memory running out | `heap_min` under 20 kB **?**, or falling every hour for 6 h | — | Medium |
| Firmware went back | `status/firmware` version older than the previous one (OTA rollback) | — | Medium |

## Message format

`<serial> · HIGH · Impossible fire reading — 2147483647 °C, 4 times since 11:02. Stove in auto at 245 °C before. Open: <debug app link>`

Resolved: `<serial> · resolved · Impossible fire reading (lasted 18 min)`.

## What would make the rules better (firmware)

- A probe-fault flag on every `status/full` (`tc`, build 103, not yet flashed fleet-wide).
- An insertion result per insertion (log reached the fire or not), not only `last_insert_*`.
- The time the current `seq` step started, so "stuck" does not have to be inferred.
- `status/online` with a last will, so "silent" is known from the broker within a minute.

## Questions for Henri before building

1. Numbers marked **?** (top fire temperature, electronics temperature, insertion time, heap floor).
2. ntfy on the phone, or push to the Debug app as a PWA?
3. Which stoves page at night, and which only in the daytime.
