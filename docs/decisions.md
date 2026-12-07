# Decisions

Dated decisions with the alternative rejected and why.

## 2026-09-04: The config flow keeps `async_update_reload_and_abort`

The `ha-dev-current` scanner flags the two reload sites in `config_flow.py`
because combining them with a config entry update listener becomes an error
in core 2026.12 (developer blog 2026-05-07). This integration registers no
update listener, so the flow's reloads are the only reload path and the rule
does not apply. Rejected: `async_update_and_abort`, which would leave a
changed host or credential unapplied until a manual reload.

## 2026-09-04: Comments inside the vendored `sleepiq_local` library stay

`custom_components/sleepnumber_pro/sleepiq_local/` is a localized copy of an
upstream library (`docs/FORK_PATCHES.md` lists the patches). Its comments are
left as upstream wrote them so the patch list stays the only diff; ruff and
mypy already exclude that directory for the same reason.

## 2026-12-06: Manifest categories and connectivity

`categories` is `health_wellbeing`, the category core's `sleepiq` integration
uses; its description covers sleep tracking. `connectivity` lists every way the
integration reaches the bed, as the connectivity docs ask: `cloud` for the
SleepIQ API, `bluetooth` for the MCR path through a Bluetooth adapter or proxy,
and `network` for the on-hub bridge on the LAN. Core's `sleepiq` lists only
`cloud`, because it has neither local path. Rejected: copying core's `cloud`
alone, which would hide the local paths from the Marketplace connectivity
filter.

## 2026-12-06: Brand icon ships with the integration, HACS checks brands

Since Home Assistant 2026.3 a custom integration can ship its own images in
`custom_components/<domain>/brand/`, and the HACS action's brands check accepts
a local `icon.png`. The integration now ships an original, generic icon (a bed
and a crescent moon), so the brands check runs instead of being ignored, and
the main branch runs the HACS action without ignoring any check, which the
Marketplace catalog requires. The icon uses no Sleep Number or Home Assistant
artwork: the brand guidance forbids Home Assistant branded images in custom
integrations, and the vendor's logo is not ours to ship. Feature branches still
skip the license check, because HACS reads license metadata from the default
branch. Rejected: keeping `ignore: brands`, which the catalog refuses.

## 2026-09-04: HACS brands check ignored

The integration ships no brand assets and is not listed in
`home-assistant/brands`, so the HACS action runs with that check ignored.
Listing the brand upstream would let the ignore be removed. The license check
is skipped on feature branches only, because HACS reads license metadata from
the default branch. Superseded on 2026-12-06: the integration now ships its own
icon, and only the feature-branch license skip remains (see the entry above).

## 2026-12-06: Minimum Home Assistant is 2026.12.0, tests run on pytest-homeassistant

The community `pytest-homeassistant-custom-component` harness stopped at
0.13.375, which pins core 2026.10.4, so it cannot test any later core. Core now
publishes its own harness, `pytest-homeassistant`, from
`packages/pytest-homeassistant` with the same version number as core, and each
release pins `homeassistant` to that version. The suite now runs on
`pytest-homeassistant` 2026.12.0, so core 2026.12.0 is the only version the
tests prove, and the floor follows it under the 2026-09-04 rule below. The
harness needs Python 3.14.2 or later, and CI fails unless the installed
`homeassistant` equals the pin. Rejected: keeping the community harness, which
cannot test current core, and installing both packages, which the harness
README forbids because they supply the same fixtures.

## 2026-10-08: Minimum Home Assistant is 2026.10.0, schemas use probatio

Core 2026.10 types `async_show_form(data_schema=...)` as a probatio schema, so
the voluptuous schemas failed mypy (developer blog 2026-09-30, "Probatio is our
validation engine"). The config flow now imports `probatio` directly, as core
does. The suite moved to `pytest-homeassistant-custom-component` 0.13.371,
which pins core 2026.10.0, so the floor follows it under the rule below.
Rejected: aliasing `probatio as vol`, which core's lint config bans, and
keeping voluptuous with type ignores, which hides real schema errors.

## 2026-09-04: Minimum Home Assistant is 2026.9.0

The suite runs on `pytest-homeassistant-custom-component` 0.13.363, which pins
core 2026.9.0, so that is the only version the tests prove. Rejected: keeping
the 2026.7.0 floor, which no test exercised.

## 2026-09-04: Bridge validates `/raw` inputs and never uses a shell

CodeQL flagged `bridge/sleepnumber_bridge.py` for building a shell command
from request parameters (`py/command-line-injection`, critical). The bridge
now accepts only the documented pump keys (`KNOWN_KEYS`) and an `arg` of at
most 32 characters from `[A-Za-z0-9_.:-]`, rebuilds both from those
allow-lists so no request text reaches the process, splits the command
template into an argv list, and runs it with `shell=False`. A regex check
alone left CodeQL's taint analysis unsatisfied, and the allow-list is the
honest statement of what the bridge supports. The pump protocol only ever needs
four-letter keys and short alphanumeric arguments (`docs/LOCAL_ROOT.md`), so
the allow-list costs nothing. Rejected: keeping `shell=True` and quoting the
values, because quoting is the mechanism that has failed historically and the
hub's Python 2.7 has no `shlex.quote`. `tests/test_bridge.py` pins the
contract.

## 2026-09-04: `tools/inspect_bed.py` prints biometrics only on request

CodeQL flagged the sleep-health print (`py/clear-text-logging-sensitive-data`,
high). Heart rate, respiration, and HRV are the user's own data, printed to
their own console, but the tool is also run to capture logs for bug reports
and those logs travel. The tool now fetches and prints that record only with
`--biometrics`; the default output keeps presence, sleep number, and
pressure. CodeQL still flags the opt-in print itself, so that alert is
dismissed as "won't fix" with this entry as the reason: with the flag the
user is asking to see their own data. Rejected: dismissing without the
opt-in change, because the log-sharing case is real.

