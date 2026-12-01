# onchain-skills

Backup of the Claude skills used for onchain data analysis (forcemulti).

| Skill | Use it for |
|---|---|
| [dune-query-workflow](skills/dune-query-workflow/SKILL.md) | Writing, running and maintaining Dune (Trino SQL) queries cheaply: pruning, frozen history, `http_get` patterns, temp vs saved rule |
| [onchain-protocol-mapping](skills/onchain-protocol-mapping/SKILL.md) | Mapping a new protocol or launchpad: contracts and versions, full token universe, money flow, reference doc |
| [dex-volume-and-launch-metrics](skills/dex-volume-and-launch-metrics/SKILL.md) | DEX volume, wash filtering, VWAP, TVL, CEX vs DEX windows, incentive vs revenue ROI |

## Layout

```
skills/
  <skill-name>/
    SKILL.md   # frontmatter (name, description) + instructions
```

## Maintenance

- Each skill separates method from specifics. Sections marked "as of December 2026, verify" hold table names, thresholds and account quirks, which go stale first. Re-check them before relying on them and update the date when you do.
- This repo is a backup. Editing a file here does not change the skill saved in Claude; update the skill in Claude and copy the new version here.

Last synced: 2026-12-01
