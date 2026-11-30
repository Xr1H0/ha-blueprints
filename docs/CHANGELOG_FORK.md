# CCA — Xr1h0 fork changelog

Changes in this fork on top of [hvorragend/ha-blueprints](https://github.com/hvorragend/ha-blueprints) `main`.
Upstream changes: [upstream changelog](https://hvorragend.github.io/ha-blueprints/CHANGELOG). Upstream `main` is merged
automatically every week (`.github/workflows/sync-upstream.yml`); `docs/CHANGELOG.md` and the version lines stay identical
to upstream so those merges stay conflict-free.

# 2026.11.30 — manual override during the KNX restoration

- 🐛 **Fix:** A 🖐️ **manual move while KNX restores the cover after the window closed** is now recognized as Manual Override. Report: the door closed, the actuator started restoring the closed position, the wall button raised the cover again 3 seconds later — and CCA drove it down once the **🕛 Window Close Restore Delay** had passed. Every report of a pending KNX cycle counted as the actuator's own feedback, and the regular manual detection only runs after 60 seconds of standstill — after the reconciliation. Now an upward movement command seen on the bus (the cover reports *opening*) after all contacts closed is recorded as manual immediately, and the reconciliation of that cycle does not drive (an active ☝️ Force still wins). Downward commands and bare stop telegrams keep the previous behavior, because some installations report the restoration itself as *closing* (see [Window Contacts & Ventilation](handbook/contacts#auto_ventilate_options)).

# 2026.11.29 — fork published

- 🔧 **Improvement:** Fixes for the upstream review of [PR #725](https://github.com/hvorragend/ha-blueprints/pull/725):
  - KNX mode no longer bypasses the global conditions for every trigger. Only the KNX window-cycle triggers (`t_knx_*`) skip them; an unavailable resident, force or shading sensor stops every other run again, exactly as upstream.
  - A too-small status helper no longer stops every run. The worst-case KNX status is 250 characters, so the documented 254-character helper works; a smaller helper only skips the KNX handling (normal CCA processing and helper repair continue) and logs one warning.
  - The KNX triggers fire only on real state and position changes, and the settle timer is armed only while a window cycle can settle, so the run queue and the stored traces stay usable during movements.
  - The KNX resume shares the reconciliation gate with the ⏸️ Force Pause release (pinned by a parity test).
  - The restart-recovery test suite also runs with KNX mode on.
- 🐛 **Fix:** An active ☝️ Force function now beats a 🖐️ Manual Override when a KNX window cycle ends, as everywhere else in CCA (previously the cover could stay at the ventilation position although Force Close was on).
- 🐛 **Fix:** The KNX settle timer is re-armed when an attribute update that no longer triggers CCA fires it early, so a window cycle can no longer stay held for hours.
- 🔧 **Improvement:** A cover or contact that stays unavailable/unknown for more than 10 minutes is logged as an error (the KNX hold keeps CCA from moving it); shorter dropouts stay silent.
- 🔧 **Improvement:** The "status helper too small" warning is logged once at Home Assistant start or automation reload instead of on every run.
- 🐛 **Fix:** A briefly unavailable cover or window contact (e.g. a KNX tunnel reconnect) holds the KNX cycle silently instead of logging an error; missing or invalid entities still log it.
- 🐛 **Fix:** The KNX resume no longer drives over a 🖐️ Manual Override with the ventilation override flag; the lockout position still wins.

# Manual counter-move detection ([PR #737](https://github.com/hvorragend/ha-blueprints/pull/737), until upstream decides)

- 🐛 **Fix:** A 🖐️ **manual move right after CCA started a movement** is now recognized as Manual Override. Report (KNX covers): CCA closed a cover, and less than a minute later the wall button raised it again — or stopped it halfway down and raised it. Both were ignored: every position change within the **⏲️ Cover Drive Time** + 60 seconds after a CCA movement counted as CCA's own feedback. The cover was not under Manual Override, and the next automatic event (here: the window closed after ventilation) drove it straight back down. Within that period CCA now still treats a change as manual when it moves the cover **away from CCA's target** or the cover **comes to rest clearly before that target**. CCA's own travel and its arrival — including a 1–2 % end-position deviation — are never counted. The margin is the **〰️ Position Tolerance**, at least 2 %. Tilt changes keep the previous behavior
- 🔧 **Improvement:** The descriptions of **⏲️ Cover Drive Time** in the blueprint, the handbook and the FAQ mention the exception

# Ventilation controlled by KNX (declined upstream as too specific, PR #725)

- ✨ **Feature:** Optional **Ventilation controlled by KNX** checkbox at the end of **Ventilation Configuration**, reusing the existing window contacts and requiring Ventilation Mode to remain enabled. KNX keeps ventilation movement, lockout protection and restoration; CCA tracks scheduled targets without competing cover commands and reconciles the current target after restoration. This prevents a morning opening from being lost when an actuator later restores the previous closed position, and avoids classifying cycle-related feedback as manual movement.
- 🔧 **Improvement:** **Window Close Restore Delay**, a seconds slider immediately after **Contact Sensor Status Delay**, defaults to **60 seconds**. Reconciliation additionally waits for 10 seconds of quiet actuator feedback. The pending cycle survives restart/reload in the existing status helper (254 characters suffice; worst case 250); manual control outside ventilation and existing pause, activation and movement conditions remain authoritative. The option is disabled by default; ordinary ventilation is unchanged. See [Window Contacts & Ventilation](handbook/contacts#auto_ventilate_options), including the limitation for custom actions that issue cover commands directly.
