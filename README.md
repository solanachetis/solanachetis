# SolanaChetis

Building apps, developer tools, and community resources for the **Solana Seeker** (Solana Mobile).

> All projects listed below are independent community work and are not affiliated with or endorsed by Solana Mobile.

---

### Apps & Security

- **[Serein](https://serein.men)** ([`serein-wallet`](https://github.com/solanachetis/serein-wallet)) — A calm Solana wallet for the Seeker: checks every token with CoinGecko onchain data before you touch it, simulates each transaction before you sign, and signs through Seed Vault (Kotlin / Jetpack Compose).
- **[Imprint](https://imprintproof.app)** ([`imprint-verify`](https://github.com/solanachetis/imprint-verify)) — Photos you can prove are real: signed by the Seeker's hardware secure element with sensor data and anchored on Solana, verifiable in any browser.
- **[Seeker Wallet Guard](https://github.com/solanachetis/seeker-wallet-guard)** — Inspect and revoke SPL Token / Token-2022 spending permissions and review transactions before signing (Flutter / Android).
- **[DealSeeker Shop](https://dealseekershop.app)** — Solana Seeker Web3 deals app.

### Developer Tooling

- **[`sgt-kotlin`](https://github.com/solanachetis/sgt-kotlin)** — Open-source Kotlin library (JVM + Android) to verify Solana Seeker Genesis Tokens (SGT) on-chain and Sign-In With Solana (SIWS), featuring a zero-dependency RFC 8032 Ed25519 verifier and an MWA 2.0 / Seed Vault Android bridge.
- **[`skr-kotlin`](https://github.com/solanachetis/skr-kotlin)** — Read-only Kotlin library (JVM + Android) for resolving `.skr` Seeker names in both directions (`alice.skr` ↔ wallet), tested for parity against the official `@solana-mobile/skr-domain` package.
- **[`jupiter-kotlin`](https://github.com/solanachetis/jupiter-kotlin)** — Unofficial typed Kotlin client (JVM + Android) for the Jupiter Ultra, Swap, Shield, Price & Token APIs, with a Mobile Wallet Adapter / Seed Vault bridge for signing swaps.
- **[`mwa-test-kit`](https://github.com/solanachetis/mwa-test-kit)** — A fake Solana wallet for tests: Kotlin library (JVM + Android) that speaks Mobile Wallet Adapter 2.0 and plugs into Seeker Connect, so apps can test approvals, refusals and signatures without a phone. Compared with a real Seeker for connecting, messages and sign-in.
- **[`seeker-preflight`](https://github.com/solanachetis/seeker-preflight)** — Zero-dependency Node.js CLI to run pre-submission checks before submitting to the Solana dApp Store (APK basics & release certificate metadata, HTTPS legal pages, and exposed publishing secrets).
- **[`solana-explain`](https://github.com/solanachetis/solana-explain)** — Open-source Kotlin library (Android Compose + JVM) that translates Solana transactions into plain English & French before the wallet opens, with `INFO` / `UNCHECKED` / `WARNING` / `DANGER` levels and a ready-made Mobile Wallet Adapter sheet.
- **[`codama-kotlin`](https://github.com/solanachetis/codama-kotlin)** — Prototype Codama-to-Kotlin client generator on top of `web3-solana` (SPL Token 28/28 instructions verified byte-for-byte against the JS client, v1 transactions / SIMD-0385). Codama 2 support is available on the [`codama-v2`](https://github.com/solanachetis/codama-kotlin/tree/codama-v2) branch (release candidate).
- **[`codama-kotlin-gradle-plugin`](https://github.com/solanachetis/codama-kotlin-gradle-plugin)** — Gradle plugin that generates Kotlin clients for Solana programs from Codama 2 IDLs during the build, for Android and Kotlin/JVM projects. Trial version, tested on Windows and Linux; macOS is not supported for now.
- **[`seeker-connect-flutter`](https://github.com/solanachetis/seeker-connect-flutter)** — Community Flutter plugin wrapping the official Seeker Connect Android SDK for one-tap *"Connect with Seeker"* flows with MWA fallback.

### Community & Coverage

- **[Seeker de France](https://seekerdefrance.com)** — Unofficial French-language guide and news hub for Solana Seeker users.
- **X / Twitter** — [@SolanaChetis](https://x.com/SolanaChetis) (Solana & Seeker news, fact-checking, and plain-language explainers in FR & EN).

---

**Stack:** Kotlin · Dart / Flutter · TypeScript · Next.js · Cloudflare Workers · Solana Mobile (MWA 2.0, Seeker Connect, Token-2022, SGT, SIWS, `.skr`)
