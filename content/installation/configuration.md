# Platform Configuration

Every platform component is a Helm chart that Argo CD installs. This page explains where a component's chart version and Helm values come from, and how to change them with an override `EnvironmentConfig`.

!!! note "An override is the last resort"
    First check whether a field of your `KubeStackConfig` claim or a [platform configuration API](../platform-configuration/overview.md) covers the setting. Both are validated by the API server. An override is not validated, and it keeps its values through every platform upgrade until you remove it.

---

## How Configuration Works

`ksp up` applies two claims, `KubeStackConfig` and `KubeStackPlus`. Crossplane reconciles them continuously:

1. For every component it installs, the platform generates one `EnvironmentConfig` named `<cluster-name>-<component>-addon-env`. It holds the component's chart version and the Helm values that the platform release sets for it, filled in from your claim.
1. For every component that has such an object, the platform renders one Argo CD `Application` named `<component>`. The Application carries that chart version and those Helm values.
1. Argo CD installs the chart and keeps the component in sync.

```text
ksp up (initial install)
    ↓
KubeStackConfig + KubeStackPlus claims applied
    ↓
One generated EnvironmentConfig per component (chart version + Helm values)
    ↓            ← merged with your override EnvironmentConfig, if there is one
One Argo CD Application per component
    ↓
Argo CD deploys the component from its chart
```

`<cluster-name>` is `spec.parameters.name` of your `KubeStackConfig` claim. Object names and labels call a component an *addon*.

The generated objects belong to the platform. Do not edit them: the platform writes them again. To change a component, create an override next to its generated object.

---

## Customising Platform Configuration

An override is a second `EnvironmentConfig` for the same component. The platform merges it over the generated one, so an override holds only what you change. A component has one override: if it exists already, add your values to it.

### What an Override Must Look Like

| Part | Value | What it does |
|------|-------|--------------|
| `metadata.name` | `<cluster-name>-<component>-addon-env-override` | The objects of one component are merged in the order of their names, and the last one wins. This name sorts after the generated object, and after an object that a platform configuration API writes for the same component |
| Label `kubestack.stakater.com/config-scope` | `addon` | The platform reads only objects that carry this label |
| Label `kubestack.stakater.com/addon-name` | `<component>` | Names the component the object belongs to |
| Data key `<VARIANT>-<PLATFORM>-VALUES` | A YAML string with Helm values of the component's chart | Merged over the generated values |
| Data key `<VARIANT>-<PLATFORM>-VERSION` | A chart version (optional) | Replaces the chart version of the release |

The data keys are in upper case and follow the variant and platform of your cluster. On a `scobasic` cluster on OpenShift they are `SCOBASIC-OCP-VALUES` and `SCOBASIC-OCP-VERSION`. The generated object of the component shows the exact key names: use the same ones. It also has a `...-SPOKE-VALUES` key. Leave that key out of an override: on a `scobasic` cluster nothing reads it.

An `EnvironmentConfig` is cluster-scoped, so it has no namespace. The generated objects carry more labels than the two above; an override does not need them.

!!! warning "A wrong override is ignored without an error"
    The API server accepts any `EnvironmentConfig`, and the platform does not report an override that it cannot use. Always [verify](#step-4-verify) that your change took effect.

An override that does not follow the table has no effect, or not the effect you want:

- An override without one of the two labels, or with a component name that does not exist, is not read.
- Data keys of another variant are not read.
- With a name that sorts before the generated object, the generated values win over yours.

### How Values Are Merged

- **Maps merge key by key.** Write only the keys you change. Every other key keeps its value.
- **A list replaces the generated list as a whole.** Restate the full list. There is one exception: when every entry of the list is a map with a `name` key, in the generated object and in your override, entries are matched by `name`. An entry with a known name is merged into the existing entry. An entry with a new name is added.
- **A key set to `null` is removed** from the merged values. The chart then uses its own default for it.
- **A version key replaces the chart version.** The component stays on that version through every later platform upgrade, also when the release moves to a newer one. Remove the key as soon as you no longer need it.

The generated object holds only the values that the release sets. All other values come from the chart's own defaults, and there Helm's rules apply: maps merge, and a list replaces the default list as a whole. So restate a list in full when the generated object does not contain it.

!!! warning "The values must be a YAML map"
    Check the YAML before you apply it. A values string that is not a map, for example one that holds only comments, discards all generated values of the component. A values string that is not valid YAML stops the platform from rendering every component, not only this one, until you correct or delete the override.

### Example: Raising a Component's Memory Limit

This example raises the memory limit of the component `crossplane-function-kcl` to `12Gi`.

#### Step 1: Find the Component

List the generated objects and the overrides. The last column is the component name:

```bash
kubectl get environmentconfigs -l kubestack.stakater.com/config-scope=addon \
  -L kubestack.stakater.com/addon-name
```

Create an override only for a component that has a generated object, named `<cluster-name>-<component>-addon-env`. Check that the component has no override yet:

```bash
kubectl get environmentconfig <cluster-name>-crossplane-function-kcl-addon-env-override
```

If the override exists, add your values to it in step 2 instead of replacing it.

#### Step 2: Write the Override

Save this as `crossplane-function-kcl-override.yaml`:

```yaml
apiVersion: apiextensions.crossplane.io/v1beta1
kind: EnvironmentConfig
metadata:
  name: <cluster-name>-crossplane-function-kcl-addon-env-override
  labels:
    kubestack.stakater.com/config-scope: addon
    kubestack.stakater.com/addon-name: crossplane-function-kcl
data:
  SCOBASIC-OCP-VALUES: |
    resources:
      limits:
        memory: 12Gi
```

The chart's other `resources` values, such as the CPU limit and the requests, stay as they are.

#### Step 3: Apply

Keep the file in version control, next to your claims. Apply it with your GitOps tool, or by hand:

```bash
kubectl apply -f crossplane-function-kcl-override.yaml
```

#### Step 4: Verify

Wait a few minutes. Then read the Helm values that the component's Application carries. This is the merged result, and the only proof that the platform read your override:

```bash
kubectl get applications.argoproj.io crossplane-function-kcl -n openshift-gitops \
  -o jsonpath='{.spec.source.helm.values}'
```

```text
resources:
  limits:
    memory: '12Gi'
```

The Applications are in `openshift-gitops`, or in the namespace you set as `gitopsNamespace` in the `KubeStackPlus` claim.

Then check the object that the chart renders from the value. For this component it is a `DeploymentRuntimeConfig`:

```bash
kubectl get deploymentruntimeconfig fn-kcl-registry-access \
  -o jsonpath='{.spec.deploymentTemplate.spec.template.spec.containers[0].resources}'
```

For example:

```text
{"limits":{"cpu":"8","memory":"12Gi"},"requests":{"cpu":"500m","memory":"1Gi"}}
```

`limits.memory` must show `12Gi`. If the Application does not show your values, compare the override with [What an Override Must Look Like](#what-an-override-must-look-like).

#### Step 5: Roll Back

Delete the override:

```bash
kubectl delete environmentconfig <cluster-name>-crossplane-function-kcl-addon-env-override
```

If your GitOps tool applied the override, remove the file from the repository instead and let the tool prune the object.

The platform renders the Application again from the generated object alone, and Argo CD returns the component to the values of the release. Run the two commands of step 4 again: your values are gone from the Application, and the memory limit is back at the value of the release.

### Overrides and Platform Upgrades

A platform upgrade changes the generated objects. It never changes your overrides. Before and after every upgrade, list your overrides and read them again:

```bash
kubectl get environmentconfigs -l kubestack.stakater.com/config-scope=addon | grep -- '-addon-env-override'
```

- **A version key holds the component back.** Compare it with the version key of the generated object, and remove it when the release has reached that version.
- **Values stay in force.** A value you set keeps winning over the value of a newer release.
- **Delete the override of a component that the platform no longer installs.** The platform installs every component for which it finds an object. An override without a generated object makes it render the component's Application without a chart version, in a broken state.

---

## Discovering Available Configuration Fields

The generated object of a component shows the values the release sets and the chart version:

```bash
# List the generated objects and the overrides of all components
kubectl get environmentconfigs -l kubestack.stakater.com/config-scope=addon

# Inspect the generated object of one component
kubectl get environmentconfig <cluster-name>-<component>-addon-env -o yaml

# Example: the cert-manager component
kubectl get environmentconfig <cluster-name>-cert-manager-addon-env -o yaml
```

The values under the `...-VALUES` key are Helm values of the component's chart. A value that is not listed there comes from the chart's own defaults. The component's Application names the chart and its version in `spec.source.chart` and `spec.source.targetRevision`.

---

## Viewing Current Configuration

The Application shows what a component runs with: the chart version, and the Helm values after every override is merged in.

```bash
# Chart version in effect
kubectl get applications.argoproj.io <component> -n openshift-gitops \
  -o jsonpath='{.spec.source.targetRevision}'

# Helm values in effect
kubectl get applications.argoproj.io <component> -n openshift-gitops \
  -o jsonpath='{.spec.source.helm.values}'

# The override of a component, if there is one
kubectl get environmentconfig <cluster-name>-<component>-addon-env-override -o yaml
```

---

## Configuration Workflow

The recommended workflow for platform configuration changes:

1. **Identify the setting** — check that no claim field and no platform configuration API covers it, then find the key in the generated object of the component or in its chart
1. **Create an override** — write an `EnvironmentConfig` in your GitOps repository with only the keys you need to change
1. **Raise a pull request** — review and approve the change through your standard code review process
1. **Merge and sync** — your GitOps tool applies the override to the cluster; the platform renders the component's Application again and Argo CD syncs it
1. **Verify** — read the Helm values of the component's Application and confirm the new configuration is in effect

This workflow keeps configuration changes auditable and reversible (a Git revert removes the override), and applies them through the same review process as application changes.

---

## What's Next?

- [Platform Configuration APIs](../platform-configuration/overview.md) — Typed, validated resources for the settings they cover
- [Service Provider Guide](../service-provider-guide/getting-started.md) — Start building service offerings
- [Crossplane Integration](../integrations/crossplane.md) — How Crossplane manages platform components
- [Architecture](../architecture/architecture.md) — Understanding the platform's design
