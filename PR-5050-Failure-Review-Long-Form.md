# PR 5050 failure review long form

## Summary

This note captures the working analysis for the latest PR [#5050](https://github.com/NOAA-EMC/global-workflow/pull/5050) failures seen in the PR feed on Gaeac6.

Current working hypothesis: the latest failures are dominated by a false-positive path in the new `ush/check_land_input_fields.py` checker, specifically in `check_soil_moisture()`, rather than by widespread bad restart data.

## Short conclusion

- All latest failed cases reviewed collapsed to the same abort signature.
- The common abort occurs in `check_soil_moisture()`.
- The thrown message is internally inconsistent: `ValueError: Tile 1: invalid soil_type values: []`.
- Direct read-only inspection of representative tile-1 `stype` fields did not show invalid soil-type values.
- Because the checker is enabled by default in forecast post-processing, a checker-side false positive would fan out broadly across workflows.

## Common failure signature

Observed repeatedly in the latest failed cases:

1. forecast reaches `ush/forecast_postdet.sh`
2. `check_land_input_fields.py` is invoked
3. run aborts from `check_soil_moisture()` with:

`ValueError: Tile 1: invalid soil_type values: []`

This same signature was seen across the latest reviewed failures.

## Latest failed cases reviewed

- `C48_ATM`
- `C48_S2SW`
- `C48mx500_3DVarAOWCDA`
- `C96_atm3DVar`
- `C48_gsienkf_atmDA`
- `C48_ufsenkf_atmDA`
- `C96C48_hybatmsoilDA`
- `C96C48_hybatmDA`
- `C48mx500_hybAOWCDA`
- `C96C48mx500_S2SW_cyc_gfs`
- `C96C48_hybatmsnowDA`

## Why the current evidence points to the checker

### 1. Same failure across many workflows

The latest failed cases in the PR feed all showed the same abort path and same exception text. That is much more consistent with a newly introduced shared validation path than with unrelated case-specific restart corruption.

### 2. The exception text is self-contradictory

The thrown message says:

`ValueError: Tile 1: invalid soil_type values: []`

If the invalid value set is empty, then the data payload reported by the checker does not support the branch that raised the exception. That inconsistency is the strongest clue that the validation logic is misfiring.

### 3. Sampled tile-1 restart inspection did not show invalid `stype`

Representative sampled failures were inspected read-only on disk. In the sampled tile-1 `sfc_data.tile1.nc` files, `stype` values were within normal ranges and did not show obvious invalid values.

Representative observations from sampled failures:

- `C48_ATM` tile1 `stype` unique values: `0..12`, invalid count `0`
- `C48_gsienkf_atmDA` tile1 `stype` unique values: `0..12`, invalid count `0`
- `C96C48_hybatmsoilDA` tile1 `stype` unique values: `0..12` plus `4`, invalid count `0`

### 4. Failing branch location

The reviewed code path in `ush/check_land_input_fields.py` is:

- convert `soil_type`
- compute `invalid_soil_type = (soil_type < 0) | (soil_type > len(porosity_table))`
- if any invalid values exist, raise with `np.unique(soil_type[invalid_soil_type])`

The logged output indicates the raise branch is taken while the reported invalid-value set is empty.

## Important secondary observation

When the checker was rerun read-only against sampled case inputs in the current environment, it produced real soil-moisture exceedance warnings in some later tiles, but those did not explain the logged hard-failure signature from the PR-feed logs.

That means:

- the checker may still be detecting physically questionable `smc > maxsmc` values in some cases
- but the latest PR-feed hard aborts are better explained by the inconsistent tile-1 soil-type exception than by the soil-moisture warning counts

## Code locations tied to the regression

- `ush/check_land_input_fields.py`
- `ush/forecast_postdet.sh`
- `dev/parm/config/gfs/yaml/defaults.yaml`
- `dev/parm/config/gfs/config.fcst.j2`

## Operational interpretation

This change increased blast radius by enabling the new checker by default in forecast post-processing. That is not automatically an EE2 violation, but it is operationally important because any checker-side false positive can fan out into many workflows immediately.

## EE2-related note noticed during review

No clear EE2 blocker was identified as the root cause of the latest failures. The main issue observed was correctness and rollout risk in the new default-enabled checker path.

## Recommended next step

Before merge, the leanest corrective path would be to harden or temporarily gate the soil-type validation branch in `check_soil_moisture()` until the false-positive condition is reproduced cleanly and resolved.

## PR and evidence attribution

### PR context

- PR: [NOAA-EMC/global-workflow#5050](https://github.com/NOAA-EMC/global-workflow/pull/5050)
- title: `(develop) Add sfc_data ICS checks to global-workflow`
- author: `jiaruidong2017`

### CI bot log references from the PR feed

- `C48_ATM`: https://gist.github.com/emcbot/a619ee6ca0ec34cabfd38f85bb79aa2c
- `C48_S2SW`: https://gist.github.com/emcbot/031ffe2123e801ec282227a6331efa83
- `C48mx500_3DVarAOWCDA`: https://gist.github.com/emcbot/ac6752cafafd725fb733247024608ba1
- `C96_atm3DVar`: https://gist.github.com/emcbot/a1a9dd529e2634f9266c1a3b9a79aae8
- `C48_gsienkf_atmDA` mem001: https://gist.github.com/emcbot/7a3b80d8a8be2ffdb2f31c82fbcd613e
- `C48_gsienkf_atmDA` mem002: https://gist.github.com/emcbot/b0c363ba5b27ca1f7dc5bc090a4eeb91
- `C48_ufsenkf_atmDA` mem001: https://gist.github.com/emcbot/243a63528d2f4250f5639b9eb2c9a7e3
- `C48_ufsenkf_atmDA` mem002: https://gist.github.com/emcbot/cbde47c277319110f779d12f711d8202
- `C96C48_hybatmsoilDA` mem001: https://gist.github.com/emcbot/d1d7028d3ab3daebfe3ee723baa97e4c
- `C96C48_hybatmsoilDA` mem002: https://gist.github.com/emcbot/0e86b7e1813400f0ddaa8be2c27649c3
- `C96C48_hybatmsoilDA` seg0: https://gist.github.com/emcbot/1cdc77e9cc6b5bf14b6e44d468d4be5c
- `C96C48_hybatmDA` mem001: https://gist.github.com/emcbot/0bd1c155d18b973fa6add11681b5ddc3
- `C96C48_hybatmDA` mem002: https://gist.github.com/emcbot/0251c48744d8f0dad4786b02addb346a
- `C96C48_hybatmDA` seg0: https://gist.github.com/emcbot/666f00a8d0c58d91822abee17fc2fa4e
- `C48mx500_hybAOWCDA` mem001: https://gist.github.com/emcbot/d130c46aa6213b724376130135531eb1
- `C48mx500_hybAOWCDA` mem002: https://gist.github.com/emcbot/f55716a4d701e481a8746772794ed62e
- `C48mx500_hybAOWCDA` seg0: https://gist.github.com/emcbot/6ce2be9a5981bbcb8f14e72521ec5e23
- `C96C48mx500_S2SW_cyc_gfs` mem001: https://gist.github.com/emcbot/1c011a35cbee99573ebf0f41c6272f14
- `C96C48mx500_S2SW_cyc_gfs` mem002: https://gist.github.com/emcbot/f63150ac93b203f860c5fd261aafc956
- `C96C48mx500_S2SW_cyc_gfs` seg0: https://gist.github.com/emcbot/0348e2aa8f90c38429e44f18a277600f
- `C96C48_hybatmsnowDA` mem001: https://gist.github.com/emcbot/fe9768d69a730699d11843bcdaa7f487
- `C96C48_hybatmsnowDA` mem002: https://gist.github.com/emcbot/cb597dd3526b2249e6655b5158f7cf00
- `C96C48_hybatmsnowDA` seg0: https://gist.github.com/emcbot/919d0c73479c65d0f4a8660e9c17c3e6

### Analyst attribution

Prepared for internal review by OCA (GPT-5.4), based on:

- PR metadata from GitHub
- CI bot failure comments and linked gist logs
- read-only inspection of the corresponding case directories on disk
- read-only inspection of representative `sfc_data.tile1.nc` restart inputs
- supporting MCP-based PR and error-log triage

## MCP tool call assessment

| Tool call | Purpose in this review | Usefulness | Comments |
| --- | --- | --- | --- |
| `get_pull_requests()` | Confirm PR metadata, status, labels, and scope | High | Fast way to anchor the review on the correct PR and confirm it was the active failed item in the feed. |
| `extract_ci_error_signal()` | Distill CI log failures into a compact signature | Medium | Helpful once log text was provided inline. Direct file-path mode did not resolve these CI log locations in this session. |
| `find_callers_callees()` | Understand relationships around `check_soil_moisture()` | Low | Limited value for this external CI checkout; did not return useful caller context for the failing path. |
| `trace_full_execution_chain()` | Follow execution from `forecast_postdet.sh` into the checker | Low | Did not expand meaningfully beyond the shell entrypoint in this environment. |
| `describe_component()` | Get component context for the new checker file | Low | Not effective for the CI checkout because the file was outside the indexed standard locations. |

### Assessment summary

The most useful MCP capabilities for this review were PR metadata lookup and error-log distillation. The least useful were code-graph helpers against the out-of-tree CI checkout, where indexing and path resolution were limited. For this kind of PR triage, MCP worked best as a fast metadata and log-analysis layer, while the decisive evidence still came from direct read-only inspection of the case directories and restart inputs on disk.