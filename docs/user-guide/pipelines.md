# Pipelines

A pipeline is a user-defined workflow for executing a set of pre-commit and/or post-commit jobs.

A pipeline coordinates validation, workflows, and container steps before and after a commit—similar to GitHub Actions and GitLab pipelines—adapted for EDA's transaction model.

A `PipelineDefinition` custom resource defines a pipeline. When you commit a transaction that matches a definition, EDA runs the pipeline.

## Key concepts

| Term {: .nowrap} | Description |
| ----------- | ------------------------ |
| `PipelineDefinition` | The resource that defines a pipeline, including specifications for triggers, jobs, environment, and execution target. |
| `TransactionPipelineRunner` | One runner per transaction; coordinates all pipelines that matched your commit. |
| `PipelineRun` | One run of a `PipelineDefinition`. |
| `job` | A unit of work defined in a `PipelineDefinition`, examples include workflow jobs, pod jobs, or reusable pipeline jobs. |

## PipelineDefinition structure

A `PipelineDefinition` resource has these main sections:

| Section {: .nowrap} | Required | Purpose |
| --------- | ---------- | --------- |
| `description` | No | A short description of what the pipeline does. |
| `enabled` | No | When `false`, the definition is not validated or eligible to run. The default is `false`; set to `true` to activate the pipeline. |
| `triggers` | Yes | When the pipeline runs (`resourceTrigger` or `workflowCall`). |
| `transaction` | No | Inputs extracted from changed CRs in the triggering transaction. |
| `rollback` | No | Defines rollback behavior. |
| `env` | No | Environment variables for all jobs. |
| `jobs` | Yes | The work to perform—workflow jobs, pod jobs, transaction jobs, or reusable pipeline jobs. |

/// details | Example of a PipelineDefinition resource

```yaml
apiVersion: core.eda.nokia.com/v1
kind: PipelineDefinition
metadata:
  labels:
    eda.nokia.com/bootstrap: 'true'
    eda.nokia.com/resourcetype: deployimage-pipeline-definition
  name: deployimage-pipeline
  namespace: eda-system
spec:
  enabled: false
  env:
    - name: IS_GNOI
      value: 'false'
    - name: IS_ZTP
      value: 'true'
    - name: DRAIN_WAIT_FOR
      value: '60'
    - name: WAIT_FOR_CONVERGENCE
      value: '90'
  jobs:
    - name: validate-deploy-env
      outputs:
        - name: isgnoi
          value: ${{ steps.validate.outputs.isgnoi }}
        - name: isztp
          value: ${{ steps.validate.outputs.isztp }}
      runsIn: eda-toolbox
      steps:
        - id: validate
          run: |
            case "$IS_GNOI" in
              true|false) ;;
              *) echo "IS_GNOI must be 'true' or 'false'" >&2; exit 1 ;;
            esac
            case "$IS_ZTP" in
              true|false) ;;
              *) echo "IS_ZTP must be 'true' or 'false'" >&2; exit 1 ;;
            esac
            if [ "$IS_GNOI" = "$IS_ZTP" ]; then
              echo "exactly one of isgnoi and isztp must be 'true'" >&2
              exit 1
            fi
            echo "isgnoi=$IS_GNOI" >> "$EDAPL_OUTPUT"
            echo "isztp=$IS_ZTP" >> "$EDAPL_OUTPUT"
            validate_wait() {
              case "$2" in
              ''|*[!0-9]*)
              echo "$1 must be a non-negative integer number of seconds" >&2
              exit 1
              ;;
              esac
            }
            validate_wait DRAIN_WAIT_FOR "$DRAIN_WAIT_FOR"
            validate_wait WAIT_FOR_CONVERGENCE "$WAIT_FOR_CONVERGENCE"
    - name: pre-check-interfaces
      needs:
        - validate-deploy-env
      with:
        - name: spec
          value:
            nodes: ${{ transaction.inputs.nodes }}
      workflow:
        group: interfaces.eda.nokia.com
        kind: CheckInterfaces
        version: v1
    - name: pre-check-bgp
      needs:
        - validate-deploy-env
      with:
        - name: spec
          value:
            nodes: ${{ transaction.inputs.nodes }}
      workflow:
        group: protocols.eda.nokia.com
        kind: CheckDefaultBgpPeers
        version: v2
    - name: pre-check-isl-ping
      needs:
        - validate-deploy-env
      with:
        - name: spec
          value:
            addressFamily: DualStack
            count: 10
            timeoutSeconds: 10
      workflow:
        group: fabrics.eda.nokia.com
        kind: IslPing
        version: v1
    - name: pre-check-system-ping
      needs:
        - validate-deploy-env
      with:
        - name: spec
          value:
            addressFamily: DualStack
            count: 10
            nodes: ${{ transaction.inputs.nodes }}
            timeoutSeconds: 10
      workflow:
        group: routing.eda.nokia.com
        kind: SystemPing
        version: v1
    - env:
        - name: NODES
          value: ${{ transaction.inputs.nodes }}
      name: prepare-drain
      needs:
        - pre-check-system-ping
        - pre-check-isl-ping
        - pre-check-bgp
        - pre-check-interfaces
      outputs:
        - name: drainName
          value: ${{ steps.prepare.outputs.drainName }}
        - name: defaultRouters
          value: ${{ steps.prepare.outputs.defaultRouters }}
      runsIn: eda-toolbox
      steps:
        - id: prepare
          run: >
            set -e

            NODES_JSON=$(printf '%s\n' "$NODES" | jq -Rc 'split(" ")')

            ROUTERS=$(edactl -n "$EDAPL_TRANSACTION_NAMESPACE" get
            defaultrouters.routing.eda.nokia.com -f spec.node --eql "spec.node
            in $NODES_JSON" -o json)

            DEFAULT_ROUTERS=$(printf '%s\n' "$ROUTERS" | jq -sc
            '[.[].metadata.name]')

            echo "drainName=pipeline-${EDAPL_PIPELINE_ID}-drain" >>
            "$EDAPL_OUTPUT"

            echo "defaultRouters=$DEFAULT_ROUTERS" >> "$EDAPL_OUTPUT"
    - if: ${{ needs.prepare-drain.outputs.defaultRouters != '[]' }}
      name: apply-drain
      needs:
        - prepare-drain
      transaction:
        resources:
          - gvk:
              group: routing.eda.nokia.com
              kind: Drain
              version: v1
            metadata:
              name: ${{ needs.prepare-drain.outputs.drainName }}
            operation: create
            spec:
              defaultRouters: ${{ fromJSON(needs.prepare-drain.outputs.defaultRouters) }}
              enabled: true
    - if: |-
        ${{ !cancelled() && needs.prepare-drain.outcome == 'Success' &&



            (needs.prepare-drain.outputs.defaultRouters == '[]' || needs.apply-drain.outcome == 'Success') }}
      name: wait-for-drain
      needs:
        - prepare-drain
        - apply-drain
      runsIn: eda-toolbox
      steps:
        - if: ${{ needs.apply-drain.outcome == 'Success' }}
          run: sleep "$DRAIN_WAIT_FOR"
    - if: ${{ needs.validate-deploy-env.outputs.isztp == 'true' }}
      name: set-ztp
      needs:
        - wait-for-drain
        - validate-deploy-env
      with:
        - name: spec
          value:
            autoBoot: true
            nodes: ${{ transaction.inputs.nodes }}
      workflow:
        group: os.eda.nokia.com
        kind: ZTP
        version: v1
    - if: >-
        ${{ always() && needs.wait-for-drain.outcome == 'Success' &&
        (needs.validate-deploy-env.outputs.isgnoi == 'true' ||
        needs.set-ztp.outcome == 'Success') }}
      name: put-maintenance
      needs:
        - wait-for-drain
        - set-ztp
        - validate-deploy-env
      transaction:
        resources:
          - forEach:
              - as: node
                list: ${{ transaction.inputs.nodes }}
            gvk:
              group: core.eda.nokia.com
              kind: TopoNode
              version: v1
            metadata:
              name: ${{ each.node }}
            operation: patch
            patch:
              - op: replace
                path: /spec/npp/mode
                value: maintenance
    - env:
        - name: NODEPROFILES
          value: ${{ transaction.inputs.nodeprofiles }}
      if: ${{ needs.validate-deploy-env.outputs.isgnoi == 'true' }}
      name: extract-nodeprofile
      needs:
        - wait-for-drain
        - put-maintenance
        - validate-deploy-env
      outputs:
        - name: nodeProfile
          value: ${{ steps.getName.outputs.nodeProfile }}
      runsIn: eda-toolbox
      steps:
        - id: getName
          run: >
            NODEPROFILE=$(echo $NODEPROFILES | jq -Rc 'split(" ")' | jq -r
            '.[0]')

            echo "nodeProfile=$NODEPROFILE" >> $EDAPL_OUTPUT
    - if: ${{ needs.validate-deploy-env.outputs.isgnoi == 'true' }}
      name: load-image
      needs:
        - put-maintenance
        - extract-nodeprofile
        - validate-deploy-env
      with:
        - name: spec
          value:
            nodeProfile: ${{ needs.extract-nodeprofile.outputs.nodeProfile }}
            nodes: ${{ transaction.inputs.nodes }}
            options:
              activate: true
              force: false
      workflow:
        group: os.eda.nokia.com
        kind: LoadImage
        version: v1
    - name: reboot-and-wait
      needs:
        - commit
      with:
        - name: spec
          value:
            drains:
              skip: true
            nodes: ${{ transaction.inputs.nodes }}
            options:
              reconnectionTimeoutSeconds: 1800
            prompts:
              skip: true
      workflow:
        group: components.eda.nokia.com
        kind: Reboot
        version: v2
    - description: wait for config to converge after reboot
      name: wait-for-convergence
      needs:
        - reboot-and-wait
      runsIn: eda-toolbox
      steps:
        - run: sleep "$WAIT_FOR_CONVERGENCE"
    - allowFailure: true
      compareWith: pre-check-interfaces
      name: post-check-interfaces
      needs:
        - wait-for-convergence
      with:
        - name: spec
          value:
            nodes: ${{ transaction.inputs.nodes }}
      workflow:
        group: interfaces.eda.nokia.com
        kind: CheckInterfaces
        version: v1
    - allowFailure: true
      compareWith: pre-check-isl-ping
      name: post-check-isl-ping
      needs:
        - post-check-interfaces
      with:
        - name: spec
          value:
            addressFamily: DualStack
            count: 10
            timeoutSeconds: 10
      workflow:
        group: fabrics.eda.nokia.com
        kind: IslPing
        version: v1
    - allowFailure: true
      compareWith: pre-check-bgp
      name: post-check-bgp
      needs:
        - post-check-isl-ping
      with:
        - name: spec
          value:
            nodes: ${{ transaction.inputs.nodes }}
      workflow:
        group: protocols.eda.nokia.com
        kind: CheckDefaultBgpPeers
        version: v2
    - allowFailure: true
      compareWith: pre-check-system-ping
      name: post-check-system-ping
      needs:
        - post-check-interfaces
        - post-check-bgp
      with:
        - name: spec
          value:
            addressFamily: DualStack
            count: 10
            nodes: ${{ transaction.inputs.nodes }}
            timeoutSeconds: 10
      workflow:
        group: routing.eda.nokia.com
        kind: SystemPing
        version: v1
    - if: ${{ always() && needs.put-maintenance.outcome == 'Success' }}
      name: remove-maintenance
      needs:
        - put-maintenance
        - post-check-system-ping
        - post-check-isl-ping
        - post-check-bgp
        - post-check-interfaces
      transaction:
        resources:
          - forEach:
              - as: node
                list: ${{ transaction.inputs.nodes }}
            gvk:
              group: core.eda.nokia.com
              kind: TopoNode
              version: v1
            metadata:
              name: ${{ each.node }}
            operation: patch
            patch:
              - op: replace
                path: /spec/npp/mode
                value: normal
    - if: ${{ needs.validate-deploy-env.outputs.isztp == 'true' }}
      name: unset-ztp
      needs:
        - remove-maintenance
        - validate-deploy-env
      with:
        - name: spec
          value:
            autoBoot: false
            nodes: ${{ transaction.inputs.nodes }}
      workflow:
        group: os.eda.nokia.com
        kind: ZTP
        version: v1
    - if: ${{ always() && needs.apply-drain.outcome == 'Success' }}
      name: remove-drain
      needs:
        - prepare-drain
        - apply-drain
        - remove-maintenance
        - unset-ztp
      transaction:
        resources:
          - gvk:
              group: routing.eda.nokia.com
              kind: Drain
              version: v1
            metadata:
              name: ${{ needs.prepare-drain.outputs.drainName }}
            operation: delete
  transaction:
    inputs:
      - description: get nodes field from toponodes
        extract: metadata.name
        gvk:
          group: core.eda.nokia.com
          kind: TopoNode
          version: v1
        name: nodes
        required: true
        type:
          - Update
      - description: get nodeProfile field from toponodes
        extract: spec.nodeProfile
        gvk:
          group: core.eda.nokia.com
          kind: TopoNode
          version: v1
        name: nodeprofiles
        required: true
        type:
          - Update
  triggers:
    events:
      resourceTrigger:
        - fields:
            - spec.version
            - spec.nodeProfile
          gvk:
            group: core.eda.nokia.com
            kind: TopoNode
            version: v1
          type:
            - Update


```

///

### Pipeline triggers

Triggers define when a `PipelineDefinition` runs. A trigger can be a resource trigger (`resourceTrigger`) or a workflow call `workflowCall`.

#### Resource trigger (`resourceTrigger`)

A resource trigger runs a pipeline when a transaction changes matching custom resources.

| Field {: .nowrap} | Setting |
| ------- | -------------- |
| `type` | **Required**—a list of one or more of `Create`, `Update`, and `Delete`. |
| `gvk` | Group, version, and kind. **Required**—an empty GVK is never matched. |
| `fields` | Dot-delimited paths (for example, `spec.version`). All listed fields must change. Omit to match any change to the GVK. |
| `labels` | Label selectors. All must match. Omit to skip label checks. |

Within one trigger, field and label conditions are combined with **AND**. Multiple triggers on the same definition are combined with **OR**.

**Example — match when either field changes (OR):**

```yaml
triggers:
  events:
    resourceTrigger:
      - type: [Update]
        gvk: { group: core.eda.nokia.com, version: v1, kind: TopoNode }
        fields: [spec.version]
      - type: [Update]
        gvk: { group: core.eda.nokia.com, version: v1, kind: TopoNode }
        fields: [spec.profile]
```

**Example — match when both fields change (AND):**

```yaml
triggers:
  events:
    resourceTrigger:
      - type: [Create, Update]
        gvk: { group: core.eda.nokia.com, version: v1, kind: TopoNode }
        fields: [spec.version, spec.profile]
```

One transaction can match multiple `PipelineDefinition` resources, even across namespaces. All matches run under one `TransactionPipelineRunner`. While a definition is running, a new run of the same definition triggered by another transaction is queued in the **WaitingToStart** state until the current run finishes. By default, a queued run fails if it waits for more than 60 minutes.

/// admonition | Note
    type: subtle-note
Pipelines are not run for dry-run transactions.
///

#### Reusable pipeline (`workflowCall`)

With a `workflowCall` trigger, another pipeline invokes this definition with `uses`.
Reusable pipelines can be nested up to 10 levels deep. If a referenced `PipelineDefinition` is missing, the caller is marked invalid with a **missing dependencies** error, and is automatically re-validated when the missing definition is created.

The `workflowCall` type defines the contract between caller and callee:

- inputs: parameters the caller must/may provide, types (`String`, `Number`, `Boolean`), `required`, `isArray`, `default`
- outputs: values the callee produces, each with a type/value expression.

```yaml
spec:
  enabled: true
  triggers:
    workflowCall:
      inputs:
        - name: namespace
          description: 'namespace'
          required: true
          inputType: String
        - name: nodeSelector
          description: 'Node selector'
          required: true
          inputType: String
        - name: nodes
          description: 'nodes whose BGP peers to check'
          required: true
          inputType: String
          isArray: true
        - name: waitFor
          description: 'wait for'
          required: true
          inputType: Number
        - name: status
          description: 'serialized status to compare with'
          required: false
          inputType: String
      outputs:
        - name: synced
          outputType: Boolean
          outputValue: ${{ jobs.wait-for-node.outputs.waitStatus }}
```

/// admonition | Note
    type: subtle-note

Manual **dispatch** triggers (for manually starting a pipeline with inputs) are currently not supported.

///

### Transaction inputs

Under `transaction.inputs`, define named values to extract from custom resources in the triggering transaction. Reference them in jobs with `${{ transaction.inputs.<name> }}`.

Each input specifies:

| Field {: .nowrap} | Purpose |
| ------- | --------- |
| `name` | The unique name of the input |
| `type` | The resource change types (Create, Update, Delete) from which to extract fields. Omit to select all change types |
| `gvk` | Which CRs in the transaction to read |
| `extract` | Dot-delimited field path (for example, `metadata.name`) |
| `required` | If `true`, the pipeline fails if no value is found and no `default` is set |
| `default` | Value to use when extraction yields nothing |

When multiple CRs match the input's GVK, EDA collects all extracted values into a list.

### Rollback behavior ###

<!-- EDA-6863, EDA-6866 -->

When a pipeline run fails or is cancelled, EDA can undo the changes the run made. You control this with the optional `spec.rollback` section.

Rollback can undo three kinds of change:

- **Transaction jobs.** Each transaction job that committed is reverted with its own revert transaction. This is automatic.
- **The triggering transaction.** This is the transaction that started the pipeline (the built-in `commit` job). This is automatic.
- **Anything else, with your own rollback job.** Changes made in other ways, for example a `runsIn` step that runs `edactl` to change a resource, are not reverted by `automatic` mode, because EDA does not know how to undo them. To undo them, use `mode: custom` and add a `runsIn` rollback job whose steps reverse the change (see [Rollback jobs](#rollback-jobs-custom-mode)). Where you can, make the change a transaction job instead, so rollback handles it for you.

#### When rollback runs

| What happened | Was the triggering transaction committed? | What rollback does (default, automatic mode) |
|---|---|---|
| A pre-commit job failed | No | Reverts the pre-commit transaction jobs that committed. |
| The commit was rejected | No | Reverts the pre-commit transaction jobs that committed. |
| A post-commit job failed | Yes | Reverts post-commit transaction jobs, then the triggering transaction, then pre-commit transaction jobs. |
| The run was cancelled | Depends on when you cancel; see [Canceling pipeline runs](#canceling-pipeline-runs) | Same as the rows above for the phase the run was in. |

A job that fails with `allowFailure: true` does not fail the run, so it does not start rollback.

Rollback only applies to pipelines that have at least one job with `commit` in its `needs`. A pipeline without a commit dependency runs entirely after the commit and never rolls back. If you add a `rollback` section to such a pipeline, the definition is rejected with: `rollback requires a forward job with a commit dependency`.

Each revert is submitted as a separate transaction by the user `pipeline`, with `force` set and pipelines skipped, so a revert never triggers another pipeline run.

#### Rollback settings

The `rollback` section is optional. If you leave it out, the pipeline uses `mode: automatic`, `revertCommit: true` and `timeoutMinutes: 30`. These are the settings:

- `timeoutMinutes` (optional): the time allowed for the whole rollback phase. The default is 30 minutes. This is separate from the timeout of regular jobs (default 240 minutes).
- `mode` (optional): how rollback runs. If you don't set it, it is `custom` when `jobs` is set, and `automatic` otherwise.
     - `automatic` (the default): every transaction job that committed is reverted in reverse order. Post-commit transaction jobs are reverted first, then the triggering transaction (the built-in `commit` job, if `revertCommit` is `true`), then the pre-commit transaction jobs. This includes transaction jobs inside reusable pipelines called with `uses`.
     - `custom`: runs only the rollback jobs you define under `spec.rollback.jobs`. No transaction job is reverted on its own: only the transaction jobs you name in a `revert` list are reverted, and only your `runsIn` rollback jobs run. The triggering transaction is still reverted, unless you set `revertCommit: false`.
     - `none`: when a pre-commit or post-commit job fails (and `allowFailure` is not `true`), no rollback happens. Resources created or changed by transaction jobs stay in place, and you must clean them up manually.
 - `revertCommit` (optional, `true` or `false`): whether the triggering transaction is reverted. The default is `true`, or `false` when `mode` is `none`. `mode: none` cannot be combined with `revertCommit: true`; the definition is rejected with `rollback mode none cannot revert the shared commit`.
 - `jobs`: the rollback jobs. Only allowed, and required, when `mode` is `custom`. Set under `spec.rollback.jobs`, not under `spec.jobs`. A rollback job is a `revert` job or a `runsIn` job (see below). Workflow, transaction and reusable (`uses`) jobs are not supported.
 - `revert`: inside a rollback job, the list of transaction jobs from `spec.jobs` to revert during the rollback phase.

#### Rollback jobs (custom mode)

Define rollback jobs under `spec.rollback.jobs`, not under `spec.jobs`. A rollback job is one of:

- A **revert job**: sets `revert` to a list of forward transaction job names. A revert job has no steps or other execution fields.
- A **`runsIn` job**: runs steps in `eda-toolbox` or `eda-testman`. This is how you undo anything `revert` cannot: a resource changed by `edactl` in a forward step, a change made by a workflow, or an external system. It is also the place for a notification. A `runsIn` rollback job has the same fields as a forward `runsIn` job (`steps`, `env`, `timeoutMinutes`, `if`).

Workflow jobs, transaction jobs and reusable pipeline jobs (`uses`) are not allowed in rollback. Trying one is rejected with `transaction, workflow and reusable jobs are not allowed in rollback`.

Rules for `revert`:

- Each name must be a transaction job in `spec.jobs` of the same definition. Transaction jobs inside a reusable pipeline cannot be named.
- You cannot list `commit`. Whether the triggering transaction is reverted is controlled only by `revertCommit`.
- Each transaction job can be listed in only one revert job.

Rollback job names must not be `commit` and must not repeat a name used in `spec.jobs`.

`needs` in a rollback job works as follows:

 **Another rollback job:** the job waits for that rollback job to finish, as in forward jobs.

- **`commit`:** the job runs after the triggering transaction has been reverted (or kept). A rollback job without `commit` in its `needs` runs before that.
- **A forward job** (from `spec.jobs`): this does not change the order. It is a condition: the rollback job runs only if that forward job succeeded. If the forward job failed, was cancelled or was skipped, the rollback job is skipped. Leave it out if you want the revert to be attempted in every case; a revert of a job that committed nothing simply reports that there was nothing to revert.

#### Several pipelines on the same transaction

One transaction can start several pipeline definitions. They share one runner and one triggering transaction. If **any** of them sets `mode: none` or `revertCommit: false`, the triggering transaction is kept for all of them. Each definition's own transaction jobs are still reverted according to that definition's `mode`. The runner status lists the definitions that kept the commit under `rollbackStatus.policy.preservedBy`.

#### Checking the rollback result

The runner status shows two separate results:

- `forwardOutcome`: how the pipeline run itself ended (for example `Failed` or `Cancelled`). Rollback does not change it.
- `rollbackStatus.state`: `NotStarted` (the run succeeded), `Disabled` (rollback is off for this run), `Running`, `Succeeded`, `Failed`, or `Incomplete` (some reverts could not be completed).

#### Examples

Keep the triggering transaction, but revert all transaction jobs:

```yaml
 spec:
   rollback:
     revertCommit: false
```

Revert nothing; leave all changes in place for manual cleanup:

```yaml
 spec:
   rollback:
     mode: none
```

Revert only selected transaction jobs (custom mode). In this example, `remove-drain` and `remove-maintenance` are post-commit transaction jobs. If the run fails, only these two are reverted, each only if it succeeded. Because `revertCommit` is not set, the triggering transaction is reverted too:

```yaml
 spec:
   jobs:
     - name: remove-drain
       needs: [commit]
       transaction:
         resources:
           - gvk: {group: routing.eda.nokia.com, version: v1, kind: Drain}
             operation: delete
             metadata:
               name: maintenance-drain
     - name: remove-maintenance
       needs: [commit]
       transaction:
         resources:
           - gvk: {group: core.eda.nokia.com, version: v1, kind: TopoNode}
             operation: patch
             forEach:
               - as: node
                 list: ${{ transaction.inputs.nodes }}
             metadata:
               name: ${{ each.node }}
             patch:
               - op: replace
                 path: /spec/npp/mode
                 value: normal
     # ... post-checks that can fail ...
   rollback:
     mode: custom
     jobs:
       - name: undo-remove-drain
         timeoutMinutes: 5
         needs: [remove-drain]
         revert: [remove-drain]
       - name: undo-remove-maintenance
         timeoutMinutes: 5
         needs: [remove-maintenance]
         revert: [remove-maintenance]
```

Revert a transaction job and also undo a change that a `runsIn` job made with `edactl`. `put-maintenance` is a transaction job, so `revert` handles it. `notify-start` is a `runsIn` job that created a resource with `edactl`, so the `undo-notify` rollback job deletes it. Each rollback job runs only if its forward job succeeded:

```yaml
 spec:
   jobs:
     - name: put-maintenance
       transaction:
         resources:
           - gvk: {group: core.eda.nokia.com, version: v1, kind: TopoNode}
             operation: patch
             forEach:
               - as: node
                 list: ${{ transaction.inputs.nodes }}
             metadata:
               name: ${{ each.node }}
             patch:
               - op: replace
                 path: /spec/npp/mode
                 value: maintenance
     - name: notify-start
       runsIn: eda-toolbox
       steps:
         - run: edactl -n $EDAPL_TRANSACTION_NAMESPACE create -f /tmp/pipeline-note.yaml
     - name: reboot
       needs: [commit]
       runsIn: eda-toolbox
       steps:
         - run: echo reboot
   rollback:
     mode: custom
     jobs:
       - name: undo-put-maintenance
         needs: [put-maintenance]
         revert: [put-maintenance]
       - name: undo-notify
         needs: [notify-start]
         runsIn: eda-toolbox
         steps:
           - run: edactl -n $EDAPL_TRANSACTION_NAMESPACE delete configmaps.v1 pipeline-note
```

To also run a step after the triggering transaction has been reverted, for example a notification, add a `runsIn` rollback job with `needs: [commit]`:

```yaml
       - name: notify
         needs: [commit]
         runsIn: eda-toolbox
         steps:
           - run: echo "rollback finished"
```

### Jobs

A `PipelineDefinition` is made up of one or more `jobs`, which run in parallel by default. To run jobs sequentially, you can define dependencies on other jobs using the `jobs.<name>.needs` keyword.
An EDA built-in job named `commit` exists, allowing jobs to execute themselves pre- and post-commit.

Declare a `list` of jobs under `spec.jobs`. Each item in the `list` requires a unique `name` field.

#### Job types

| Job type {: .nowrap} | How EDA runs it |
| ---------- | ----------------- |
| Workflow | Set `workflow` (GVK) and `with` for the workflow spec. |
| Pod | Set `runsIn` or `container`, plus `steps`. |
| Transaction | Set `transaction` with `dryRun`, `force`, and an ordered `resources` list.|
| Reusable pipeline | Set `uses` to another `PipelineDefinition` with a `workflowCall` trigger. |

A job uses only one of `workflow`, `runsIn`/`container`, `transaction` or `uses`— they are mutually exclusive. A job that sets `uses` cannot also define `steps` or `outputs`.

A `transaction` job cannot combine `transaction` with `workflow`, `uses`, `runsIn`, `container`, `steps`, `with`, `compareWith`, or `outputs`. It supports the usual job-level `if`, `needs`, `timeoutMinutes`, and `allowFailure`.

/// admonition | Note
    type: subtle-note

A **container** job is currently in alpha state and not supported.
Container jobs (custom container.image) and runsIn jobs both run a sequence of steps in a pod. Each step may set shell to sh or bash; when omitted, the default is */bin/sh*.
///

#### Job fields

Each job has the following fields:

| Field {: .nowrap} | Purpose |
| ------- | --------- |
| `name` | Unique identifier for the job. `needs`, `compareWith` and expressions refer to this name. |
| `description` | A short description of the job. |
| `compareWith` | The `name` of an earlier job running the same `workflow` to compare results against, typically pre/post `commit` |
| `needs` | Jobs that must finish first. Include `commit` for post-commit jobs. |
| `if` | Run the job only when this expression is true. |
| `env` | Job-level environment variables, overriding global values. |
| `with` | A `name` / `value` of inputs provided in either `workflow` or `uses` type jobs. |
| `outputs` | Values downstream jobs read with `${{ needs.<job>.outputs.<key> }}`. |
| `timeoutMinutes` | Job timeout in minutes (default 240). |
| `allowFailure` | When `true`, a failed job does not stop the pipeline; dependents still run. |

/// tab | workflow job

```yaml
  jobs:
    - name: pre-check-interfaces
      workflow:
        group: interfaces.eda.nokia.com
        version: v1
        kind: CheckInterfaces
      with:
        - name: spec
          value:
            nodes: ${{ transaction.inputs.nodes }}
```

///
/// tab | runsIn job

```yaml
  jobs:
    - name: put-maintenance
      runsIn: eda-toolbox
      env:
        - name: NODES
          value: ${{ transaction.inputs.nodes }}
      steps:
        - id: resetMode
          run: |
            edactl -n $EDAPL_TRANSACTION_NAMESPACE patch toponodes.core.eda.nokia.com $NODES \
              -p '[{"op": "replace", "path": "/spec/npp/mode", "value": "maintenance"}]'
```

///

/// tab | container job

```yaml
  jobs:
    - name: container-job
      container:
        image: example.registry/test-tools:latest
        env:
          - name: ENV_VAR_1
            value: value1
          - name: ENV_VAR_2
            value: value2
      steps:
        - name: step1
          shell: bash # sh, bash
          run: |
            echo "Running step 1"
        - name: step2
          shell: sh # sh, bash
          run: |
            echo "Running step 2"
```
///

/// tab | reusable pipeline

```yaml
  jobs:
    - name: reboot-and-wait
      uses: wait-for-node-pipeline
      with:
        - name: namespace
          value: "eda"
        - name: nodeSelector
          value: ""
        - name: nodes
          value: ${{ transaction.inputs.nodes }}
        - name: waitFor
          value: 10
```

///

#### Transaction jobs

<!-- EDA 6713 -->
A transaction job resolves an ordered list of resource templates and submits one ConfigEngine (CE) transaction. Resources may use different GVKs. All changes use the pipeline job’s **execution namespace**, including jobs inside reusable definitions.

A transaction job has the following fields:

| Field {: .nowrap} | Description |
| --- | --- |
| `dryRun` | Set to `true` to enable the dry-run flag; the default is `false`. |
| `force` | Set to `true` to force the transaction. |
| `resources` | An ordered list of resource templates; together, they produce a single transaction. Each entry may use a different GVK. Namespace is always `$EDAPL_TRANSACTION_NAMESPACE`. |

Each resource in `resources` context includes the following fields:

| Field {: .nowrap} | Description |
| --- | --- |
| `gvk` | Group, version, and kind of the resource. |
| `operation` | One of `create`1, `update`, `apply`, `delete`, or `patch` (lowercase). |
| `forEach` | Optional. Up to three ordered bindings (see [forEach](#foreach-bindings-for-transaction-resources)). |
| `metadata` | `name` (required, non-empty string). Optional `labels` and `annotations` as string maps. Do not supply `namespace`, even empty or null. Whole-metadata expressions and other metadata keys are rejected, except as noted for `patch`/`delete`. |
| `spec` | Required for `create`, `update`, and `apply`; mutually exclusive with `patch`. |
| `patch` | Required for `patch`. Non-empty array of RFC 6902-style operations (`op`, `path`, `value` where required). Mutually exclusive with `spec`. |

/// admonition | Note
    type: subtle-note

`apply` creates an absent resource or replaces an existing resource.
`update` requires an existing resource.

///

For `operations`, settings can be:

| Operation | Required payload | `metadata` fields |
| --- | --- | --- |
| `create` | `spec` object | `name`, `labels`, `annotations` |
| `update` | `spec` object | `name`, `labels`, `annotations` |
| `apply` | `spec` object | `name`, `labels`, `annotations` |
| `patch` | non-empty `patch` array | `name` only |
| `delete` | none | `name` only |

/// admonition | Caveats
    type: subtle-note

- `spec` and `patch` cannot be combined; neither is allowed for `delete`. An explicit JSON `null` payload is distinct from omission.
- CE validates JSON pointer paths, operation semantics, authorization, and resulting resources during `RunTransaction` pipeline engine does not issue a redundant validate call.  
- To prevent recursive pipeline triggers, every CE transaction from a transaction job is submitted with **`skipPipeline: true`**. Users cannot override this.
///

See also `transaction_job.yaml` in the product examples (maintenance `patch`es plus `Drain` `create`; reusable definition with string-array input). The example requires the referenced application resource schemas to be installed.

**Example — transaction job**

```yaml
jobs:
  - name: prepare-maintenance
    transaction:
      resources:
        - gvk: {group: core.eda.nokia.com, version: v1, kind: TopoNode}
          operation: patch
          forEach:
            - as: node
              list: ${{ transaction.inputs.nodes }}
          metadata:
            name: ${{ each.node }}
          patch:
            - op: replace
              path: /spec/npp/mode
              value: maintenance
        - gvk: {group: routing.eda.nokia.com, version: v1, kind: Drain}
          operation: create
          metadata:
            name: maintenance-drain
          spec:
            enabled: true
```

#### forEach bindings (for transaction resources)

Each resource supports at most three ordered `forEach` bindings. Bindings are evaluated outermost to innermost.

| Binding key | Description |
| --- | --- |
| `as` | Alias name: letters, digits, and underscores; must start with a letter or underscore. |
| `list` | `${{ ... }}` resolving to a homogeneous scalar array. Objects, nested arrays, and JSON-encoded strings are rejected. Numeric arrays may mix integral and fractional numbers. |
| `range` | `{ from, to, step }` with inclusive integer bounds. `from`, `to`, and `step` may be whole expressions. `step` defaults to `1` and must be positive. If `from` > `to`, there are zero iterations. Literal list syntax is not supported. |

Later bindings may reference earlier aliases. Independent bindings form a Cartesian product; dependent bounds are reevaluated at each outer iteration. Example: for each `site`, outer 1–3 and inner 1..`outer` produces name suffixes `1-1`, `2-1`, `2-2`, `3-1`, `3-2`, `3-3` when names incorporate `each.site`, `each.outer`, and `each.inner`.

Each transaction job allows at most 131072 visited bindings, shared across all resources. Every bound value counts at every nesting depth. A resource with no loops costs one visit; an empty resource list or a loop that binds nothing costs none. On the 131073rd visit, the job fails before any CE submission. Definitions whose static bounds already exceed the budget are rejected at validation.

Entire `${{ }}` expressions preserve value types; interpolation inside strings produces text. Use `${{ each.alias }}` for a scalar from the current loop; use `${{ transaction.inputs.x }}` (or other allowed sources) for arrays. Supported sources include pipeline inputs, dependency outputs/status, transaction inputs when available, and aliases of the current resource. Reusable pipelines only receive transaction inputs through explicitly bound `workflowCall` inputs—not the caller’s transaction-input scope. (`fromJSON` is documented separately as an expression feature.)

A missing dependency output fails resolution before submission. An explicit empty string is a valid resolved value where allowed. If returned data contains a `${{...}}` literal, it is stored as data and not evaluated again.

##### Transaction job: execution, status, and failures

Pipeline Engine resolves the complete request, then submits to CE with username `pipeline`, `skip_pipeline=true`, `disable_batching=true`, BASIC results, and `retain=false`. The job is not batched with other writes. Only CE’s verified pre-enqueue “not ready” rejection is retried (bounded backoff, same request snapshot). Validation and RBAC failures are not retried. Ambiguous transport errors are **not** retried as writes.

The job publishes `transactionRef.transactionID` when CE accepts the request, then streams state and running phase. The COMPLETE state does not necessarily mean success. Transient observation errors recover using the same ID; a second transaction is never submitted.

`allowFailure` may mask a confirmed CE failure. Submission or observation failures without a verdict cannot be masked.

Results without retain become cleanup-eligible ~60 seconds after completion. Failed transactions may disappear entirely; successful ones may retain only summary history. If a consume response is lost, a second read may be unavailable—`transactionRef.observationReason` may record `ResultUnavailable` with the last known ID/state/phase

Use `PipelineRun` job status for `transactionRef` and detailed errors. Logs include `pipelineId`, `jobID`, `executionNamespace`, `transactionID`, submission attempts, retries, and counts; resource payloads are not logged. Timeout or cancellation ends local observation; CE may still run the transaction. Timeouts do not terminate or roll back the remote transaction. Resource-level conditions and transaction expression outputs are not supported on transaction jobs.

#### runsIn job steps

| Field | Purpose |
| --- | --- |
| `id` | a unique identifier within the job (used for output references). |
| `name` | a display name for the step. |
| `run` | (bash) shell command(s) to execute. |
| `env` | `list` of step-level environment variables. |
| `if` | conditional expression for the step. |
| `allowFailure` | When true, subsequent steps continue even if this step fails. |
| `timeoutMinutes` | Step timeout in minutes (minimum 1). When omitted, the step has no separate timeout and is limited only by the time remaining on the job timeout. |

#### Outputs

Pipelines can pass named string values:

- from one step to a later step in the same job
- from one job to downstream jobs.

Write step outputs to `$EDAPL_OUTPUT` as `name=value` lines. Reference them later with `${{ steps.<id>.outputs.<key> }}`. A step can only read outputs of earlier steps—not its own, and not one that has yet to occur.

```yaml
steps:
  - id: myUpstreamStep
    run: |
      echo "tag=1.2.3" >> $EDAPL_OUTPUT
```

Reference the previous step with `${{ steps.<step_id>.outputs.<key> }}` in `run`, `env` or `if`

```yaml
steps:
  - id: myUpstreamStep
    run: |
      echo "tag=1.2.3" >> $EDAPL_OUTPUT
  - id: myDownstreamStep
    run: |
      echo "deploying ${{ steps.myUpstreamStep.outputs.tag }}"
      echo "also accessible through deploying $ENV_TAG"
    env:
      - name: ENV_TAG
        value: "${{ steps.myUpstreamStep.outputs.tag }}"
```

A job exposes outputs to downstream jobs by mapping named job outputs to step outputs under:

```yaml
jobs:
  - name: build
    runsIn: eda-toolbox
    outputs:
      - name: tag
        value: ${{ steps.myUpstreamStep.outputs.tag }}
    steps:
      - id: myUpstreamStep
        run: |
          echo "tag=1.2.3" >> $EDAPL_OUTPUT  
```

#### Phases and commit flow

For resource-triggered pipelines, EDA partitions jobs automatically into pre-commit and post-commit phases around a commit barrier.

**Execution flow:**
/// html | div.steps

1. Run all pre-commit jobs in dependency order.

    - If any pre-commit job fails, the pipeline fails, post-commit jobs are skipped, and the transaction is **not** committed.

2. If pre-commit jobs succeed, the transaction commits as described in [Transactions](transactions.md).

3. If any post-commit job fails and does not have `allowFailure: true`, the run fails and the rollback phase starts. See [Rollback behavior](#rollback-behavior) for what is reverted.

If a pre-commit job fails, the triggering transaction is not committed, and the rollback phase reverts any pre-commit transaction jobs that already committed.

///
Add `commit` to `needs` when a job must run after the commit:

```yaml
- name: reboot-and-wait
  needs: [commit]
  workflow: { group: components.eda.nokia.com, version: v2, kind: Reboot }
  with:
    - name: spec
      value:
        nodes: ${{ transaction.inputs.nodes }}
        drains:
          skip: true
        prompts:
          skip: true
```

If no job lists `commit` in its `needs` field, the pipeline has **no** commit barrier: the transaction commit does not depend on the pipeline, and all jobs are considered post-commit. A pipeline without a commit barrier never rolls back: the triggering transaction and any transaction jobs stay committed even if a job fails.

#### Pre/post checks and scratchpads

Run the same workflow before and after the commit to validate a change—for example, `pre-check-interfaces` and `post-check-interfaces`.

Pre-check workflows can store results in a **scratchpad** (arbitrary data keyed by workflow ID). Set `compareWith` on the post-check job to the pre-check **job ID**. Both jobs must use the same workflow GVK. EDA passes the pre-check workflow ID to the post-check run so it can read that scratchpad and compare results.

```yaml
- name: post-check-interfaces
  needs: [reboot-and-wait]
  compareWith: pre-check-interfaces
  workflow: { group: interfaces.eda.nokia.com, version: v1, kind: CheckInterfaces }
```

## Environment variables

A `list` of `name`/`value` of variables that are available to the steps of all jobs in the `PipelineDefinition`. You can also set variables that are only available to the steps of a single job or to a single step.

When more than one environment variable is defined with the same name, EDA uses the most specific variable. For example, an environment variable defined in a step will override `job` and `PipelineDefinition` environment variables with the same name, while the step executes. An environment variable defined for a job will override a `PipelineDefinition` global variable with the same name, while the job executes.

Set variables at three levels (most specific wins):

| Level | Field |
| ------- | ------- |
| Pipeline | `spec.env` |
| Job | `jobs.<id>.env` |
| Step | `jobs.<id>.steps[].env` |

Names must start with a letter or `_`, contain only letters, digits, and `_`, and must not use the reserved prefix `EDAPL_`. The prefix check is case-sensitive; lowercase names such as `edapl_custom` are valid.

### Default variables

| Name {: .nowrap} | Description |
| --- | --- |
| `EDAPL_OUTPUT` | where to append `name=value` lines to publish outputs. |
| `EDAPL_ENV` | reserved for future use. |
| `EDAPL_PIPELINE_ID` | `integer`, set to the current pipeline run ID. |
| `EDAPL_JOB_ID` | `string`, set to the current job name. |
| `EDAPL_TRIGGERED_JOB` | `boolean`, `true` when the job has been started through pipelines. |
| `EDAPL_TRANSACTION_NAMESPACE` | `string`, namespace of the transaction which triggered the pipeline run. |

## Expressions

<!-- EDA-7211 -->

Use `${{ ... }}` in `env`, `run`, `with`, `if`, and `outputs`.

| Expression | Use it to read |
| ------------ | ---------------- |
| `${{ transaction.inputs.<key> }}` | Transaction input values |
| `${{ needs.<job>.outputs.<key> }}` | Output from an upstream job, a missing key resolves to "" |
| `${{ needs.<job>.result }}` | Upstream job result, alias for conclusion |
| `${{ needs.<job>.conclusion }}` | Upstream job result masked by `allowFailure` (`success`, `failure`, or `skipped`) |
| `${{ needs.<job>.outcome }}` | Upstream job unmasked result |
| `${{ needs.commit.result }}` / `conclusion` / `outcome` | Result of the virtual commit job. Post-commit only—see [If conditions](#if-conditions). No `needs.commit.outputs.*` (commit exposes only result/conclusion/outcome). |
| `${{ steps.<id>.outputs.<key> }}` | Output from an earlier step in the same job |
| `${{ steps.<id>.outcome }}` | Step unmasked result |
| `${{ steps.<id>.conclusion }}` | Step result, masked by `allowFailure` |
| `${{ inputs.<key> }}` | Inputs to a reusable pipeline |
| `${{ env.<var> }}` | Environment variable, not available in job-level `if` |

### Operators

| Operator | Description |
| --- | --- |
| `( )` | Logical grouping |
| `[ ]` | Index |
| `.` | Property de-reference |
| `!` | Not |
| `&&` | And |
| `\|\|` | Or |
| `<` | Less than |
| `<=` | Less than or equal |
| `>` | Greater than |
| `>=` | Greater than or equal |
| `==` | Equal |
| `!=` | Not equal |
| `true` | True boolean |
| `false` | False boolean |
| `null` | Null value |

### JSON and helper functions

These functions can be used in any expression: `if`, `env`, `with`, `outputs`, and transaction job resources.

| Function | Description |
|---|---|
| `fromJSON(value)` | Parses a JSON string and returns the value it contains: an object, array, string, number, boolean or `null`. If `value` is not a string, it is returned unchanged. Invalid JSON fails the expression with `invalid JSON`. |
| `toJSON(value)` | Returns `value` as an indented JSON string. Useful for passing a structured value to a step or for debugging. |
| `contains(search, item, caseSensitive)` | Returns `true` if `search` contains `item`. If `search` is an array of scalars, `item` must be one of its elements and have the same type. If `search` is a string, `item` must be a string and is matched as a substring. `caseSensitive` is optional and must be the literal `true` or `false`. **The default is `true` (case-sensitive).** |
| `unique(array, caseSensitive)` | Returns the array without duplicates, in the original order, keeping the first spelling of each value. `array` must contain scalars of one type. `caseSensitive` is optional, literal `true` or `false`, default `true`. |

Job and step outputs are always strings. Use `fromJSON` when an earlier job outputs JSON and you need the structured value, for example to build a resource spec or a `forEach` list:

/// details | Example
      type: code-example

```yaml
- name: create-drain
  needs: [prepare-drain]
  transaction:
    resources:
      - gvk: {group: routing.eda.nokia.com, version: v1, kind: Drain}
        operation: create
        metadata:
          name: ${{ needs.prepare-drain.outputs.drainName }}
        spec:
          enabled: true
          defaultRouters: ${{ fromJSON(needs.prepare-drain.outputs.defaultRouters) }}
```

///

Use the function as the whole value (`${{ fromJSON(...) }}`) to keep its type. Inside a longer string, the result is inserted as text. A function can appear only once in a nested call: `fromJSON(fromJSON(x))` is rejected.

### Status functions

| Function | Description |
| --- | --- |
| `success()` | `true` if everything in scope succeeded. |
| `failure()` | `true` if anything in scope failed. |
| `always()` | `true` once everything in scope is finished. |
| `cancelled()` | `true` if the pipeline run was cancelled. |

/// admonition | Note
    type: subtle-note
    
`cancelled()` can only be used in a job `if`, not in a step `if`. A definition with `cancelled()` in a step `if` is rejected with `cancelled() is only allowed in job if: conditions`.
///

/// admonition | Note
    type: subtle-note

In scope means:
    <ul>
    <li>`jobs`: its listed `needs` jobs (including implicit commit).</li>
    <li>`steps`: the prior steps in the same job.</li>
    </ul>
///

### If conditions

You can use the `jobs.<name>.if` or `jobs.<name>.steps[*].if` conditional to evaluate a boolean expression.
If the boolean condition evaluates to `false`, the job or step is **skipped** (not failed), and the rest of the pipeline keeps going.

/// admonition | Note
    type: subtle-note

    <ul>
    <li>**A job**: `jobs.<name>.if` is evaluated once all of that job's need dependencies have finished.</li>
    <li>**A step**: `jobs.<name>.steps[*].if` is evaluated immediately before that step runs, once the job itself is running.</li>
    </ul>
///

When no `if` statement is defined, a `job` or `step` behaves as `success()` and depends on prior (dependent) `jobs` or all prior `steps` to be succeeded.

/// admonition | Caution
    type: caution

When an `if` statement is defined, it is **implicitly** ANDed with the `success()` guard, except when [status functions](#status-functions) are used.
Considering the following example:

```yaml
if: ${{ needs.<job_name>.result == 'failure' }}
```

can never fire because of the implicit `success()` guard:

```yaml
if: ${{ success() && needs.<job_name>.result == 'failure' }}
```

to act on a failure, add a status function explicitly:

```yaml
if: ${{ always() && needs.<job_name>.result == 'failure' }}
```

///

## Skipping pipelines

You can skip pipelines to make changes without waiting for pipeline completion.

/// admonition | Caution
    type: caution

When you skip pipelines, pre-commit and post-commit jobs do not run. Use this option only when you accept the operational risk.

///

- From the UI, select **Commit without pipeline** from the following operations:
  
    - **Transactions** basket
    - deleting a resource confirmation prompt
    - schema form confirmation prompt
    - merge request confirmation prompt

- When reverting a transaction from the UI, select **Revert without pipeline**.

- In the API, set `skipPipeline: true` on `/apps` or `/transaction` POST requests (the default is `false`).

- In edactl, add the `--skip-pipeline` option, which is available on the `edactl apply`, `replace`, `create`, `delete`, and `patch` commands, as well as on `edactl mr create`, `edactl mr merge`, and `edactl mr dry-run`.

## Canceling pipeline runs

You can cancel a pipeline runner that is waiting to start (`WaitingToStart`) or running (`Running`). You cannot cancel a runner that has finished (`Completed`, `Failed`, or `Cancelled`), or one that has moved on to its rollback phase.

Canceling stops the whole runner, which means every pipeline started by that transaction.

### How to cancel

- **UI:** on the **Pipelines** page, open the row menu of the runner and select **Cancel**, then confirm. You can also cancel from the runner summary page.
- **edactl:** Use the `edactl pipeline <runner-id> cancel` command.

The request returns immediately; the runner moves to `Cancelling` and then to `Cancelled`.

### What happens to the transaction

What happens depends on where the runner is when you cancel it:

| Runner phase | Result |
|---|---|
| Waiting to start | The pipelines never start. All their jobs are recorded as skipped, and the triggering transaction fails. |
| Pre-commit | Running pre-commit jobs are stopped. The triggering transaction is not committed and fails. Pre-commit transaction jobs that already committed are rolled back. |
| Commit in progress | The cancel waits until the commit decision is made, then applies as in the post-commit row. |
| Post-commit | Running post-commit jobs are stopped, and the rollback phase runs. By default this reverts the triggering transaction; see [Rollback behavior](#rollback-behavior). |

If the commit succeeded and there are no post-commit jobs, a cancel has no effect. For pipelines without a commit barrier, the triggering transaction was committed before the pipeline started and is kept.

### What happens to jobs

After a cancellation, EDA re-evaluates the `if` condition of every job that is running or has not started yet. `success()` and `failure()` are now `false`; `always()` and `cancelled()` are `true`.

- A running job whose `if` is now `false` is stopped. Its state is `Cancelled`, with the error `cancelled by <user>`. `allowFailure` does not hide a cancelled job.
- A running job whose `if` is still `true` (for example `if: ${{ always() }}`) keeps running.
- A job that has not started runs only if its `if` is `true`, for example `if: ${{ cancelled() }}`. A job with no `if` behaves as `success()` and does not run.

How each job type stops:

- **`runsIn` jobs:** the current step is interrupted and marked `Cancelled`. No later step in that job runs. A job that keeps running because of its `if` runs all its remaining steps normally.
- **Workflow jobs:** the workflow is terminated.
- **Reusable pipeline jobs (`uses`):** the cancel is passed on to the called pipeline.
- **Transaction jobs:** the pipeline stops waiting for the transaction, but the transaction itself is not cancelled and may still be committed.

Jobs that keep running after a cancel are limited only by their own `timeoutMinutes`.

### Runner status after a cancel

The runner ends with state `Cancelled` and reason `Cancelled`. The status also shows who cancelled it (`cancelledBy`) and when (`cancelTime`). Cancels from `edactl` are recorded as user `edactl`. `forwardOutcome` is `Cancelled`, and `rollbackStatus` shows the result of any rollback.

### Continuing without the pipeline

You cannot skip a runner that already exists. To apply a change without waiting for its pipeline, cancel the runner and submit the change again with the skip pipeline option. See [Skipping pipelines](#skipping-pipelines).

## Pipelines in edactl

You can monitor pipeline runs using edactl, the Nokia EDA CLI:

- `edactl pipeline`: lists all pipeline runners, including their runner ID, the transaction ID that triggered them, and their status.

- `edactl pipeline <runner-id>`: shows the details of a single pipeline runner, including the jobs of each pipeline, partitioned into their pre-commit and post-commit phases.

- `edactl pipeline <runner-id> cancel`: skip a pending or running pipeline.

## Failure scenarios

If **Pipeline Engine** or **ConfigEngine** fails, the outcome depends on the active phase.

| Phase | Component fails | Results |
| ------- | ----------------- | -------------- |
| Pre-commit | PipelineEngine | No transactions are rolled back. Your current commit transaction is not processed. |
| Pre-commit | ConfigEngine | Pre-commit validations fail and the pipeline fails. No rollbacks occur. |
| Commit | PipelineEngine | The commit succeeds, then is rolled back. |
| Commit | ConfigEngine | The commit fails. No rollbacks occur. |
| Post-commit | PipelineEngine | ConfigEngine rolls back your transaction. |
| Post-commit | ConfigEngine | No rollbacks occur. |

<!-- EDA-6866 -->
 On rollback, EDA cleans up transactions created by pipeline jobs (for example drain, ZTP, put-maintenance) and performs post-main-transaction rollback.

 <!-- EDA-7359 --> At validation or run time, a pipeline run may fail when a job would modify the same resources as the triggering transaction, if that transaction is not a patch and has no priors (patches or transactions with priors may proceed). This prevents race conditions such as deploy-image undoing pipeline changes.

## Pipeline state

You can monitor runs in the UI, CLI, or API.

The `PipelineRun` status includes pipeline state, per-job status, phase status, timestamps, and references to workflows and child pipelines.

### Operational limits

A pipeline definition runs for only one transaction at a time in a namespace; transactions in different namespaces run at the same time. If a new transaction matches a definition that is already running in the same namespace, its runner waits in the `WaitingToStart` state until the earlier run ends. While its runner waits or runs, the transaction itself shows `WaitingForPipeline`.

| Limit | Default |
|---|---|
| Runners waiting to start | 128 |
| Maximum time a runner can wait to start | 60 minutes |
| Finished runners kept in history | 512 |

- When 128 runners are already waiting, a new transaction that needs a busy pipeline definition is rejected, and that transaction fails with `pipeline runner not created: reached max waiting to start limit`.
- A runner that waits longer than 60 minutes fails with reason `WaitingToStartTimeoutExpired`, and its transaction fails.
- When more than 512 runners have finished, the oldest ones are removed. Their status can no longer be viewed.

## Working with pipelines in the UI

From the **Main** navigation panel, click **Pipelines** to view pipeline runs.

-{{image(url="graphics/pipelines.png", title="Pipelines page", shadow=true, padding=20)}}-

Table: **Pipelines** page

The **Pipelines** page displays a datagrid with the following information:

| Column | Description |
| -------- | ------------- |
| **Name** | Runner name (for example, `tnx-82-runner-1`). |
| **Namespace** | The namespace of the runner. |
| **API version** | API group and version of the resource (for example, `core.eda.nokia.com/v1`). |
| **Kind** | Resource kind. Pipeline runners are listed as `TransactionPipelineRunner`. |
| **Labels** | Labels applied on the runner. |
| **State** | Run state: `WaitingToStart`, `Running`, `Cancelling`, `Completed`, `Failed`, or `Cancelled`. |
| **Reason** | Why the runner is in this state: `PreCommitFailed`, `CommitRejected`, `PostCommitFailed`, `StreamError`, `WaitingToStartTimeoutExpired`, `SetupFailed`, or `Cancelled`. |
| **Forward outcome** | How the pipeline run ended, before any rollback. |
| **Rollback status** | Result of the rollback phase; see [Checking the rollback result](#checking-the-rollback-result). |
| **Cancelled by** | The user who cancelled the run. |
| **Runner ID** | Runtime identifier for the runner (for example, `1`). |
| **Reason** | Why the runner is in this state (for example, `PreCommitFailed`). |
| **Error** | Error details when the run fails. |
| **Start time** | When the run started. |
| **Last update** | When the runner status was last updated. |
| **Duration** | Elapsed time of the run. |
| **Pipeline runs** | Link to the pipeline runs for this runner (for example, **1 item(s)**). |
| **Transaction ID** | Link to the transaction that triggered the run (for example, `82`). |

To cancel a runner that is waiting to start or running, open its row menu and select **Cancel**. See [Canceling pipeline runs](#canceling-pipeline-runs).

From the **Pipelines** page, double-click a runner to display the summary for that run or click the transaction ID to go to the transaction that triggered the pipeline.

### The Runner summary page

The **Runner summary** page includes a **Runner summary** panel and a **Jobs** panel.

The **Runner summary** panel shows run state, commit result, and links to phase and job details for the selected runner.

-{{image(url="graphics/pipelines-runner-summary.png", title="**Runner summary** page", shadow=true, padding=20)}}-

The **Jobs** panel lists all jobs per phase and whether each job succeeded, failed, or was skipped. Click the expand icon to display all jobs per phase.

-{{image(url="graphics/pipelines-job-details.png", title="Job details", shadow=true, padding=20)}}-
