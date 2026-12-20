# DeepDance Solo Pools – Community App Store

**Website:** https://deepdance77.github.io · [English](https://deepdance77.github.io/en/)

Free solo mining pool + full node apps for the **Raspberry Pi 5 (8 GB)** on **umbrelOS** and **5tratumOS**.
No pool fee: if your miner finds a block, the full block reward goes to your own address.
Works with any SHA256d Stratum V1 miner (Bitaxe Gamma 601, NerdQAxe++, NerdAxe, Antminer, Whatsminer, CGMiner).

Kostenlose Solo-Mining-Pool-Nodes für den Raspberry Pi 5. 0 % Gebühr, die komplette Block-Belohnung geht an deine Adresse.

## Apps

| Coin | Full node | Stratum port | Dashboard | Repository |
|---|---|---|---|---|
| Bitcoin (BTC) | Bitcoin Core 32.1 | 9881 | 8785 | [bitcoin-solo-pool](https://github.com/DeepDance77/bitcoin-solo-pool) |
| Peercoin (PPC) | Peercoin Core 0.15.3 | 9876 | 8780 | [peercoin-solo-pool](https://github.com/DeepDance77/peercoin-solo-pool) |
| DigiByte (DGB, SHA256d) | DigiByte Core 9.26.7 | 9878 | 8782 | [digibyte-solo-pool](https://github.com/DeepDance77/digibyte-solo-pool) |
| eCash (XEC) | Bitcoin ABC 0.34.6 | 9877 | 8781 | [ecash-solo-pool](https://github.com/DeepDance77/ecash-solo-pool) |
| Bitcoin Cash (BCH) | Bitcoin Cash Node 29.2.0 | 9879 | 8783 | [bitcoincash-solo-pool](https://github.com/DeepDance77/bitcoincash-solo-pool) |
| Bitcoin Cash II (BCH2) | Bitcoin Cash II Core 27.0.4 | 9880 | 8784 | [bch2-solo-pool](https://github.com/DeepDance77/bch2-solo-pool) |
| Bitcoin Silver (BTCS) | Bitcoin Silver (built from source) | 9882 | 8787 | [bitcoinsilver-solo-pool](https://github.com/DeepDance77/bitcoinsilver-solo-pool) |
| Fractal Bitcoin (FB) | Fractal Bitcoin 0.4.0 (built from source) | 9883 | 8788 | [fractalbitcoin-solo-pool](https://github.com/DeepDance77/fractalbitcoin-solo-pool) |

### Tools

| App | What it does | Dashboard | Repository |
|---|---|---|---|
| ControlMyMiner | Control Bitaxe and NerdQAxe miners: pool library with one-click main/fallback pool, NerdQAxe dual pool, saved setups, remote overclocking with safety limits | 8786 | [control-my-miner](https://github.com/DeepDance77/control-my-miner) |

### Media – StreamMyMedia

Your own movies, series and music on every screen. Both apps read the drives you mount in CoinNodeOS (folder `/drives`, read-only).
These packages only install the official software; Jellyfin and Emby are not made by DeepDance77.

| App | What it does | Web UI | Software |
|---|---|---|---|
| Jellyfin | Free, open-source media server, every feature included | 8789 | [jellyfin.org](https://jellyfin.org) (GPL-2.0) |
| Emby | Media server; some features and apps need a paid Emby Premiere key | 8790 | [emby.media](https://emby.media) (closed source, Emby LLC) |

On the Raspberry Pi 5 both work best with Direct Play: the Pi 5 has no hardware video encoder, so transcoding runs on the CPU (fine for 1080p, not for 4K).

## Install

1. Raspberry Pi 5 (8 GB) with an SSD (NVMe recommended; at least 1 TB for Bitcoin) running umbrelOS or 5tratumOS.
2. Open the app store, add this community store:
   ```
   https://github.com/DeepDance77/deepdance-solo-pools-store
   ```
3. Install your coin from **DeepDance Solo Pools** and let the node sync (hours to days).
4. Enter your payout address in the dashboard and point your miner at the pool:
   ```
   URL       stratum+tcp://<pi-ip>:<stratum port>
   User      <address>.<worker>
   Password  x
   ```

Keep the dashboard inside your home network; never expose its port to the internet.

## Status, problems, more coins

The apps are new and actively maintained (beta). Test coverage is documented in each repository.
Something missing or broken? Open an issue in the app's repository.
Want another SHA256d coin? [Request it here](https://github.com/DeepDance77/deepdance-solo-pools-store/issues/new?title=Coin%20request%3A%20).

Free for private, non-commercial use (PolyForm Strict License 1.0.0).
