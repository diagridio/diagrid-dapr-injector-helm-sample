# Diagrid Dapr Injector Helm Library Chart

A Helm library chart that injects the [Diagrid D3E](https://docs.diagrid.io/dapr-open-source/d3e/) (enterprise Dapr) sidecar into your workloads at render time, with no injector webhook.

- [SAMPLE.md](SAMPLE.md): walkthrough that runs the pub/sub sample on a local kind cluster.
- [d3e-configs/README.md](d3e-configs/README.md): values templates for installing the D3E control plane in different deployment scenarios.

## Overview

The Diagrid Dapr Injector is a Helm library chart designed to inject the Dapr sidecar into your Kubernetes application workloads (e.g., Deployments, StatefulSets). This chart is based on the [dapr/dapr](https://github.com/dapr/dapr) project but functions as a library chart rather than a standalone installation.

## Prerequisites

- Kubernetes cluster
- Helm 3.x

## Installation

This chart is not intended for standalone use. Instead, incorporate it as a dependency in your existing Helm charts.

### Step 1: Add the Dependency

In your Helm chart's `Chart.yaml` file, add the following dependency:

```yaml
dependencies:
  - name: diagrid-dapr-injector
    version: 1.0.4
    repository: oci://public.ecr.aws/diagrid/d3e-charts
    alias: diagrid_dapr_injector
```

Update your Helm chart:

```bash
helm dependency update
```

### Step 2: Configure Values

In your `values.yaml` file, add any necessary overrides for the injector:

```yaml
dapr:  
  image: 
    tag: "1.16.14-d3e.5"
  ha:
    enabled: true
  controlPlaneNamespace: dapr-system
  controlPlaneTrustDomain: cluster.local

podAnnotations:
  dapr.io/enabled: "true"
  dapr.io/app-id: "myapp"
  dapr.io/app-port: "5000"
```

### Step 3: Update Workload Templates

Modify your workload templates (e.g., `templates/deployment.yaml`) to include the Dapr sidecar:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-deployment
  labels:
    app: {{ .Release.Name }}
spec:
  replicas: 1
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
      annotations:
        {{ toYaml .Values.podAnnotations | nindent 8 | trim}}
    spec:
      containers:
      - name: {{ .Chart.Name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        imagePullPolicy: {{ .Values.image.pullPolicy }}
      {{- include "diagrid.dapr.sidecar" (dict "podAnnotations" .Values.podAnnotations "helmCtx" .) | indent 6 }}
      volumes:
      {{- include "diagrid.dapr.identity-token-volume" . | indent 6 }}
      {{- if .Values.diagrid_dapr_injector.injectDaprResources }}
      {{- include "diagrid.dapr.resources-volumes" (dict "podAnnotations" .Values.podAnnotations "helmCtx" .) | indent 6 }}
      {{- end }}
```

## Configuration

The default values are defined in the library chart's `templates/_helpers.tpl` file, which ships inside the packaged chart at [charts/diagrid-dapr-injector-1.0.4.tgz](charts/diagrid-dapr-injector-1.0.4.tgz). Set the `dapr.*` values at the top level of your chart's values, not under `diagrid_dapr_injector`. The library ignores `dapr.*` values under `diagrid_dapr_injector`. Key configuration options include:

- `dapr.image`: Dapr sidecar image settings
- `dapr.controlPlaneNamespace`: Namespace for the Dapr control plane
- `dapr.controlPlaneTrustDomain`: Trust domain for the cluster
- `dapr.trustAnchors`: Root certificate that the sidecar trusts, in PEM format (see [Trust Anchors](#trust-anchors))
- `dapr.trustAnchorsSource`: Where the sidecar reads the trust anchors from when `dapr.trustAnchors` is empty: `secret` (default) or `configMap`
- `dapr.actors`: Actor service configuration
- `dapr.reminders`: Reminder service configuration
- `dapr.scheduler`: Scheduler settings
- `dapr.ha`: High availability settings
- `dapr.mtls`: mTLS configuration
- `dapr.prometheus`: Prometheus metrics settings
- `dapr.mode`: Dapr mode (standalone or kubernetes)
- `diagrid_dapr_injector.injectDaprResources`: Enable Dapr without CRDs
- `diagrid_dapr_injector.configurationFiles`: List of configuration files to be injected into the sidecar

For a complete list of configuration options, print that file from the packaged chart:

```bash
tar -xzOf charts/diagrid-dapr-injector-*.tgz diagrid-dapr-injector/templates/_helpers.tpl
```

### File-based Sidecar Logging

The daprd sidecar can write its logs to a file instead of stdout. Set the `dapr.io/log-file` annotation to the desired path. Because the sidecar runs with `readOnlyRootFilesystem: true`, the target directory must be backed by a writable volume, which you mount into the sidecar via the `dapr.io/volume-mounts-rw` annotation (`<volume-name>:<mount-path>`):

```yaml
podAnnotations:
  dapr.io/enabled: "true"
  dapr.io/app-id: "myapp"
  dapr.io/log-file: "/var/log/dapr/daprd.log"
  dapr.io/volume-mounts-rw: "dapr-logs:/var/log/dapr"
```

Declare the matching writable volume on the workload pod — the injector adds the mount to the sidecar, but you provide the volume:

```yaml
    spec:
      volumes:
      - name: dapr-logs
        emptyDir: {}
```

> Requires `diagrid-dapr-injector` 1.0.2 or later. Earlier releases either did not render `--log-file` (0.1.0) or rendered it with literal quotes that daprd could not open (1.0.1).

`diagrid-dapr-injector` 1.0.3 and later also accept these annotations. Each one adds the daprd flag of the same name:

- `dapr.io/log-outputs`
- `dapr.io/log-timestamp-format`
- `dapr.io/log-file-max-size`
- `dapr.io/log-file-max-backups`
- `dapr.io/log-file-max-age`
- `dapr.io/log-file-compression`

Only these D3E releases have the flags: 1.17.13-d3e.4 and later 1.17 releases, 1.18.3-d3e.4 and later 1.18 releases, and all 1.19 releases. Do not set these annotations with an earlier daprd, for example `1.16.14-d3e.5`, which this sample uses. That daprd does not know the flags and stops at start.

### Dapr without CRDs

This Helm library chart enables the use of Dapr without CRDs. To enable this feature, set the injectDaprResources flag to true in your values file:

```yaml
diagrid_dapr_injector:
  mode: "standalone"
  injectDaprResources: true
  configurationFiles:
    - config.yaml
```

In standalone mode, the injector automatically mounts Dapr configurations, components, HTTP endpoints, resiliencies, and subscriptions into the workload. To enable this, ensure that all necessary resource files are placed in `resources/{type}` and listed in your configuration files:

```yaml
diagrid_dapr_injector:
  configurationFiles:
    - config.yaml
```

The injector then converts these files into ConfigMaps and mounts them into the Dapr sidecar via the `--config` and `--resources-path` arguments.

You need to manually create the required ConfigMaps in the same namespace as the workload. Below are examples of how to generate ConfigMaps for different Dapr resources using the dapr.resource template.

```yaml
{{- include "dapr.resource" (dict "namespace" .Release.Namespace "files" (.Files.Glob "resources/configurations/*") "name" "dapr-configurations") }}
---
{{- include "dapr.resource" (dict "namespace" .Release.Namespace "files" (.Files.Glob "resources/components/*") "name" "dapr-components") }}
---
{{- include "dapr.resource" (dict "namespace" .Release.Namespace "files" (.Files.Glob "resources/httpendpoints/*") "name" "dapr-httpendpoints") }}
---
{{- include "dapr.resource" (dict "namespace" .Release.Namespace "files" (.Files.Glob "resources/resiliencies/*") "name" "dapr-resiliencies") }}
---
{{- include "dapr.resource" (dict "namespace" .Release.Namespace "files" (.Files.Glob "resources/subscriptions/*") "name" "dapr-subscriptions") }}
```

#### Injecting App Services in Standalone Mode

When running daprd in standalone mode, app services must be explicitly injected, as this is typically handled by the Dapr operator in Kubernetes.

To ensure proper service discovery, the name resolution component in the global configuration must be set to target Kubernetes:

```yaml
nameResolution:
  component: kubernetes
``` 

After configuring name resolution, you need to define the necessary services using the following Helm template:

```yaml
{{- include "diagrid.dapr.service" (dict "appId" "APP_ID_A" "podAnnotations" .Values.podAnnotationsPub "namespace" .Release.Namespace) }}
---
{{- include "diagrid.dapr.service" (dict "appId" "APP_ID_B" "podAnnotations" .Values.podAnnotationsSub "namespace" .Release.Namespace) }}
```


Replace APP_ID with the appropriate application ID. This ensures that Dapr can correctly resolve and communicate with the injected services.


#### Configuring Kubernetes Secret Store

When running Dapr in **Kubernetes mode**, you need to configure a secret store and explicitly reference it in your components. This is required for securely retrieving sensitive values like Redis passwords, API tokens, or connection strings from Kubernetes secrets.

##### 1. Create the Kubernetes Secret Store Component

This component tells Dapr to use Kubernetes as the secret store. Apply the following YAML in your application's namespace:

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: kubernetes-secret-store
  namespace: d3e-sample
spec:
  type: secretstores.kubernetes
  version: v1
```

In each Dapr component that needs to use secrets, add the auth.secretStore field pointing to the secret store defined above:

```yaml
auth:
  secretStore: kubernetes-secret-store
```

#### Kubernetes permissions in Non-Default Dapr namespaces

If your Dapr enabled apps are using components that fetch secrets from non-default namespaces, please follow this guide [here](https://docs.dapr.io/operations/components/component-secrets/#non-default-namespaces)


### Trust Anchors

Trust anchors are essential for verifying the authenticity of the Dapr control plane.

By default, this sidecar injector library does not require explicit trust anchor configuration when the Dapr control plane and the workload are in the same namespace. In this scenario, the sidecar reads the trust anchors from key `ca.crt` of the `dapr-trust-bundle` Secret in the workload's namespace. To read them from the ConfigMap of the same name, see [Reading the Trust Anchors from a ConfigMap](#reading-the-trust-anchors-from-a-configmap).

However, manual configuration of trust anchors is necessary when the Dapr control plane operates in a different namespace than the workload.

In this situation, you must manually supply the trust anchors to the sidecar injector through the `dapr.trustAnchors` field in your values file or Helm command.

To retrieve the trust anchors from the Dapr control plane namespace within a Kubernetes cluster, run the following command:

```bash
kubectl get secret -n dapr-system dapr-trust-bundle -o jsonpath="{.data['ca\.crt']}" | base64 -d | tee /tmp/trust-anchors.crt
```

### Passing the Trust Anchors to the Dapr Sidecar Injector

If the workload is in a different namespace than the Dapr control plane, you can pass the trust anchors to the Dapr sidecar injector by setting the `dapr.trustAnchors` field in the `values.yaml` file:


```yaml
dapr:
  trustAnchors: |
    -----BEGIN CERTIFICATE-----
    MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA5+1q1Qy9X/PvO8Vc0P9M
    ...
    -----END CERTIFICATE-----
```

Alternatively, you can pass the trust anchors via the Helm install/upgrade `set` command. For example, if you saved the trust anchors to a file `/tmp/trust-anchors.crt`, you can pass it to the Dapr sidecar injector as follows:

```bash
# also showing passing the image tag, custom control plane namespace, and the trust anchors from a file
helm template --set dapr.controlPlaneNamespace=dapr-system-3 --set "dapr.image.tag=1.16.14-d3e.5" --set-file dapr.trustAnchors=/tmp/trust-anchors.crt -n dapr-system-3 deploy-sample 
```

### Reading the Trust Anchors from a ConfigMap

> Requires `diagrid-dapr-injector` 1.0.4 or later.

By default, the sidecar reads the `DAPR_TRUST_ANCHORS` environment variable from the `dapr-trust-bundle` Secret. Some security scanners flag environment variables that come from a Secret. The trust anchors are the public root certificate of the control plane, not a secret. The D3E Dapr chart creates a `dapr-trust-bundle` ConfigMap next to the Secret, and sentry writes the same `ca.crt` to both. To read the trust anchors from that ConfigMap, set `dapr.trustAnchorsSource`:

```yaml
dapr:
  trustAnchorsSource: configMap
```

`dapr.trustAnchorsSource` accepts two values:

| Value | The sidecar reads `DAPR_TRUST_ANCHORS` from |
| --- | --- |
| `secret` (default) | Key `ca.crt` of the `dapr-trust-bundle` Secret |
| `configMap` | Key `ca.crt` of the `dapr-trust-bundle` ConfigMap |

Any other value makes the render fail. If you set `dapr.trustAnchors`, the sidecar uses that value and does not read the Secret or the ConfigMap. `dapr.trustAnchorsSource` must still be `secret` or `configMap`.

Before you choose `configMap`, check these points:

- Kubernetes reads the ConfigMap from the workload's namespace, the same as the Secret. If the workload is in a different namespace than the control plane, set `dapr.trustAnchors` instead.
- Anyone who can edit ConfigMaps in that namespace can replace the root certificate that the sidecars trust. This is often a larger group than the people who can edit Secrets. Check the RBAC of the namespace. In a full D3E install, placement, the scheduler, the operator and the sidecar injector also read this ConfigMap. So restrict who can edit it with either source.
- The ConfigMap must hold the same `ca.crt` as the Secret. Sentry writes both. Sometimes the root certificate changes in the Secret only, for example after a manual edit or with dapr-cert-manager. Then sentry finds the mismatch, creates a new self-signed root and writes it to both objects. This happens with either source. To use your own root certificate, set all three D3E chart values `dapr_sentry.tls.root.certPEM`, `dapr_sentry.tls.issuer.certPEM` and `dapr_sentry.tls.issuer.keyPEM`. The chart then writes the same `ca.crt` to both objects. Before you switch, compare the two. This command prints nothing when they match:

```bash
diff \
  <(kubectl get secret -n dapr-system dapr-trust-bundle -o jsonpath="{.data['ca\.crt']}" | base64 -d) \
  <(kubectl get configmap -n dapr-system dapr-trust-bundle -o jsonpath="{.data['ca\.crt']}")
```

Replace `dapr-system` with your control-plane namespace (`d3e-sample` in this sample).

After a change to the root certificate, restart the workloads, for example with `kubectl rollout restart deployment -n <namespace>`. Kubernetes reads `DAPR_TRUST_ANCHORS` from the Secret or the ConfigMap only when the container starts, and daprd does not reload it. Until a pod restarts, its sidecar trusts the old root.

To try this option with the sample, run `make sample-standalone-no-crds-trust-anchors-configmap` in place of `make sample`.

### Configurable Sentry Service Account Token Automount

D3E (including `1.16.14-d3e.5`, the version this sample uses) lets you manage service account tokens for the Dapr Sentry component:
- **`global.rbac.sentry.serviceAccount.automount`**: Controls whether the service account token is automatically mounted.
- **`global.rbac.sentry.serviceAccount.create`**: Determines whether a service account is created (replaces the deprecated `createServiceAccount` field).

#### Behavior When Automount Is Disabled
When `global.rbac.sentry.serviceAccount.automount` is set to `false`:
- A Kubernetes ServiceAccount (KSA) is created with `automountServiceAccountToken=false`.
- A corresponding secret is created with the default name `dapr-sentry-token`.
- You can override the service account name using `global.rbac.sentry.serviceAccount.name`.

To enable Kubernetes API access for Sentry, include the following volume mounts in your `values.yaml`:

```yaml
extraVolumeMounts:
  sentry:
    - name: kube-api-access
      mountPath: /var/run/secrets/kubernetes.io/serviceaccount
      readOnly: true
extraVolumes:
  sentry:
    - name: kube-api-access
      secret:
        secretName: dapr-sentry-token
```

#### Example Configuration
An example configuration for a standalone D3E deployment with automount disabled is available at:
- [d3e-configs/standalone-no-crds-automount-sentry-disabled.yaml](https://github.com/diagridio/diagrid-dapr-injector-helm-sample/blob/main/d3e-configs/standalone-no-crds-automount-sentry-disabled.yaml)

### D3E Configuration Templates

For complex D3E deployments, this project includes configuration templates in the `d3e-configs/` directory:

- **`minimal-with-crds.yaml`**: Basic deployment with CRDs and cluster-wide RBAC
- **`standalone-no-crds.yaml`**: Standalone mode without CRDs (namespaced RBAC only)
- **`standalone-no-crds-automount-sentry-disabled.yaml`**: Standalone mode without CRDs and with Sentry automount disabled
- **`d3e-with-crds-no-cluster-roles.yaml`**: Hybrid approach with CRDs but namespaced RBAC

These templates help simplify the complex Helm values required for different deployment scenarios. See `d3e-configs/README.md` for detailed usage instructions and configuration comparisons.

## Support

For issues, feature requests, or questions, please file an issue in this repository's [GitHub issues](https://github.com/diagridio/diagrid-dapr-injector-helm-sample/issues).

## Software License Agreement

By using D3E in your applications you are agreeing to comply with the Diagrid D3E Software License Agreement as described [here](https://diagrid.ws/d3e-eula).