<!-- markdownlint-disable MD033 MD012 -->

# Quest Packs — versioned public sample and release catalog for ZQM Labs quests

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Labs — Z's Quests & Mischief</strong><br>
  <a href="https://zqmlabs.com">zqmlabs.com</a> •
  <a href="https://github.com/ZQM-Labs">GitHub</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

A versioned **quest-pack catalog for ZQM Labs location-based scavenger-hunt games**, including playable sample content and release editions. Packs define the stops, puzzles, hints, and story variants consumed by the ZQM Labs quest player; the public sample demonstrates the format, while private paid-edition answer keys and print sets are not stored here. Use this repository to explore, validate, and version game content—not as evidence that every edition is currently bookable.

## Purpose and scope

The public catalog of ZQM Labs quest-pack samples, edition documentation, and release artifacts. It is a content catalog, not proof that every edition is bookable or field-ready.

## Status

**Status:** Active, public. Edition catalog and distribution point for ZQM Labs quest packs.

**What this repository is:** The versioned catalog of quest-pack editions (`editions/`), the free 6-stop sample quest *Wisp's Warm-Up* (`sample-quest/`), and the example configuration for the quest-authoring generator.

**What it contributes:** This is where editions ship: each edition is published as a GitHub Release from this repo, and the sample quest is the public, playable demonstration of the pack format. Paid-edition answer keys and print sets are delivered privately and are never stored here. The pack format, validator, and generator live in quest-authoring, which this repo's documentation cross-references.

## Quickstart

- **Play without venue setup:** visit the [Wisp's Lost Lanterns browser demo](https://zqmlabs.com/games/hunt-for-wisps/play/?demo=1) after confirming the current deployment. It is a **separate built-in demo**, not the JSON sample below.
- **Learn the six-stop pack format:** follow the [free Wisp's Warm-Up sample guide](sample-quest/README.md) to inspect and validate its public JSON.
- **Host your own authorized route:** start with the [first quest tutorial](https://github.com/ZQM-Labs/quest-authoring/blob/main/guide/write-your-first-quest.md), then venue permissions, player compatibility and playtests. A sample URL or JSON file does not create a ready-made host event.

### Installation

Clone the repository — the packs are plain JSON and need no build step.
PyYAML is used by the authoring generator; the pack JSON itself requires no runtime package installation:

```bash
git clone https://github.com/ZQM-Labs/quest-packs.git
cd quest-packs
pip install -r requirements.txt
```


### Usage

Pick an edition from [The editions](#the-editions), generate or download
its pack, and load it into the quest player to run a game. The free
sample quest is the quickest way to see the pack format in action.
undefined

## Future host-oriented formats (concepts only)

The [evergreen six-stop quest concepts](docs/evergreen-civic-quest-concepts.md) outline civic heritage, neighborhood, workplace and supervised education story patterns. They are **not released packs, validated local routes, or currently orderable white-label products**. Any new edition must pass the existing pack validator, target player acceptance, lawful route review, playtests, and separate commercial release gates.

## What lives here

| Path | What it is |
|---|---|
| `sample-quest/` | **Free sample edition** — a 6-stop mini quest. |
| `sample-quest/example-quest.yaml` | Example YAML config for the quest pack generator. |
| `editions/` | The edition catalog — one folder per edition. |

## Generate your own quest pack

Use the [quest pack generator](https://github.com/ZQM-Labs/quest-authoring/blob/main/validator/gen_quest_pack.py) from the quest-authoring repo:

```bash
# Clone quest-authoring
git clone https://github.com/ZQM-Labs/quest-authoring.git
cd quest-authoring

# Generate from the example config
python validator/gen_quest_pack.py /path/to/example-quest.yaml
# Output: dist/<pack-slug>/index.html + manifest.json
```

## How editions ship

Each edition is published as a **GitHub Release** from this repo.
The release notes describe what's inside; the sample quest's full
pack JSON ships publicly. Full paid-edition kits (answer keys,
print-ready sign sets) are delivered privately to organizers — this
repo carries the catalog and the free sample, never the paid answer
keys.

## The editions

| Edition | Window | Status |
|---|---|---|
| *Wisp's Lost Lanterns* (Halloween) | Oct 30–Nov 1, 2026 | Pilot |
| *Sample: Wisp's Warm-Up* | Anytime | **Free** — `sample-quest/` |

New here? The free sample documents six puzzle stops for **local adaptation**.
Its published coordinates and example objects are not a verified route
in every neighborhood. For immediate play, use the separate browser demo
subject to current deployment verification.

## Pack format and validation boundary

Quest packs are JSON validated by the player (`validatePack`). The format
specification, authoring guide, Python validator, and HTML-preview generator
live in [ZQM-Labs/quest-authoring](https://github.com/ZQM-Labs/quest-authoring).

The pack CI workflow currently checks out the authoring validator at the
immutable revision
[`feca0db4d999510d022b23655bdc524d8ceee70d`](https://github.com/ZQM-Labs/quest-authoring/commit/feca0db4d999510d022b23655bdc524d8ceee70d),
rather than tracking the latest `main`. This preserves a reviewed validator
snapshot, but it means the pack workflow does **not** automatically exercise
newer authoring-CLI preflight behavior. In particular, the current
quest-authoring `main` rejects duplicate JSON keys, non-standard
`NaN`/`Infinity` values, malformed UTF-8, and files over 4 MiB before
schema validation; those strict-source checks are not present in the pinned
CI revision. Do not treat the pinned pack CI result as evidence that those
newer checks ran. Runtime acceptance still requires loading the exact artifact
in the target player version and completing the release checks above.

At present, `editions/` contains edition documentation but no committed
edition JSON artifacts; the workflow explicitly reports that state and
validates edition JSON files when they are added.

## Running a game

Organizers: the [Lab Assistant's
toolkit](https://github.com/ZQM-Labs/organizer-toolkit) has setup
checklists, print specs, and day-of troubleshooting.

## Community contribution workflow

The long-term direction is a shared Halloween game world shaped by the
communities that play it. Contributions should be reviewable, tested, and
credited with permission—not published automatically.

1. **Propose an idea.** Open an issue describing the intended audience, venue,
   story theme, and any local context.
2. **Build from the public format.** Follow the [quest-authoring
   specification](https://github.com/ZQM-Labs/quest-authoring) and validate
   the pack before submitting it.
3. **Check safety and inclusion.** Avoid stereotypes, unsafe routes, private
   locations without permission, and puzzles that require unnecessary personal
   data. Document any venue or language assumptions.
4. **Playtest.** Use the [playtest
   protocol](https://github.com/ZQM-Labs/playtests); record reproducible
   findings and remove personal information.
5. **Review and release.** Maintainers review content, validation results,
   rights to submitted assets, and any operational requirements before merging
   or releasing a pack.

Public sample packs and release metadata belong here. Private paid-edition
answer keys and customer materials must not be added to public commits. A
community proposal is not a promise that the edition is supported or
scheduled.

## More from ZQM Labs

- [organizer-toolkit][otk] — setup checklists, print specs, FAQ
- [quest-authoring][qa] — quest-pack spec, guide, validator, generator
- [playtests][pt] — playtest protocol and results
- [zqmlabs-site][site] — the public website

[otk]: https://github.com/ZQM-Labs/organizer-toolkit
[qa]: https://github.com/ZQM-Labs/quest-authoring
[pt]: https://github.com/ZQM-Labs/playtests
[site]: https://github.com/ZQM-Labs/zqmlabs-site

Questions? <zqmcomputing@gmail.com> · <https://zqmlabs.com>

*Play more. Plan less.*

<!-- ZQM-FOOTER-START -->
<!-- markdownlint-disable MD033 -->
---

<p align="center">
  <em>Play more. Plan less.</em><br>
  <a href="https://zqmlabs.com">zqmlabs.com</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a> •
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-FOOTER-END -->

## Release artifact contract

A GitHub Release is the versioned distribution record for an edition. Before publishing or updating a release, verify and record:

- The release tag points to the reviewed commit and the attached/public JSON is the exact tested artifact.
- The pack passes the [quest-authoring validator](https://github.com/ZQM-Labs/quest-authoring) and loads in the target [player](https://github.com/ZQM-Labs/quest-player) version.
- Release notes identify the edition, pack schema/version where applicable, intended play window, known limitations, and any required player version.
- The organizer-facing instructions match the released pack and print assets.
- The [playtest record](https://github.com/ZQM-Labs/playtests) identifies the same pack and player versions.
- Public artifacts contain no paid answer keys, private customer materials, credentials, participant data, or assets without documented rights.

Do not overwrite or silently replace a published release artifact. For a material correction, publish a new version and explain the compatibility or safety impact in the release notes.

## Current availability and checkout status

The edition table is a catalog/status summary, not proof that a date-specific event ran or that customers can place orders. Wisp's Lost Lanterns release, field-readiness, and checkout status must be confirmed from dated release and test evidence before public pages describe it as available.

For Wisp's Lost Lanterns, verify the exact GitHub Release/tag, tested pack artifact, compatible player version, playtest/field-validation record, and organizer materials. Separately verify the end-to-end checkout/payment/confirmation/fulfillment path. Keep these as separate gates: a published pack is not proof of working checkout, and working checkout is not proof of field approval. Until evidence is linked, label unresolved states **unverified** rather than assuming the scheduled window or the existing "Pilot" label proves completion.

## Validation

GitHub Actions runs separate content and documentation checks on the
repository's self-hosted Linux runner:

```bash
# Python documentation and relative-link checks
python scripts/check_docs.py

# Node content tests (package.json uses Node's built-in test runner)
npm test

# Validate the public sample using the current authoring repository
git clone https://github.com/ZQM-Labs/quest-authoring.git
python quest-authoring/validator/validate_pack.py sample-quest/wisp-sample.json
```

The pack workflow's immutable validator pin is documented under
[Pack format and validation boundary](#pack-format-and-validation-boundary).
The Python tooling dependency is PyYAML, used by the authoring generator;
the pack JSON itself requires no build step.

## Coordinate reference systems and spatial semantics

Quest-pack JSON can include checkpoint coordinates, but the published sample's example coordinates and objects are explicitly not a verified route in every neighborhood. A pack passing structural validation does not establish coordinate accuracy, lawful access, venue permission, safe placement, accessibility, or current route conditions. Preserve coordinate field semantics and axis order from the SPEC; document source, CRS, units, and transformations for any real route. Review every real checkpoint on site before an event.

## Data provenance and licensing

This repository contains the free six-stop Wisp's Warm-Up sample and edition documentation. Paid-edition answer keys and print sets are delivered privately and must not be stored here. The Wisp's Lost Lanterns browser demo is separate from the editable JSON sample. Future public packs must identify asset/data provenance, license, attribution, and any location/privacy constraints; do not publish private access codes or answers. Repository code and public sample are MIT-licensed; third-party story/art/map assets retain their own terms.

## Performance and operational limits

The catalog and sample do not establish that every edition is currently orderable or bookable. The README records that `editions/` currently contains documentation but no committed edition JSON artifacts; preserve that boundary until release artifacts are actually added. A valid pack does not prove player performance, offline behavior, or field usability; those require the target player build and device/venue playtests.

## Security

Keep paid answer keys, active access codes, private print sets, and participant data out of public releases and commits. Treat QR/access codes as bearer material and protect private kit artifacts. Validate the exact JSON artifact and target player compatibility before release; a validator pass or pinned CI run alone is not release approval. Verify venue permissions, route safety, and privacy before publishing any real-world coordinates.

## Relationships

- **Format authority:** [quest-authoring](https://github.com/ZQM-Labs/quest-authoring) defines SPEC v1, the Python validator, and generator. The pack workflow pins an immutable validator revision, so it may not include newer authoring preflight behavior.
- **Runtime:** [quest-player](https://github.com/ZQM-Labs/quest-player) has its own runtime parser; authoring/pack CI acceptance is not equivalent to player acceptance.
- **Organizer delivery:** [organizer-toolkit](https://github.com/ZQM-Labs/organizer-toolkit) covers private QR-kit generation and host operations.
- **Field evidence:** [playtests](https://github.com/ZQM-Labs/playtests) stores version-specific route/device evidence.

## Maintenance

Maintained independently by ZQM Labs as the public quest-pack catalog. Keep edition status, actual release artifacts, checkout availability, and field-readiness separate. Recheck the pinned authoring-validator commit when changing the CI workflow; update the pin only after compatibility review. Preserve the distinction between public sample content and private paid-edition materials.

## License

MIT — see [LICENSE](LICENSE).


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
