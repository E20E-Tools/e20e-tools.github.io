# e20e-tools.github.io

Keeps old links working after `E20E-Tools/ea-hub-selfhost` was renamed `E20E-Tools/E20E-Hub`.

- `/ea-hub-selfhost/index.yaml`: a copy of the Helm repository index from `/E20E-Hub/index.yaml`, so servers
  installed with the old Helm repository URL keep finding new versions. The chart URLs inside point at `/E20E-Hub/`.
- `404.html`: sends any other `/ea-hub-selfhost/...` page to the same path under `/E20E-Hub/`.
- `.github/workflows/mirror-index.yml` refreshes the copy every hour.