# Currently implemented

Per [[GFlows Libraries|GFlows-Libraries]], a library currently adds a directory of library files to the build path:

```json
{
  "libs": [
    "my-lib/steps.jsonnet"
  ]
}
```

# Support for workflows

The current implementation allows for library files to be added but not for workflows themselves to be added by libraries. To add support for this, a new loading mechanism is required.

## Option 1: treat all load paths the same

i.e. for each load path (local or library) consistently apply the same algorithm to determine workflow templates.

For Jsonnet this means:

1. All .jsonnet files are treated as workflows.
2. All .libsonnet files can be imported by their relative name (e.g. `import "my-lib/steps.jsonnet"`).

For Ytt this means:

1. All directories containing yml files are considered workflow templates UNLESS they are added as a library. Without specific support, this would have to be done manually by the user in the config.yml (which would run counter to the goal of keeping internal library implementation details hidden).

## Option 2: distinguish between libs and other files in the manifest

This could be done in the manifest:

```json
{
  "workflows": [
    "my-lib/workflow/config.yml",
    "my-lib/workflow/git.yml"
  ],
  "libs": [
    "my-lib/common/foo.yml"
  ]
}
```

For Jsonnet, this distinction is a little arbitrary, and if we provide separate `libs` and `workflows` sections in the manifest, then behavior would likely be one of the following:

1. ~~Don't distinguish between `workflows` and `libs`, i.e. .libsonnet files in `workflows` would be loaded as library files, and .jsonnet files in `libs` would be treated as workflows.~~ Actually, this is a useful distinction. Libs would be loaded for all workflows, whereas workflows files would only be considered for workflow templates.
2. Enforce .jsonnet files in workflows, and .libsonnet files in libs (error otherwise).

## Option 3: Implement a standardized workflows/libs directory structure for both local workflows and libraries

In this case:

* All files in `workflows` are considered to be workflow candidates.
* All files in `libs` are added to load path, but are not considered as workflow templates.

This would have the advantage for the Ytt engine that the user won't have to manually add dir paths to the config.yml file.

Such a manifest wouldn't need separate libs and workflows files (though the file structure might be checked to ensure all files are added under these directories):

```json
"files": [
  "libs/my-lib/config.yml",
  "workflows/my-workflow/config.yml"
]
```

Downsides: manual directory management, additional nested dirs to user to remember about.

# Suggested approach

Option 2 may be simplest, as it distinguishes between workflow and lib folders, but automatically creates the relevant temp dirs for each as needed. That said, it's useful to enforce a particular directory structure (like Rails does), which may suggest Option 3.

Another consideration: it would be useful to minimize additional typing for users of the library, but to require the library name in the import to minimize collisions. For example, a library my-lib.gflowslib with a lib file "common.libsonnet" should be imported from "my-lib/common.libsonnet". (Although, that's only useful for multi-file libs. Given a single file, you might want to be able to just import "my-lib.libsonnet". Perhaps this suggests simply add the libs folder to the path, and let the library author decide on naming/directory structure?)

***

To implement, define the following:

* Workflow Sources. All files (including workflow templates and library files) used to generate workflows. In the case of library files, they will be downloaded and the local, temp files will be considered the sources. It is necessary to distinguish between:
  * Local Workflow Sources (those which are defined locally, and which should be watched for changes).
  * Remote Workflow Sources (those which are defined in remote libs, and which should not be watched for changes).
* GFLOWS_PATH is a list of directories to load files from.
  * By default it includes ".gflows".
  * For each path in GFLOWS_PATH:
    * the `workflows/` directory is scanned for workflow templates.
    * the `libs/` directory is added to the template engine path.
* A library is valid if all files listed start with either "workflows/" or "libs/". Any other directory structure produces an error.

General algorithm:

1. Traverse all library paths (including for specific workflows) and, if they are GFlows Libraries, add the library to the environment and to the GFLOWS_PATH.
2. Define workflow templates based on the `workflows/` directories in each GFLOWS_PATH.
3. For each workflow, add to the template engine load path all paths in the `defaults/libs` list and all paths in the `<workflow>/libs` overrides (replacing library paths with the local directories).

## Jsonnet Example

`.gflows/config.yml`:
```yaml
engine: jsonnet
templates:
  defaults:
    libs:
    - https://example.com/my-lib.gflowslib
  my-workflow:
    libs:
    - https://example.com/other-lib.gflowslib
```

- .gflows/workflows/local-lib.libsonnet

- .gflows/workflows/my-workflow.jsonnet:
```jsonnet
local lib = import 'local-lib.libsonnet'
// ...
```

- https://example.com/my-lib.gflowslib:
```json
{
  "libs": [
    "workflows/lib-workflow.jsonnet",
    "libs/my-lib/my-lib.libsonnet"
  ]
}
```

`https://example.com/other-lib.gflowslib`:
```json
{
  "files": [
    "libs/other-lib/foo.libsonnet",
    "libs/other-lib/bar.libsonnet"
  ]
}
```

Generated workflows:
```
- .github/workflows/my-workflow.yml
- .github/workflows/lib-workflow.yml
```

Sources:
```
- .gflows/workflows/local-lib.libsonnet
- .gflows/workflows/my-workflow.jsonnet
- <my-lib-temp-dir>/libs/my-lib/my-lib.libsonnet
- <my-lib-temp-dir>/workflows/lib-workflow.jsonnet
- etc.
```