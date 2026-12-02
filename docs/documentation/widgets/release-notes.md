# Calculator Versions

Overview of the Home Credit widget calculator versions. Downloads and the full list of versions are in [Releases](https://github.com/homecreditcz/widget-calculator/releases).

## v0.16 (current version)

- Changes required by Slovak legislation
- Option to load the calculator from the Home Credit CDN (`https://kalkulacka.cdn.homecredit.cz/app.js`) – see [Deployment Options](./install#deployment-options)
- Minor fixes

If you have the calculator deployed as a file on your own server (option B), you need to replace `app.js` with the new version. With option A, the new version is loaded automatically.

## Previous Versions

| Version | Changes |
|---|---|
| v0.15 | Changes required by Slovak legislation, deployed version record, minor fixes |
| v0.14 | Changes required by Slovak legislation, deployed version record, minor fixes |
| v0.13 | The `callback` function passes all data correctly |
| v0.12 | The `callback` function passes all data; `hideHeader` parameter (hide the header); `isModal` parameter (mount the calculator as an element instead of a modal); calculator closes after an installment is selected |
| v0.11 | Extended `callback` function |
| v0.10 | New version v10 – see [Migration from v9 to v10](./MigrationTov10) |
