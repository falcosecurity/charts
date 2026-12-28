# Change Log

This file documents all notable changes to Falco Talon Helm Chart. The release
numbering uses [semantic versioning](http://semver.org).

## 0.6.0 - 2026-12-27

- set a restricted `securityContext` by default for the `falco-talon` container (`allowPrivilegeEscalation: false`, all capabilities dropped, `readOnlyRootFilesystem: true`, `runAsNonRoot: true`, `seccompProfile: RuntimeDefault`). Set `securityContext` (or one of its fields) to `null` to remove it
- mount an `emptyDir` at `/tmp`, where the embedded NATS server keeps its JetStream store. It is skipped when `extraVolumeMounts` already mounts `/tmp`
- a `file` output whose `destination` is not on a mounted volume can no longer write with the read-only root filesystem: mount one with `extraVolumes` and `extraVolumeMounts`

## 0.5.1 - 2026-11-27

- render `config.notifiers.loki.customHeaders` as a map, the type Falco Talon's Loki notifier reads for `custom_headers`. The list it rendered before was ignored, so no custom header was sent

## 0.5.0 - 2026-09-19

- add `securityContext` value for the `falco-talon` container so a restricted profile (e.g. `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, `runAsNonRoot`, dropped capabilities, `seccompProfile`) can be applied
- render `podSecurityContext` in full via `toYaml` instead of only `runAsUser`/`fsGroup`, so any pod-level security context field can be set (default value unchanged)
- add `extraVolumes` and `extraVolumeMounts` values to mount additional volumes (e.g. an `emptyDir` for a writable path when running with a read-only root filesystem)

## 0.4.2 - 2026-09-02

- restart Falco Talon when rules or `config.rulesOverride` change by adding a `rules-checksum` annotation on the pod template

## 0.4.1 - 2026-06-15

- fix missing namespace in the Secret metadata

## 0.4.0 - 2025-05-02

- Allow specifying folder annotation for grafana dashboards

## 0.3.0 - 2024-02-07

- bump up version to `v0.3.0`
- fix missing usage of the `imagePullSecrets`

## 0.2.3 - 2024-12-18

- add a Grafana dashboard for the Prometheus metrics 

## 0.2.1 - 2024-12-09

- bump up version to `v0.2.1` for bug fixes

## 0.2.0 - 2024-11-26
- configure pod to not rollout on configmap change
- configure pod to rollout on secret change
- add config.rulesOverride allowing users to override config rules

## 0.1.3 - 2024-11-08

- change the key for the range over the rules files

## 0.1.2 - 2024-10-14

- remove all refs to the previous org

## 0.1.1 - 2024-10-01

- Use version `0.1.1`
- Fix wrong port for the `serviceMonitor`

## 0.1.0 - 2024-09-05

- First release