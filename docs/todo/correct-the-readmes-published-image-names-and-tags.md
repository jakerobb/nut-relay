# Correct the README's published image names and tags

The [README](../../README.md) describes images that aren't published any more, in two places:

- [Upgrading from nut-influx-relay](../../README.md#upgrading-from-nut-influx-relay) says the image is "published as
  both `jakerobb/nut-relay` and `jakerobb/nut-influx-relay`", and the [Image](../../README.md#image) section repeats
  it. [`docker-publish.yml`](../../.github/workflows/docker-publish.yml#L58-L60) pushes only `jakerobb/nut-relay`;
  the `nut-influx-relay` tags were dropped in commit `b18836d`. Anyone following the upgrade notes and staying on
  `jakerobb/nut-influx-relay:latest` gets no updates, and nothing tells them.
- The Image section says images are tagged "`latest` and `YYYYMMDD`". The workflow's tag is
  `date -u +%Y%m%d%H%M%S` ([line 49](../../.github/workflows/docker-publish.yml#L49)), a 14-digit UTC timestamp, so
  every publish gets its own tag.

## Fix

In the upgrade notes, say the image is now only `jakerobb/nut-relay`, and that the old name has stopped getting
updates, so switch the image name when upgrading. Drop the old name from the Image section, and describe the tag as a
UTC timestamp (`YYYYMMDDHHMMSS`), one per publish.

## Check

`grep -n "nut-influx-relay" README.md` finds only the config path and the note that the old image is no longer
published, and the Image section's tag format matches `docker-publish.yml`.
