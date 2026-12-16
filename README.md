&lt;div align=&quot;center&quot;&gt;

&lt;!-- Warm Minimalist Header matching PassLite UI --&gt;
<br>

&lt;h1&gt;
  &lt;img src=&quot;./assets/logo-header.svg&quot; alt=&quot;PassLite&quot; height=&quot;64&quot;&gt;
&lt;/h1&gt;

&lt;p&gt;&lt;strong&gt;Fast, private password generator, passphrase builder, and strength X-Ray right in your browser—with zero network calls, zero ads, and zero tracking.&lt;/strong&gt;&lt;/p&gt;

&lt;!-- Aesthetic Status Badges matching the app&#39;s pill tags --&gt;
&lt;p&gt;
  &lt;img src=&quot;https://img.shields.io/badge/100%25_Local-No_Network_Calls-d9e8dc?style=for-the-badge&amp;labelColor=e8f2ea&amp;color=2d5a3c&quot; alt=&quot;100% Local&quot;&gt;
  &lt;img src=&quot;https://img.shields.io/badge/Zero_Telemetry-CSPRNG_%2B_CSP-f5e6e0?style=for-the-badge&amp;labelColor=faf2ef&amp;color=8c4a32&quot; alt=&quot;Zero Telemetry&quot;&gt;
  &lt;img src=&quot;https://img.shields.io/badge/Single_HTML-Offline_Ready-eceae4?style=for-the-badge&amp;labelColor=f5f4f0&amp;color=4a4843&quot; alt=&quot;Single HTML File&quot;&gt;
&lt;/p&gt;

<br>

&lt;!-- Primary Action Button matching the terracotta-coral CTA --&gt;
&lt;a href=&quot;./PassLite.html&quot;&gt;
  &lt;img src=&quot;https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Download_PassLite-e07356?style=for-the-badge&amp;logoColor=white&quot; alt=&quot;Download PassLite&quot; height=&quot;42&quot;&gt;
&lt;/a&gt;

&lt;p&gt;&lt;sub&gt;&lt;em&gt;(If clicking opens the code view on GitHub, click the &lt;strong&gt;Download raw file&lt;/strong&gt; button on the right side to save it.)&lt;/em&gt;&lt;/sub&gt;&lt;/p&gt;

<br>

&lt;/div&gt;

---

## Features at a Glance

### 1. Password, Pronounceable & Batch Generator

&lt;p align=&quot;center&quot;&gt;&lt;img src=&quot;./assets/image_1.png&quot; alt=&quot;PassLite Password Generator Interface&quot; width=&quot;100%&quot;&gt;&lt;/p&gt;

* **True OS Randomness:** Generates 8–128 character passwords using `crypto.getRandomValues` with rejection sampling and Fisher-Yates shuffling.
* **Pronounceable / Syllable Mode:** Alternating consonant-vowel patterns for legacy portals where passphrases aren't accepted.
* **Batch Mode & `.txt` Export:** Generate 5, 10, or 20 credentials at once, copy all, or export as a plain `.txt` file offline.

<br>

### 2. Offline Strength X-Ray & Pattern Scanner

&lt;p align=&quot;center&quot;&gt;&lt;img src=&quot;./assets/image_2.png&quot; alt=&quot;PassLite Offline Strength X-Ray Interface&quot; width=&quot;100%&quot;&gt;&lt;/p&gt;

* **Breached-List & Leetspeak Check:** Instantly flags exact matches and common variants against an embedded ~2,200-entry common password set.
* **Passphrase-Aware Scoring:** Recognizes multi-word passphrases and scores them using word-level entropy rather than naive character counts.
* **Pattern & Crack-Time Estimates:** Scans for keyboard walks, sequential runs, repeats, and calendar years with fast-hash vs. slow-KDF estimates.

---

## Get Started

There is nothing to install and no sign-up required. Everything runs inside your web browser with zero storage and zero network access.

1. **Download the file** using the button above (it's a single self-contained `.html` file).
2. **Double-click the file** in your **Downloads** folder. It opens straight into Chrome, Edge, Safari, or Firefox.
3. **Use it anywhere, anytime.** Bookmark it or keep it on a USB drive. Turn off your Wi-Fi and every feature still works.

---

## What You Can Do

&lt;table&gt;
  &lt;tr&gt;
    &lt;td width=&quot;50%&quot; valign=&quot;top&quot;&gt;
      &lt;h4&gt;Generators &amp;amp; Formats&lt;/h4&gt;
      &lt;ul&gt;
        &lt;li&gt;&lt;strong&gt;Random &amp;amp; Pronounceable Passwords:&lt;/strong&gt; Customize length (8–128), character classes, custom allowed symbols for picky portals, and exclude ambiguous chars (&lt;code&gt;0, O, o, 1, l, I, |&lt;/code&gt;).&lt;/li&gt;
        &lt;li&gt;&lt;strong&gt;7,776-Word Diceware Passphrases:&lt;/strong&gt; Build 3–12 word passphrases (~12.9 bits/word) with custom separators, casing modes, and optional digit+symbol suffixes.&lt;/li&gt;
        &lt;li&gt;&lt;strong&gt;PINs &amp;amp; Dev Keys:&lt;/strong&gt; Generate pattern-safe 4–12 digit PINs, UUID v4, 128/256/512-bit Hex, Base64/Base64URL, WPA2/WPA3 Wi-Fi keys, and Crockford Base32 recovery codes.&lt;/li&gt;
      &lt;/ul&gt;
    &lt;/td&gt;
    &lt;td width=&quot;50%&quot; valign=&quot;top&quot;&gt;
      &lt;h4&gt;Privacy &amp;amp; Verification&lt;/h4&gt;
      &lt;ul&gt;
        &lt;li&gt;&lt;strong&gt;Stateless Deterministic Mode:&lt;/strong&gt; Optional PBKDF2-SHA-256 (300,000 iterations) key derivation from Master Secret + Site + Counter—nothing is ever saved.&lt;/li&gt;
        &lt;li&gt;&lt;strong&gt;Non-Replicable Standard Mode:&lt;/strong&gt; Passwords, passphrases, PINs, and dev keys use no seed phrase or PRNG seed—every click pulls fresh OS entropy.&lt;/li&gt;
        &lt;li&gt;&lt;strong&gt;Browser-Enforced Offline Lock:&lt;/strong&gt; Strict &lt;code&gt;Content-Security-Policy (default-src &#39;none&#39;)&lt;/code&gt;, zero cookies, zero &lt;code&gt;localStorage&lt;/code&gt;, plus 60s Auto-Clear Timer and instant Clear button.&lt;/li&gt;
      &lt;/ul&gt;
    &lt;/td&gt;
  &lt;/tr&gt;
&lt;/table&gt;

---

## Modes & Cryptographic Specs

| Mode | Method / Source | Notes |
| :--- | :--- | :--- |
| **Random & Pronounceable** | `crypto.getRandomValues` + rejection sampling | Uniform distribution, Fisher-Yates shuffled (8–128 chars). |
| **Diceware Passphrase** | 7,776-word embedded wordlist (`12.92 bits/word`) | 5 words = `64.6 bits` base entropy before separators/suffixes. |
| **PINs & Dev Keys** | Web Crypto CSPRNG | Pattern-filtered PINs, RFC 4122 UUID v4, Hex, Base64/URL, WPA3, Base32. |
| **Deterministic Key** | Web Crypto `PBKDF2-SHA-256` (`300,000` iterations) | Reproducible from Master Secret + Site + Counter; requires secure context (`file://` desktop, `localhost`, or `https://`). |
| **Strength X-Ray** | Local heuristic + ~2,200-entry common list | Detects breached bases, leetspeak, passphrases, walks, sequences, and years. |

---

## License

**Copyright © 2026 Gokul K L. All Rights Reserved.**

PassLite is **free for personal, non-commercial, offline use**. Commercial use, selling, rebranding, or re-launching it under another name or website is not permitted without written permission. See the [LICENSE](https://www.google.com/search?q=.%2FLICENSE) file for full details.

&lt;div align=&quot;center&quot;&gt;
  <br>

  &lt;code&gt;Your secrets never leave your device.&lt;/code&gt;
&lt;/div&gt;
