# Line Listing Update Workflow (PAHO)

This guide is a repeatable process to update the Line Listing app to a new release and re-apply PAHO customizations (for example, `addEnrollmentLink.patch`).

## Scope

Use this flow every time a new Line Listing version is released.

- Base app repo: https://github.com/dhis2/line-listing-app
- Custom patch source repo: https://github.com/IM-Data-PAHO/vpd-dhis2-custom

## What the patch does

`addEnrollmentLink.patch` modifies two files:

| File | Change |
|---|---|
| `src/components/Visualization/Visualization.jsx` | Renders a clickable external-link SVG icon in the `PycMTTSyJjN` (Ver caso) column. The enrollment ID is taken from the attribute value when present; if empty, falls back to the `pi` system column of the same row. |
| `src/components/Visualization/analyticsQueryTools.js` | Injects `pi` (enrollment UID) as a hidden system column in the analytics request for enrollment-type queries, so the fallback is always available. |

## Prerequisites

- Git
- Node + Yarn
- Access to a DHIS2 instance for final install test

## 1. Start clean

```bash
git status
```

If you have local work, save it first:

```bash
git stash push -u -m "temp-before-line-listing-update"
```

## 2. Get latest tags and choose the target release

```bash
git fetch --tags origin
git tag -l 'v102.*' | sort -V | tail -n 20
```

Switch to the target release tag (example: `v102.4.0`):

```bash
git switch --detach v102.4.0
```

Optional: create a working branch from that tag.

```bash
git switch -c chore/paho-update-v102.4.0
```

## 3. Download the patch

```bash
curl -L "https://raw.githubusercontent.com/IM-Data-PAHO/vpd-dhis2-custom/refs/heads/main/linelisting/addEnrollmentLink.patch" -o addEnrollmentLink.patch
```

Quick sanity check:

```bash
wc -l addEnrollmentLink.patch
head -n 20 addEnrollmentLink.patch
```

## 4. Validate patch applicability before applying

```bash
git apply --check addEnrollmentLink.patch
```

The patch targets `Visualization.jsx` and `analyticsQueryTools.js`. If a future release renames or moves these files, adapt a temporary copy:

```bash
cp addEnrollmentLink.patch /tmp/addEnrollmentLink.adjusted.patch
sed -i '' 's#Visualization/Visualization.jsx#NEW/PATH.jsx#g' /tmp/addEnrollmentLink.adjusted.patch
git apply --check /tmp/addEnrollmentLink.adjusted.patch
```

## 5. Apply patch

Use the original patch if step 4 passed:

```bash
git apply addEnrollmentLink.patch
```

Or use the adjusted patch if needed:

```bash
git apply /tmp/addEnrollmentLink.adjusted.patch
```

Verify changes:

```bash
git status
git diff -- src/components/Visualization/Visualization.jsx
```

## 6. Build and verify

```bash
yarn install
yarn d2-style install
yarn build --verbose
```

Optional quick checks:

```bash
yarn test
```

## 7. Produce artifact and install in DHIS2

The app bundle is generated in:

- `build/bundle`

Install manually from DHIS2 App Management.

## 8. Commit your update

```bash
git add src/components/Visualization/Visualization.jsx src/components/Visualization/analyticsQueryTools.js addEnrollmentLink.patch docs/PAHO_UPDATE_WORKFLOW.md
git commit -m "chore: apply PAHO enrollment-link patch on v102.4.0"
```

## 9. Restore your previous local work (if stashed)

```bash
git stash list
git stash pop stash@{0}
```

Resolve conflicts if any.

## Troubleshooting

### Patch does not apply

- Run `git apply --check addEnrollmentLink.patch` first.
- Confirm you are on the intended release tag.
- Check renamed/moved files between releases.
- Apply with a temporary adjusted patch only for path changes, then inspect the final diff.

### Build succeeds but app behavior differs

- Re-check final diff in visualization component.
- Validate the enrollment URL path in your DHIS2 version:
  - `/dhis-web-capture/index.html#/enrollment?enrollmentId=<id>`
- Run a manual UI test on the patched column.

## Operational checklist (copy per release)

- [ ] Working tree clean or stashed
- [ ] Correct release tag checked out
- [ ] Patch downloaded from canonical source
- [ ] `git apply --check` passed
- [ ] Patch applied and diff reviewed
- [ ] Build completed successfully
- [ ] Bundle installed in DHIS2 and smoke-tested
- [ ] Commit created on a branch
