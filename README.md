# SolanaChetis

Open-source developer tools, apps, and community resources for the **Solana Seeker** (Solana Mobile).

> Independent community work — not affiliated with or endorsed by Solana Mobile.

---

### Solana Seeker Kotlin & Android Toolkit

A modular set of libraries and tools for building, testing, and shipping Android / Kotlin apps on the Solana Seeker.

| Project | What it does | Target | Latest |
| --- | --- | --- | --- |
| [**`mwa-test-kit`**](https://github.com/solanachetis/mwa-test-kit) | Fake Solana wallet for tests (MWA 2.0 + Seeker Connect) — test approvals, refusals & signatures without a phone | Kotlin (JVM + Android) | In progress |
| [**`solana-explain`**](https://github.com/solanachetis/solana-explain) | Translates Solana transactions into plain English & French before signing (`INFO` / `WARNING` / `DANGER` + Compose sheet) | Kotlin (Android Compose + JVM) | `0.1.2` |
| [**`sgt-kotlin`**](https://github.com/solanachetis/sgt-kotlin) | Verifies Seeker Genesis Tokens (SGT) & Sign-In With Solana (SIWS), zero-dep Ed25519 verifier + MWA 2.0 bridge | Kotlin (JVM + Android) | `v0.3.0` |
| [**`jupiter-kotlin`**](https://github.com/solanachetis/jupiter-kotlin) | Typed Kotlin client for Jupiter Ultra, Swap, Shield, Price & Token APIs with MWA signing bridge | Kotlin (JVM + Android) | `v0.3.0` |
| [**`skr-kotlin`**](https://github.com/solanachetis/skr-kotlin) | Read-only `.skr` Seeker domain resolver (`alice.skr` ↔ wallet), parity-tested against `@solana-mobile/skr-domain` | Kotlin (JVM + Android) | In progress |
| [**`codama-kotlin`**](https://github.com/solanachetis/codama-kotlin) | Codama-to-Kotlin client generator on `web3-solana` (SPL Token 28/28 verified byte-for-byte; Codama 2 on `codama-v2`) | Kotlin | Prototype |
| [**`codama-kotlin-gradle-plugin`**](https://github.com/solanachetis/codama-kotlin-gradle-plugin) | Gradle plugin generating Kotlin clients from Codama 2 IDLs during the Android/JVM build (Windows & Linux) | Gradle / Kotlin | Trial |
| [**`seeker-preflight`**](https://github.com/solanachetis/seeker-preflight) | Zero-dependency Node.js CLI for Solana dApp Store pre-submission checks (APK, legal pages, exposed secrets) | Node.js / GitHub Actions | In progress |

*Also available for Flutter:* [**`seeker-connect-flutter`**](https://github.com/solanachetis/seeker-connect-flutter) (community plugin wrapping Seeker Connect on Android).

---

### Apps & Products

- [**DealSeeker Shop**](https://dealseekershop.app) — Solana Seeker Web3 deals app.
- [**Imprint**](https://imprintproof.app) ([`imprint-verify`](https://github.com/solanachetis/imprint-verify)) — Hardware-signed photos anchored on Solana and verifiable in any browser.
- [**Seeker Wallet Guard**](https://github.com/solanachetis/seeker-wallet-guard) — Inspect and revoke SPL Token / Token-2022 spending permissions on Android (Flutter).

---

### Community

- [**Seeker de France**](https://seekerdefrance.com) — Unofficial French-language guide and news hub for Solana Seeker users.
- **X / Twitter** — [@SolanaChetis](https://x.com/SolanaChetis) (Solana & Seeker news, fact-checking, and plain-language explainers in FR & EN).

---

**Stack:** Kotlin · Android / Jetpack Compose · TypeScript · Next.js · Cloudflare Workers · Dart / Flutter · Solana Mobile (MWA 2.0, Seeker Connect, Token-2022, SGT, SIWS, `.skr`)