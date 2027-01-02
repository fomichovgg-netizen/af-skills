# Optional portfolio toolchain

The skill can be used without installing dependencies. For local portfolio development, these versions were tested in an isolated Node 24.24.0 environment. Verify licenses, platform compatibility and current security notices before installing. Use a project-local dependency directory, disable telemetry when possible, and avoid unreviewed lifecycle hooks.

| Tool | Version | Purpose | License |
|---|---|---|---|
| [Astro](https://github.com/withastro/astro) | 7.5.8 | Static case-study pages | MIT |
| [Inter](https://github.com/rsms/inter/releases/tag/v4.1) | 4.1 | Local WOFF2 typography | OFL-1.1 |
| [Motion](https://github.com/motiondivision/motion) | 15.1.0 | Purposeful, reduced-motion-aware transitions | MIT |
| [sharp](https://github.com/lovell/sharp) | 0.35.6 | Optimize image copies | Apache-2.0 |
| [glTF Transform](https://github.com/donmccurdy/glTF-Transform) | 4.5.1 | Validate and optimize 3D assets | MIT |
| [model-viewer](https://github.com/google/model-viewer) | 4.4.0 | Optional interactive 3D presentation | Apache-2.0 |
| [Pa11y CI](https://github.com/pa11y/pa11y-ci) | 5.0.0 | Accessibility tests | LGPL-3.0-only |
| [lychee](https://github.com/lycheeverse/lychee) | 0.25.0 | Offline link checks | MIT / Apache-2.0 |
| [Playwright](https://github.com/microsoft/playwright) | 1.66.1 | Desktop and mobile browser evidence | Apache-2.0 |

For a fresh, private test project, install only the relevant packages with exact versions and a reviewed lockfile. Example:

```sh
npm install --save-exact --ignore-scripts astro@7.5.8 motion@15.1.0
ASTRO_TELEMETRY_DISABLED=1 npx --no-install astro build
```

Obtain the Inter fonts and lychee binary from their official releases with license/attribution and checksum checks. Use official Playwright and Pa11y browser installation instructions; do not make a browser test claim unless a real browser ran. Inter assets and third-party binaries are not bundled here.

Verification in the test environment: Astro static build passed; Motion module imports passed; Inter covered all 66 Russian alphabet characters; sharp converted synthetic images to WebP and AVIF; glTF CLI inspected and validated a synthetic mesh; model-viewer bundle syntax passed; lychee distinguished a valid and a broken local link. Browser downloads failed, so runtime animation, screenshot regression and accessibility checks remain unverified. These checks are not a security or legal audit.

Do not upload client assets or private case evidence to public repositories. Third-party dependencies retain their own licenses.
