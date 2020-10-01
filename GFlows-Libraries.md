**Note: the API for libraries is currently experimental, and may change with upcoming releases.**

In addition to the native options for sharing code provided by Jsonnet and Ytt, GFlows provides a library format which lets you easily share library files between repos. The main advantages of a GFlows Library package are:

1. Compared to using Jsonnet's [[Jsonnet Bundler|Templates#jsonnet-bundler]], a GFlows Library is lightweight, not requiring local bundles to be committed to source or any additional tools.

2. YTT lets you list [[individual remote files|Templates#ytt-library-files]], but this means you need to know the structure of the library you're using. If it gets broken up into additional files or files get renamed, then the links you're using in your workflow config will break. GFlows Libraries do not require this working knowledge of the library structure.

## Creating a GFlows Library

A GFlows Library consists of:

1. A manifest. This is a simple JSON file listing the contents of the library. The file must end in `.gflowslib`, and must list the files using relative paths to the root. For example:

```json
{
  "libs": [
    "my-lib/workflows.jsonnet"
  ]
}
```

2. The library files. These should be hosted relative to the manifest. For example, if the above manifest is at `https://example.com/my-lib.gflowslib`, then the Jsonnet file listed should be available at `https://example.com/my-lib/workflows.jsonnet`.

## Using GFlows Libraries

You can simply add them to `libs` sections of the config as you would other files. For example:

```yaml
templates:
  engine: jsonnet
  defaults:
    libs:
    - https://example.com/my-lib.gflowslib
```

In the above example, the library could be used like this:

```jsonnet
// my-workflow.jsonnet
local workflows = import 'my-lib/workflows.jsonnet';
// etc
```

## Examples

* For a Jsonnet example, see [remote-lib-jsonnet](https://github.com/jbrunton/gflows/tree/develop/.gflows/examples/remote-lib-jsonnet).
* For a ytt example, see [remote-lib-ytt](https://github.com/jbrunton/gflows/tree/develop/.gflows/examples/remote-lib-ytt).