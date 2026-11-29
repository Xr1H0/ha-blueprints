# Cover Control Automation (CCA) — Xr1h0 fork

This is a fork of [Cover Control Automation](https://github.com/hvorragend/ha-blueprints) by Carsten Volmer (**hvorragend**). It's the same blueprint, plus:

- ✨ **Ventilation controlled by KNX** (opt-in). For KNX shutter actuators that handle window safety themselves: opening the window raises the shutter, closing it restores the previous position. Without this option, CCA reads those actuator moves as manual control, and a morning race can leave the shutter closed for the day. Upstream declined it as too specific for the main blueprint ([PR #725](https://github.com/hvorragend/ha-blueprints/pull/725)), so it is maintained here.
- 🐛 **Manual counter-moves inside the drive window** are recognized as Manual Override ([PR #737](https://github.com/hvorragend/ha-blueprints/pull/737), carried here until upstream decides).
- 🔧 Fixes for every point raised in the upstream review. Details are in the [fork changelog](../docs/CHANGELOG_FORK.md).

Without the KNX option, the blueprint behaves like upstream. For everything else, use the upstream [handbook](https://hvorragend.github.io/ha-blueprints/handbook/) and [FAQ](https://hvorragend.github.io/ha-blueprints/FAQ). The KNX option is described in [docs/handbook/contacts.md](../docs/handbook/contacts.md).

## Install

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FXr1H0%2Fha-blueprints%2Fblob%2FXr1h0%2Fblueprints%2Fautomation%2Fcover_control_automation.yaml)

Or paste this URL under *Settings → Automations & Scenes → Blueprints → Import blueprint*:

```
https://github.com/Xr1H0/ha-blueprints/blob/Xr1h0/blueprints/automation/cover_control_automation.yaml
```

**KNX mode:** in *Ventilation Configuration*, keep **Ventilation Mode** enabled and tick **Ventilation controlled by KNX**. Keep the actuator's own window safety enabled. The status helper (`input_text`) needs a maximum length of at least 250; the usual 254 or 255 works.

## Updates

- **Automatic:** install [Blueprints Updater](https://github.com/luuquangvu/blueprints-updater) from the Home Assistant Marketplace. It shows an update entity whenever this branch changes, can back up the old file and checks dependent automations before applying.
- **Manual:** *Settings → Automations & Scenes → Blueprints → ⋮ → Re-import blueprint*.

## How the fork stays current

Every Monday a GitHub Action merges upstream `main` into `Xr1h0` and runs the full test suite. It pushes only if the merge is clean and all tests pass; otherwise it opens an issue. The branch is never force-pushed.

## Support

Report problems with the fork's own features (KNX ventilation, counter-move detection) [in this repository](https://github.com/Xr1H0/ha-blueprints/issues), not upstream. Everything else is upstream's work; please support the original author.

## License

Same as upstream: [CC BY-NC 4.0](../LICENSE), © 2024 Carsten Volmer. Modified by Xr1H0; the changes are listed in the [fork changelog](../docs/CHANGELOG_FORK.md).
