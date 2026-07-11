 

<p align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://cdn.adguard.com/public/Adguard/Common/Logos/ext_logo_dark.svg" width="300px" alt="AdGuard Browser Extension" />
        <img src="https://cdn.adguard.com/public/Adguard/Common/Logos/ext_logo.svg" width="300px" alt="AdGuard Browser Extension"/>
    </picture>
</p>

<h3 align="center">Advanced ad blocking with powerful privacy protection tools</h3>

<p align="center">
    AdGuard is a lightweight and efficient ad blocking browser extension<br/>that removes unwanted ads, trackers, and intrusive elements across the web.
</p>

<p align="center">
    <a href="https://adguard.com/">AdGuard.com</a> |
    <a href="https://reddit.com/r/Adguard">Reddit</a> |
    <a href="https://twitter.com/AdGuard">Twitter</a> |
    <a href="https://t.me/adguard_en">Telegram</a>
    <br /><br />
    <a href="https://github.com/AdguardTeam/AdguardBrowserExtension/releases">
        <img src="https://img.shields.io/github/release/AdguardTeam/AdguardBrowserExtension/all.svg" alt="Latest release" />
    </a>
    <a href="https://addons.mozilla.org/en-US/firefox/addon/adguard-adblocker/">
        <img src="https://img.shields.io/amo/v/adguard-adblocker?labelColor=orange" alt="Mozilla Add-on Version" />
    </a>
</p>

<br />

<p align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://cdn.adguard.com/public/Adguard/Common/adguard_extension_settings_dark.png" width="900px" alt="AdGuard Browser Extension" />
        <img src="https://cdn.adguard.com/public/Adguard/Common/adguard_extension_settings_white.png" width="900px" alt="AdGuard Browser Extension"/>
    </picture>
</p>

**AdGuard Browser Extension** is a fast and optimized browser add-on created to block advertisements, prevent tracking technologies, and improve your browsing privacy.

The extension blocks different types of ads and unwanted web elements while providing advanced privacy protection features. Instead of only hiding known trackers, AdGuard helps prevent websites from collecting information that can be used to create hidden user profiles.

Unlike standalone AdGuard applications for Windows and macOS, the browser extension is completely free and open source. More details about product differences are available in the official comparison guide.

> AdGuard does not collect personal information, track browsing activity, or participate in any acceptable ads program. The project is supported by premium versions of AdGuard products and remains focused on user privacy.

* [Installation](#installation)

  * [Chrome and Chromium-based browsers](#installation-chrome)
  * [Firefox](#installation-firefox)
  * [Opera](#installation-opera)
  * [Microsoft Edge](#installation-edge)
* [Contribution](#contribution)

  * [Translating AdGuard](#contribution-translating)
  * [Testing AdGuard](#contribution-testing)
  * [Reporting issues](#contribution-reporting)
  * [Other options](#contribution-other)
* [Development](DEVELOPMENT.md)
* [Deployment](DEPLOYMENT.md)
* [Getting Started](#getting-started)
* [Permissions](#permissions-required)
* [Auto-publish builds](#auto-publish-builds)
* [Versioning Schema](#versioning-schema)
* [Minimum supported browser versions](#browser-compatibility)
* [Documentation](#documentation)

<!-- TOC:AMO_REVIEW -->

## <a name="installation"></a> Installation

### <a name="installation-chrome"></a> Chrome and Chromium-based browsers

Get the extension from the official [Chrome Web Store](https://agrd.io/extension_chrome).

### <a name="installation-firefox"></a> Firefox

Install AdGuard through the official [Mozilla Add-ons website](https://agrd.io/extension_firefox).

### <a name="installation-opera"></a> Opera

The extension can be downloaded from the [Opera Add-ons store](https://agrd.io/extension_opera).

### <a name="installation-edge"></a> Microsoft Edge

Available for installation through the [Microsoft Store](https://agrd.io/extension_edge).

## <a name="contribution"></a> Contribution

AdGuard is powered by a community of users and contributors who help improve the project in different ways. Everyone can participate by translating, testing new releases, reporting issues, or suggesting improvements.

Active contributors help make AdGuard better for users worldwide, and every contribution matters.

### <a name="contribution-translating"></a> Translating AdGuard

Those who want to assist with translations can find all required information about the AdGuard translation program here:

https://adguard.com/kb/miscellaneous/contribute/translate/program/

### <a name="contribution-testing"></a> Testing AdGuard

Beta versions of AdGuard Browser Extension are available for users who want to test upcoming changes and provide feedback.

Additional information can be found on the official beta page:

https://adguard.com/beta.html

### <a name="contribution-reporting"></a> Reporting issues

Use GitHub to report bugs or request new features. Create an issue through the official repository:

https://github.com/AdguardTeam/AdguardBrowserExtension/issues

> [!NOTE]
> Problems related to filtering rules, such as missed ads or incorrect blocking, should be reported in the dedicated repository:
> https://github.com/AdguardTeam/AdguardFilters

### <a name="contribution-other"></a> Other options

Additional contribution methods are available on the official contribution page:

https://adguard.com/contribute.html

## <a name="getting-started"></a> Getting Started

After installing the extension from your browser store:

1. **Select the AdGuard icon** in the browser toolbar to open the extension menu. Protection starts automatically with recommended filter lists enabled.
2. **Enable or disable protection** for the current website using the main switch.
3. **Open settings** through the gear icon to access advanced configuration options.
4. **Use Assistant** to manually select and block unwanted elements on any webpage.

The extension is ready to use immediately after installation with default settings optimized for most users.

## <a name="permissions-required"></a> Permissions required

AdGuard requires browser permissions to provide filtering, privacy protection, and customization features.

### Common permissions for all browsers and manifest versions

* `tabs` — access required for managing extension tabs and settings pages
* `webRequest` — used for filtering requests, applying rules, and tracking blocked resources
* `cookies` — required for cookie management and tracker protection features
* `contextMenus` — used to create browser context menu actions
* `storage` — stores preferences, rules, and custom filters
* `unlimitedStorage` — allows storing large filter databases
* `webNavigation` — required for script injection timing
* `privacy` — provides access to browser privacy settings

### Permissions for MV2 only

* `<all_urls>` — allows filtering and modifying content on websites
* `webRequestBlocking` — enables synchronous request blocking

### Permissions for MV3 only

* `host_permissions` — provides website access under Manifest V3
* `userScripts` — allows custom filtering scripts
* `scripting` — injects required scripts into pages
* `declarativeNetRequest` — manages request blocking and modification
* `declarativeNetRequestFeedback` — provides filtering activity information

## <a name="auto-publish-builds"></a> Auto-publish builds

Because of the transition from MV2 to MV3, filter updates require automated build processes instead of direct remote updates.

The CI system creates updated extension versions containing the latest `@adguard/dnr-rulesets` package with refreshed static filtering rules.

### Auto-update cycle

Automated processes regularly synchronize new releases from the [`@adguard/dnr-rulesets`](https://www.npmjs.com/package/@adguard/dnr-rulesets) package.

Build timing is controlled through the CI schedule and ensures that users receive updated filtering rules as quickly as possible.

### Skip review restrictions

Chrome Web Store's "skip review" mechanism has limitations. Extensions containing changes to filtering scripts cannot always be published through this process and may require a full review cycle.

Script rules are generated during the build process and stored in `local_script_rules.js` for safe usage with the scripting API.

### Build process

Automated builds perform:

* Unit testing.
* Translation verification.
* Code quality checks.
* Resource updates.
* Integration testing.

After successful validation, the updated extension package is prepared for release.

## <a name="versioning-schema"></a> Versioning Schema

The extension follows this version format:

```
major.minor.patch+autoBuildIncrementVersion.buildTag.dnrRulesetsVersion
```

* **major.minor.patch** — standard semantic version number.
* **autoBuildIncrementVersion** — automatic build counter.
* **buildTag** — identifier describing build status.
* **dnrRulesetsVersion** — version of the DNR filtering rules package.

Example:

`5.2.1+88.beta.20251014`

For browser-compatible builds, the version format is:

`major.minor.patch.autoBuildIncrementVersion`

## <a name="browser-compatibility"></a> Minimum supported browser versions

AdGuard Browser Extension supports both Manifest V2 (MV2) and Manifest V3 (MV3).

| Browser                     | Version |
| --------------------------- | ------- |
| Chromium-based browsers MV2 | ✅ 106   |
| Chromium-based browsers MV3 | ✅ 121   |
| Firefox                     | ✅ 78    |
| Firefox Mobile              | ✅ 113   |
| Opera                       | ✅ 67    |
| Opera MV3                   | ✅ 107   |
| Edge Chromium               | ✅ 80    |
| Edge Legacy                 | ❌       |

## <a name="documentation"></a> Documentation

* [Development](DEVELOPMENT.md) — setup instructions and development workflow
* [Changelog](CHANGELOG.md) — list of changes and releases
* [LLM agent rules](AGENTS.md) — instructions for AI coding assistants