# Localization coverage

The settings hub, player and caption options, statistics, downloads and export, update prompts,
SponsorBlock feedback and YouTube Music controls use the existing host-locale lookup. The nine
translations each carry 435 UI strings and a module description. The default registrations in
`values/strings_ui_fallbacks.xml` mirror existing XAX literals so AAPT2 retains the translations.
The original English resource files and English UI wording are preserved.

The SponsorBlock result screen translates messages after processing their stable status text.
This keeps locale changes during an asynchronous request from affecting settings refresh or
segment cache invalidation. The final transaction pins the rebuilt branding archive.
The [manifest](manifest.json) records the exact store and transaction digests.

- **EXECUTED** AAPT2 9.3.1-15703166 rebuilt the release branding input from the default branch
  byte for byte, then compiled and linked the localized resources with the same Android 37 SDK.
- **EXECUTED** The Pixel 11 Pro resolved 6,104 resource values across 14 locale configurations
  from the linked archive. This covered all nine translations, regional Chinese and Portuguese,
  Indonesian's Android qualifier, and English fallbacks in unsupported locales.
- **EXECUTED** The pinned XAX compiler verified every stage. Independent replay reproduced the
  final store byte for byte, and stale replay returned `WORKSPACE-EXPECTED-ROOT`.
- **EXECUTED** The signed candidate passed `apksigner verify`, and its resource entries matched
  the linked archive byte for byte. Candidate APK SHA-256
  `c837710e5a0d739c0bdd2e611947b039985ade6a1b79de923bbc4bdbb2d26624`.
- **NOT RUN** Full in-app visual checks. The resource probe loaded the archive independently of
  the installed module and host apps.

The XAX pin from 1.4.4 is retained for exact-root replay. The BBC policies and pinned native
inputs are reused. XAX-MCP is outside the build path.
