# Upgrading

[← README](../README.md)

Three jumps change what an installation sees, each paid once:

- **0.8.x → 0.9.0**: every entity id changes — first section.
- **0.9.0b17**: every entity id changes once more, to an identity a rename
  cannot touch.
- **0.9.x → 0.10**: the gas sensor becomes a switch, a write counts as done
  only once the device publishes it, and Home Assistant 2026.11 is required —
  last three sections.

## 0.8.x → 0.9.0: every entity id changes

The 0.9.0 betas put each entity on the bus device that reports it, so its unique
id now carries a device address. **There is no migration.** These consequences
were measured on the upgrade, not predicted:

- Old entities stay in the registry as `unavailable` until you delete them from
  the device page. History does not carry over.
- Automations, scripts and dashboards that name an entity have to be pointed at
  the new one.
- An entity that ships disabled and that you enabled by hand comes back
  disabled, and the choice cannot be recovered from the old entry. The nine
  that ship disabled: internal temperature, logic supply, supply voltage,
  temperature source, gas bottle remaining (raw), panel idle, power mode,
  climate state, fault reset window.
- Where an old entity still holds the name a new one wants, the new one keeps a
  `_2` suffix — even after the old one is deleted.

Tidiest route: **delete the config entry and set the integration up again from
scratch** (panel into add-device mode, pair once). No stale entities, no `_2`
names, nothing to clean up by hand. It is **not necessary** — updating in place
works — it trades the cleanup for one re-pairing.

No migration is possible: a unique id that meant "this parameter, somewhere on
this panel" cannot be mapped onto one that means "this parameter, on this
device" without guessing which device. And the integration is still in
development. Why the shape changed: [the bus model](bus.md).

A vehicle that had the electric select or the diesel switch before they became
conditional is the same case. The integration never removes entities itself: a
parameter not reported *yet* is not hardware that does not exist.

## 0.9.0b17: every entity id changes once more

A unique id used to end in the entity's translation key — the thing that names
it. So a name that turned out to be wrong could not be corrected without
orphaning the entity, and "Flame" stayed on a Combi that was heating with its
electric element (#27). Identity is now the device, the topic, the parameter
and the platform: nothing a rename touches.

Paid once, and it is the same cleanup as the 0.8.x upgrade above — old entities
unavailable until deleted, `_2` suffixes where an old id is still held, names in
automations to repoint. **Upgrading from 0.8.x, this costs nothing extra:** both
renames land in the same step. There is no migration, for the same reason as
above and one more: a prerelease is where an id scheme gets fixed, not carried.

Renamed with it, since they were the point: **Flame** → **Heating**, **Flame
status** → **Heating status** (de: **Heizung**, **Heizstatus**). The states
they report — `off` / `running` / `idle` — are unchanged, so an automation
matching on those keeps matching.

Earlier break, 0.7.1b4: the water select's options went from `40 °C / 60 °C /
70 °C` to `Eco (40 °C) / Comfort (60 °C) / Hot (70 °C)`. A script calling
`select.select_option` with an old string has to be updated; the values on the
wire are unchanged.

## 0.10: the gas sensor becomes a switch

From v0.7.1b3 to the 0.9.x line, `EnergySrc.GasLevel` was a read-only
`binary_sensor`. It is a `switch` now (#16): the panel itself offers gas on and
off on its energy screen, and without it a gas/electric Combi could not be run
on electricity alone from Home Assistant.

Only a heater that burns gas ever had the entity, so nobody else is touched.
For them there is no migration, for the same reason as above — the platform is
part of the unique id, so `…_binary_sensor` and `…_switch` are two entities:

- The new one is `switch.<heater>_gas`. The old `binary_sensor.<heater>_gas`
  stays in the registry as `unavailable` until you delete it from the device
  page.
- **Anything still reading the old entity keeps working, on a stale value.** A
  template does not fail over to the new switch; it keeps answering with the
  old entity's last state. On one installation a "which source is heating"
  template went on reporting *electric only* while the burner was running.
  Repoint automations, scripts and templates, then delete the old entity.

What the switch does: it writes the permission and its state is whatever the
appliance reports. The appliance keeps the setting while another source is
available, and switches gas back on by itself when the last source is removed
under a standing demand for heat — [the bus model](bus.md).

## 0.10: a write counts as done only once the device publishes it

Until 0.9.x a write was reported as successful when the panel acknowledged the
frame. That acknowledgement is returned for every well-formed frame, including
one the panel has not acted on, so a setpoint could "succeed" and never move.

In the 0.10 line a write is confirmed by the device that owns the parameter
publishing the new value. One the panel has not applied within 5 s still
returns without an error, is logged once as `is not published yet`, and is
counted in `writes_unconfirmed` in the diagnostics download. The entity
follows when the value arrives — the panel has been measured applying such
writes seconds to about 13 minutes later: [known limitations](limitations.md).

So a warning of that shape in the log is new in 0.10; the delay it reports was
always there.

## 0.10 needs Home Assistant 2026.11

`hacs.json` moved from 2024.12.0 to 2026.11.0, and the code that supported
older releases went with it. On Home Assistant 2026.10 or older, HACS treats
the 0.10 line as incompatible and offers no update: stay on 0.9.x.
