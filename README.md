# Node One

The Home Assistant add-on repository for **Node One**, the hardware appliance
from Reef Research Labs, LLC.

Node One reports into **Reef Trak** at reeftrak.com. The box is bought from
**ReefDock** at reefdock.com.

## What this repository is

Metadata, and nothing else. A few lines of YAML that tell a Home Assistant box
what versions exist and where to download them from.

**There is no source code here and there never will be.** The add-on ships as
a prebuilt container image. A box pulls the finished thing; it does not build
it, and it does not need to see how it was made.

## What this repository is for

It is the update channel. When a Node One owner is told there is an update,
this is what their box checked.

Bumping `version` in `reeftrak_appliance/config.yaml` is what makes an update
appear on every unit in the field. That is the release lever, and it should be
pulled deliberately.

## Adding it to a box

Settings, Add-ons, Add-on store, the three dot menu, Repositories, then:

    https://github.com/REEF-RESEARCH-LABS/node-addons

Shipping units have it already. This is here for development boxes and for
anyone rebuilding one.

## Support

Support codes shown on the front panel resolve at `reeftrak.com/e/<code>`.
Quote the code, not the symptom; it is the thing a support conversation is
about.

Issues here are not monitored. Support goes through Reef Trak.

---

Copyright Reef Research Labs, LLC. All rights reserved.
