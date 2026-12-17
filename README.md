<div align="center">

<!-- Warm Minimalist Header matching A Basic Password Generator UI -->

<h1>
  <img src="./assets/logo_header.svg" alt="A Basic Password Generator" height="64">
</h1>

<p><strong>Fast, private password generator, passphrase builder, and strength X-Ray right in your browser—with zero network calls, zero ads, and zero tracking.</strong></p>

<!-- Aesthetic Status Badges matching the app's pill tags -->
<p>
  <img src="https://img.shields.io/badge/100%25_Local-No_Network_Calls-d9e8dc?style=for-the-badge&labelColor=e8f2ea&color=2d5a3c" alt="100% Local">
  <img src="https://img.shields.io/badge/Zero_Telemetry-CSPRNG_%2B_CSP-f5e6e0?style=for-the-badge&labelColor=faf2ef&color=8c4a32" alt="Zero Telemetry">
  <img src="https://img.shields.io/badge/Single_HTML-Offline_Ready-eceae4?style=for-the-badge&labelColor=f5f4f0&color=4a4843" alt="Single HTML File">
</p>

<!-- Primary Action Button matching the terracotta-coral CTA -->
<a href="./A_Basic_Password_Generator.html">
  <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Download_A_Basic_Password_Generator-e07356?style=for-the-badge&logoColor=white" alt="Download A Basic Password Generator" height="42">
</a>

<p><sub><em>(If clicking opens the code view on GitHub, click the <strong>Download raw file</strong> button on the right side to save it.)</em></sub></p>

</div>

## Features at a Glance

### 1. Password, Pronounceable & Batch Generator

<p align="center"><img src="./assets/image_1.png" alt="A Basic Password Generator Interface" width="100%"></p>

* **True OS Randomness:** Generates 8–128 character passwords using `crypto.getRandomValues` with rejection sampling and Fisher-Yates shuffling.
* **Pronounceable / Syllable Mode:** Alternating consonant-vowel patterns for legacy portals where passphrases aren't accepted.
* **Batch Mode & `.txt` Export:** Generate 5, 10, or 20 credentials at once, copy all, or export as a plain `.txt` file offline.

### 2. Offline Strength X-Ray & Pattern Scanner

<p align="center"><img src="./assets/image_2.png" alt="A Basic Password Generator Offline Strength X-Ray Interface" width="100%"></p>

* **Breached-List & Leetspeak Check:** Instantly flags exact matches and common variants against an embedded ~2,200-entry common password set.
* **Passphrase-Aware Scoring:** Recognizes multi-word passphrases and scores them using word-level entropy rather than naive character counts.
* **Pattern & Crack-Time Estimates:** Scans for keyboard walks, sequential runs, repeats, and calendar years with fast-hash vs. slow-KDF estimates.

## Get Started

There is nothing to install and no sign-up required. Everything runs inside your web browser with zero storage and zero network access.

1. **Download the file** using the button above (it's a single self-contained `.html` file).
2. **Double-click the file** in your **Downloads** folder. It opens straight into Chrome, Edge, Safari, or Firefox.
3. **Use it anywhere, anytime.** Bookmark it or keep it on a USB drive. Turn off your Wi-Fi and every feature still works.

## What You Can Do

<table>
<tr>
<td width="50%" valign="top">
<h4>Generators &amp; Formats</h4>
<ul>
<li><strong>Random &amp; Pronounceable Passwords:</strong> Customize length (8–128), character classes, custom allowed symbols for picky portals, and exclude ambiguous chars (<code>0, O, o, 1, l, I, |</code>).</li>
<li><strong>7,776-Word Diceware Passphrases:</strong> Build 3–12 word passphrases (~12.9 bits/word) with custom separators, casing modes, and optional digit+symbol suffixes.</li>
<li><strong>PINs &amp; Dev Keys:</strong> Generate pattern-safe 4–12 digit PINs, UUID v4, 128/256/512-bit Hex, Base64/Base64URL, WPA2/WPA3 Wi-Fi keys, and Crockford Base32 recovery codes.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Privacy &amp; Verification</h4>
<ul>
<li><strong>Stateless Deterministic Mode:</strong> Optional PBKDF2-SHA-256 (300,000 iterations) key derivation from Master Secret + Site + Counter—nothing is ever saved.</li>
<li><strong>Non-Replicable Standard Mode:</strong> Passwords, passphrases, PINs, and dev keys use no seed phrase or PRNG seed—every click pulls fresh OS entropy.</li>
<li><strong>Browser-Enforced Offline Lock:</strong> Strict <code>Content-Security-Policy (default-src 'none')</code>, zero cookies, zero <code>localStorage</code>, plus 60s Auto-Clear Timer and instant Clear button.</li>
</ul>
</td>
</tr>
</table>

## Modes & Cryptographic Specs

| Mode | Method / Source | Notes |
| --- | --- | --- |
| **Random & Pronounceable** | `crypto.getRandomValues` + rejection sampling | Uniform distribution, Fisher-Yates shuffled (8–128 chars). |
| **Diceware Passphrase** | 7,776-word embedded wordlist (`12.92 bits/word`) | 5 words = `64.6 bits` base entropy before separators/suffixes. |
| **PINs & Dev Keys** | Web Crypto CSPRNG | Pattern-filtered PINs, RFC 4122 UUID v4, Hex, Base64/URL, WPA3, Base32. |
| **Deterministic Key** | Web Crypto `PBKDF2-SHA-256` (`300,000` iterations) | Reproducible from Master Secret + Site + Counter; requires secure context (`file://` desktop, `localhost`, or `https://`). |
| **Strength X-Ray** | Local heuristic + ~2,200-entry common list | Detects breached bases, leetspeak, passphrases, walks, sequences, and years. |

## License

**Copyright © 2026 Gokul K L. All Rights Reserved.**

A Basic Password Generator is **free for personal, non-commercial, offline use**. Commercial use, selling, rebranding, or re-launching it under another name or website is not permitted without written permission. See the [LICENSE](./LICENSE) file for full details.

<div align="center">

<code>Your secrets never leave your device.</code>

</div>
