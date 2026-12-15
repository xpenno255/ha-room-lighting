# Home Assistant room lighting

This repository owns the lighting blueprints, room automations and their simulated Home Assistant tests extracted from [Echo Experience](https://github.com/xpenno255/ha-echo-experience) at commit `459123f`. The original paths and blueprint filenames are preserved.

| Controller | Rooms | Files under `automations/` |
| --- | --- | --- |
| Room Lighting v1 | Study, Studio, Hall, Landing, Utility, Garage, Bedroom 2 and Front Garden | `room_lighting.yaml` with examples in `study_lights.yaml` and `studio_lights.yaml` |
| Room Lighting v2 | Kitchen/Diner | `room_lighting_v2.yaml`, `kitchen_lights.yaml`, `kitchen_dimmer_actions.yaml` |
| Bedroom | Bedroom | `bedroom_lights.yaml` |
| Living room | Living Room | `living_room_lights_apply_mode.yaml` and `living_room_lights_vacancy_off.yaml` |

Home Assistant stores the other room-specific blueprint inputs locally. Echo Experience handles voice requests, timed holds and the display. See [lighting setup](automations/README.md) for the interface and Kitchen migration.

## Testing

Use Python 3.14 in a virtual environment.

```sh
python -m pip install -r requirements-dev.txt
python -m unittest discover -s tests -v
```

The tests use temporary Home Assistant instances and simulated services. No device credentials are needed.

## Deploying an automation change

1. Run the tests, review the diff and push the tested commit. Save a backup of the affected Home Assistant files and record the previous revision.
2. Update changed blueprints under `blueprints/automation/xpenno255/`. For a room automation, update the existing entry and preserve its ID and local inputs. The dimmer file contains only actions. Keep both living room automations in sync.
3. Validate the Home Assistant configuration and reload affected automations while idle. A full automation reload can interrupt pending delays. Verify the kitchen trace, motion response and override state. Restore the backup and reload if verification fails.

Lighting YAML changes ship independently of Echo Experience. They require no Marketplace installation, integration version bump or Core restart.
