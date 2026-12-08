# Contributing to CosmosX

These guidelines keep engineering work understandable and reproducible without adding unnecessary process to a small team.

## Before submitting

- Confirm the repository and product are the correct destination.
- Do not commit passwords, access tokens, private keys, Wi-Fi credentials, customer data, or other secrets.
- Do not upload generated build output, temporary files, or large binaries unless the repository explicitly requires them.
- Keep product-specific facts tied to an exact SKU and revision.

## Documentation requirements

For product specifications and engineering notes, include where applicable:

- Document status: Draft, Verified, Released, or Deprecated
- Product name and SKU
- Hardware revision and firmware version
- Owner or responsible role
- Date last verified
- Test conditions and evidence
- Known limitations

Mark unverified values clearly. A draft note is not a customer-facing datasheet.

## Code and firmware submissions

A code change should include:

- Purpose and summary of the change
- Target product and supported hardware revisions
- Build environment and required dependencies
- Build or test steps and their results
- Interface, protocol, or configuration changes
- Known limitations and rollback notes where relevant

Do not include compiled firmware binaries in source repositories by default. Publish release artifacts through GitHub Releases when appropriate, with version, target hardware, checksum, and release notes.

## Branches and pull requests

Use short, descriptive branch names, for example:

- `docs/<topic>`
- `feature/<product>-<change>`
- `fix/<product>-<issue>`

For firmware, hardware-interface, and release changes, open a pull request to `main` with a concise description and test evidence. Keep changes focused so they can be reviewed and reverted safely.

## Versioning

Use explicit release tags for shipped firmware and hardware documentation. A release must identify compatible hardware revisions and the relevant source commit.

## Review checklist

- [ ] Correct repository and product
- [ ] No secrets or customer-private data
- [ ] Hardware and firmware compatibility stated
- [ ] Build/test evidence included where applicable
- [ ] Documentation updated for changed interfaces
- [ ] Draft or unverified values clearly marked