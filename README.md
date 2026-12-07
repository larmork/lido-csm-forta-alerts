# Lido CSM Forta alerts

Monitoring bot for Lido's **Community Staking Module (CSM)**, built on the [Forta](https://forta.org) network.
I wrote the first version in 2024. The code was merged into Lido's [`alerting-forta`](https://github.com/lidofinance/alerting-forta/tree/main/csm-alerts) monorepo, where the Lido team later extended and maintained it.

This repository is a short write-up. The source code lives in the original repo (linked below).

## What it does

The bot watches CSM smart contracts on Ethereum and raises alerts with a severity level
(CRITICAL / HIGH / MEDIUM / LOW / INFO) when something important or unusual happens. For example:

- **Roles and upgrades.** Changes to admin and other privileged roles, proxy upgrades, admin changes, pause / resume.
- **CSAccounting.** Changes to bond curves and the penalty recipient, unexpected stETH approvals,
  and an invariant check that the contract holds at least as many stETH shares as the total bond it records.
- **CSFeeOracle and HashConsensus.** Oracle committee changes (members, quorum, frame config),
  lost consensus, conflicting report variants, missed processing.
- **CSFeeDistributor.** Fee shares sent anywhere other than CSAccounting, no fee distribution for too long.
- **CSModule.** Node operator events, such as EL rewards stealing penalties, target limits being set, and the deposit queue growing.

The full, up-to-date list of alerts is in the
[original README](https://github.com/lidofinance/alerting-forta/blob/main/csm-alerts/README.md).

## My contribution

| Date | Commit | What |
|------|--------|------|
| Sep 2024 | [`5d9a9f7`](https://github.com/lidofinance/alerting-forta/commit/5d9a9f77d8b5acd439a4666c3f4f904b7209d354) | Initial version: bot skeleton (block / tx / health handlers), services for CSAccounting, CSFeeOracle, HashConsensus, CSFeeDistributor and proxies, Jest snapshot tests, Holesky config |
| Sep 2024 | [#614](https://github.com/lidofinance/alerting-forta/pull/614) | CSModule alerts, roles monitoring, mainnet constants |

Earlier I also improved Lido's `reverted-tx-watcher` bot in the same repo ([#431](https://github.com/lidofinance/alerting-forta/pull/431)).

## Tech stack

TypeScript · ethers.js · Forta bot SDK · Jest (snapshot tests) · Docker

## Links

- Source code: [lidofinance/alerting-forta/csm-alerts](https://github.com/lidofinance/alerting-forta/tree/main/csm-alerts)
- CSM documentation: [docs.lido.fi](https://docs.lido.fi)
