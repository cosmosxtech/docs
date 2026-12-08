# CosmosX Repository Structure

## Principles

- Keep one clear purpose per repository.
- Keep cross-product documentation and shared conventions in `cosmosxtech/docs`.
- Keep organization-wide GitHub templates and the public organization profile in `cosmosxtech/.github`.
- Put product-specific source code and design assets in the product repository that owns that product.
- Create a repository when there is real source, a maintained deliverable, or a clear collaboration need. Do not create empty repositories just to fill out a directory.

## Current repositories

| Repository | Responsibility |
| --- | --- |
| [`.github`](https://github.com/cosmosxtech/.github) | Organization profile and shared GitHub configuration |
| [`docs`](https://github.com/cosmosxtech/docs) | Cross-product documentation, engineering conventions, and architecture notes |

## Future product repositories

Create product repositories when the corresponding source or design assets are ready to maintain. Use names that identify the product and repository purpose, for example:

- `<product>-firmware` — MCU firmware and build instructions
- `<product>-hardware` — schematics, PCB source, BOM, and manufacturing notes
- `<product>-examples` — integration examples and sample applications, if they are substantial enough to maintain separately

These are naming patterns, not repositories that already exist.

## What belongs where

| Asset | Preferred location |
| --- | --- |
| Cross-product architecture and interface conventions | `docs` |
| Product-specific firmware source | Product firmware repository |
| Schematic, PCB source, and BOM | Product hardware repository |
| Small usage examples | In the relevant product repository |
| Larger, independently maintained integration examples | Dedicated examples repository |
| Release binaries and firmware packages | GitHub Releases, linked to source and version |
| Secrets and private customer data | Never in public repositories |

## Relationship between documentation and product code

Product repositories should link back to the relevant documents in `docs`. When a product-specific interface changes, update both the implementation and its documentation in the same change or coordinated pull requests.

## Initial operating model

For the current small team, keep the structure deliberately simple:

1. Maintain `.github` and `docs` as the organization foundation.
2. Let the CTO identify the first firmware or hardware source repository when the source is ready to publish.
3. Avoid moving or deleting existing engineering assets until their ownership and history are understood.
4. Use tags and GitHub Releases to identify versions that are actually tested and shipped.