# Dependency security verification

## Dependency audit

On 2026-12-26, `npm run audit:dependencies` reported **0 known vulnerabilities** across development and production dependencies. `npm audit signatures` verified the registry signatures of all audited packages. Recheck the lockfile whenever dependencies change.

## Targeted dependency overrides

Under `svgo@4.1.0`, pin `css-select@7.0.0` and `css-what@8.1.0`. SVGO requests css-select 6.x, which depends on domutils 3.x, and css-what 7.x. Both ranges exclude the versions that resolve the audit findings.

Remove each override once the upstream range resolves to a patched version on its own. Regenerate the lockfile and verify that the audit stays clean and both pages still build and render correctly.

## Reproduce

Use Node.js 24.24.0 and npm 11.21.3. The lockfile records integrity hashes. The project disables install-time lifecycle scripts in `.npmrc`, so run the build explicitly.

```sh
npm ci
npm run verify:scss
npm run lint:scss
npm run build
npm run audit:dependencies
npm audit signatures
```
