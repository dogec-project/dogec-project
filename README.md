![DogeCash Wallet official DOGEC desktop wallet](assets/dogecash-wallet-staking-proof-of-stake-desktop-profile-banner.png)

# DogeCash Wallet

The official DogeCash desktop wallet, releases and guides for DOGEC holders.

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


## What DogeCash Wallet does

DogeCash Wallet is the DogeCash Core desktop wallet for the DOGEC network, available for Windows, macOS and Linux. It is a full-node Qt wallet that keeps keys in wallet.dat with a passphrase and needs no account or custodian. The wallet stakes DOGEC while it is unlocked, running and synced, and a masternode wizard covers the tier-two node route. SHIELD shielded transactions with zk-SNARKs, governance proposal and voting screens, cold staking delegation, coin control, address book and CSV export sit in the same application. Version 5.5.2 adds in-wallet exchange from DOGEC to USDT, USD, EUR or GBP and a bank cash-out journey for fiat. The wallet is free, open source under the MIT license and actively maintained by the DogeCash project.

The wallet opens as a full node, so it shows sync progress and block height in the status bar and offers a Repair action that rebuilds chain state from a verified snapshot when the chain falls behind. A launch integrity check reads wallet.dat before the wallet opens, and a fork warning blocks staking when the node is not on the main chain. Data folders follow the standard path on each system, and wallet.dat carries the passphrase protection for your keys.

## How to start with the official wallet

Download the Windows installer, the macOS disk image or the Linux archive from the release page in this profile, confirm its SHA-256 value and install it. On first launch the wallet creates wallet.dat in the DogeCash data folder and starts syncing the DOGEC chain. Once the status bar matches the block explorer, the wallet can receive DOGEC, stake when unlocked, open the masternode wizard and show the exchange screens. A holder who moves from an older build should copy wallet.dat and masternode.conf to a backup first and install the new build over the old data folder, so keys, staking history and node settings stay available.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Install, update or repair the wallet | [dogecash-wallet-guides](https://github.com/dogec-project/dogecash-wallet-guides) | [DogeCash wallet not syncing fix](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-not-syncing.md) |
| Back up or restore wallet.dat | [dogecash-wallet-guides](https://github.com/dogec-project/dogecash-wallet-guides) | [Wallet.dat restore steps](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-restore-wallet-dat.md) |
| Exchange DOGEC or cash out to a bank | [dogecash-wallet-guides](https://github.com/dogec-project/dogecash-wallet-guides) | [DogeCash exchange guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-exchange-usdt.md) |
| Stake DOGEC or run a masternode | [dogecash-staking-guides](https://github.com/dogec-project/dogecash-staking-guides) | [DogeCash staking guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-staking-guide.md) |
| Repair a missing masternode | [dogecash-staking-guides](https://github.com/dogec-project/dogecash-staking-guides) | [Masternode missing restart steps](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-masternode-missing.md) |
| Check the download or compare coins | [dogecash-trust-guides](https://github.com/dogec-project/dogecash-trust-guides) | [DogeCash wallet safety check](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md) |
| Read chain data from the explorer | [dogecash-explorer](https://github.com/dogec-project/dogecash-explorer) | [Dogecash Explorer overview](https://github.com/dogec-project/dogecash-explorer) |

## Popular questions

### Is the DogeCash App the same as DogeCash Core?

No. The DogeCash App was a third-party product from another publisher and no longer operates. DogeCash Core from the release page is the official desktop wallet, as the [which DogeCash is real guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/which-dogecash-is-real.md) explains.

### Does DogeCash have a seed phrase?

No. Keys live in wallet.dat with a passphrase, so restore uses that file and its passphrase. The [seed phrase explainer](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-seed-phrase.md) lists what to keep safe.

### How much DOGEC does a masternode need?

A masternode locks 15,000 DOGEC as collateral on a dedicated server that stays online. The [masternode collateral guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-masternode-collateral.md) explains the current amount and the older figures.

### Is DogeCash the same as Dogecoin?

No. DogeCash uses the ticker DOGEC on its own chain, while Dogecoin uses DOGE on a different chain with different wallets and addresses. The [DogeCash vs Dogecoin comparison](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-vs-dogecoin.md) sets out the differences.

### Where is wallet.dat stored?

The wallet keeps wallet.dat inside the DogeCash data folder for your operating system, beside masternode.conf and the chain data. Copy the file out while the wallet is closed before an update or a restore.

### How much does the wallet cost?

Nothing. DogeCash Wallet is free to download and use, open source under the MIT license, and needs no subscription or account.

## Repositories

**dogecash-wallet** is the official app repository and home of the DogeCash Core desktop wallet and its releases.

**dogec-project** is this profile repository, which introduces the wallet and points to each guide set and repository.

**dogecash-wallet-guides** is the guide hub for install, sync repair, wallet.dat backups and restores, updates, exchange and bank cash-out.

**dogecash-staking-guides** is the guide hub for staking DOGEC, cold staking delegation, masternodes, collateral, governance and SHIELD privacy.

**dogecash-trust-guides** is the guide hub for safe downloads, fake tokens, wrong-chain sends, coin comparisons and project status.

**dogecash-explorer** is the open-source JavaScript block explorer for the DOGEC network, built with Node.js, MongoDB and Yarn.

**dogecash-oldchain** is the legacy DogeCash Core source repository for the old chain, kept for history and reference.

**api-server** is the Python REST API service on this account that serves DOGEC blockchain data over HTTP for the explorer and ecosystem tools.

Each repository on this account uses the main wallet repository as its website and links to its release page for downloads and checksums.

## About and license

DogeCash launched in 2018 as a community-driven cryptocurrency with proof of stake, a tier-two masternode network, decentralized governance and SHIELD privacy. DogeCash Wallet is the official desktop wallet for the DOGEC network and is released under the MIT license.
