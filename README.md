# FXRateMY

An MYR-biased Android currency converter built with Kotlin and Jetpack Compose that calculates **practical, near-actual payment rates** across common Malaysian payment channels.

---

## Features

* **Two-Tab Workspace**
  * **Quick List (MYR Base):** Locked to `MYR` as the base currency with one-tap regional pairs (`THB`, `SGD`, `CNY`, `IDR`, `USD`, `JPY`, `EUR`, `GBP`, `AUD`).
  * **Custom Base:** Supports any 3-letter ISO base currency (e.g., `USD`, `EUR`, `SGD`, `THB`, `JPY`, `GBP`, `CNY`, `AUD`, `MYR`) paired with any searchable target quote currency.
* **Bidirectional Conversion (`⇄`):** Toggle instantly between calculating how much base currency you pay for a foreign price tag (`Quote → Base`) and how much foreign currency you receive for a set budget (`Base → Quote`), complete with quick-amount preset chips (`10`, `50`, `100`, `500`, `1000`).
* **Practical Payment Channel Cards:** Displays large, high-contrast exchanged totals for **Wise**, **TNG eWallet**, **Zero-FX Card**, and **Bank Card**, applying configurable spread/fee percentages on top of live mid-market rates.
* **Customizable Card Priority & Fees (`⚙`):** Reorder payment cards (`↑` / `↓`) so your preferred payment method sits highlighted at the top, and adjust each channel's spread/fee percentage (persisted locally via `SharedPreferences`).
* **On-Demand 24-Hour Cache & Offline Fallback:** Fetches rates from the keyless [Frankfurter v2 API](https://api.frankfurter.dev) (`GET /v2/rates?base=<BASE>`) on demand, caches each base currency locally for 24 hours, and falls back gracefully to saved or built-in rates when offline.

---

## Default Channel Spread Presets

| Channel | Default Spread / Fee | Basis |
| :--- | :--- | :--- |
| **Wise** | `0.45%` | Mid-market rate plus typical Wise conversion fee |
| **TNG eWallet** | `1.10%` | Network wholesale rate plus 1% overseas conversion fee |
| **Zero-FX Card** | `0.30%` | Visa/Mastercard wholesale spread with 0% bank markup |
| **Bank Card** | `2.50%` | Network spread plus typical 2.0%–2.5% bank foreign transaction fee |

*(All spread percentages can be calibrated anytime via the top-right **Settings** icon.)*

---

## Building the APK via GitHub Actions

This repository includes `.github/workflows/build-apk.yml`, which supports both extracted project files and direct `.zip` uploads:

1. Upload either the extracted project files or `FXRateMY-Android-Project-v3.zip` to the repository root alongside `.github/workflows/build-apk.yml`.
2. Push to `main` or `master` (or trigger **Auto Unzip & Build Debug APK** manually under the **Actions** tab).
3. Download the compiled `FXRateMY-debug-apk` artifact (`app-debug.apk`) once the workflow finishes.

---

## Tech Stack

* **Language & UI:** Kotlin 2.0, Jetpack Compose (Material 3)
* **SDK Targets:** Min SDK 26 (Android 8.0) • Target / Compile SDK 35 (Android 15) • JDK 17
* **Networking & Storage:** `java.net.URL` + `org.json` on `Dispatchers.IO`, `SharedPreferences` local cache
