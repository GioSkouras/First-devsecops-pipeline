# Docker image SBOM and vulnerability scan

This repository demonstrates a manually triggered GitHub Actions workflow for
scanning an existing Docker image with Docker Scout. It generates an SPDX
software bill of materials (SBOM) and a SARIF vulnerability report.

The workflow scans an image; it does not build or publish one. It runs only
when started manually from the Actions tab.

## What the workflow does

1. Checks out the repository.
2. Authenticates to Docker Hub using repository secrets.
3. Pulls the selected image (defaults to `kong:latest`).
4. Runs Docker Scout to inspect vulnerabilities, recommendations, and the SBOM.
5. Uploads the SARIF and SPDX files as workflow artifacts, uploads SARIF to code
   scanning, and submits the SBOM as a dependency snapshot.

The scan does not fail solely because vulnerabilities are found. Image pull,
authentication, and workflow errors can still fail the run.

## Run a scan

1. In repository **Settings > Secrets and variables > Actions**, add:
   - `DOCKERHUB_USERNAME`
   - `DOCKERHUB_TOKEN` (a Docker Hub access token)
2. Open **Actions > SBOM/SCA Scout > Run workflow**.
3. Enter an image reference, or keep the default `kong:latest`, then start the
   workflow.
4. Open the completed run to review the code-scanning results and download the
   `sca_scout.sarif` and `sbom_scout.spdx.json` artifacts.

Use an image reference available to the runner. A mutable tag such as `latest`
can point to different image contents over time; use an image digest when you
need repeatable results.

## Example run

[View the successful SBOM/SCA scan](https://github.com/GioSkouras/First-devsecops-pipeline/actions/runs/23244610333).
The same run URL is retained in [`successful_run.txt`](successful_run.txt).

## Repository contents

```text
.
├── .github/workflows/scan.yml  # Manually triggered Docker Scout workflow
├── successful_run.txt          # Link to a successful workflow run
└── README.md                   # Project documentation
```
