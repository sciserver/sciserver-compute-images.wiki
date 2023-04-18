# scarliles' notes

## image builder
### to define an image
- define the `science` base layer in `science/{science_image}`
  - `sciserver-image.json`
    - `image`: _required_, canonical name of the image, equivalent to docker `repository`, must match re `[a-zA-Z0-9-_]+`
    - `version`: _optional_, major and minor version of current image, default value "1.0", must match re `[0-9.]*`
    - `target`: _optional_, more descriptive name of the image, equivalent to a different docker `repository`, default value `{science_image}`, must match re `[a-zA-Z0-9-_]+`
    - `compat`: _optional_, name of `compat` layer to add on top, resulting in a complete image, must be the name of a `compat` layer
  - `Dockerfile`
- define the `compat` top layer ("user tools") in `compat/{compat_layer}`
  - `sciserver-image.json`
    - `includes`: _optional_, names of other `compat` layers
  - `Dockerfile`
- what gets built
  - `{repo}/sci/{target}:{version}-{commit-count}-{commit-hash}`
  - `{repo}/sci/{target}:{version}`
  - `{repo}/rel/{image}:{version}-{commit-count}-{commit-hash}`
  - `{repo}/rel/{image}:{version}`
  - the `rel` images include the `compat` layer; the `sci` images do not
- build order
  1. altered/included images with dependents and altered/included images with no parent
  2. altered/included images with parents
  3. unaltered/excluded images which depend on altered/included images
  - altered/unaltered status is determined by `git diff`

***

## old image builder notes
### top-line questions
- what does image builder do?
- how does it do it?
  - in particular, what are the circumstances in which an image does or doesn't get built?
- what is its model of the image creation process?
- starting with intent to create a new image and awareness of an existing image which i would like it to inherit, how do i express my intent in terms of the directory structure and file inputs expected by the image builder tool?

### implicit assumptions and behaviors
- directory structure
  - `science/{image name}/sciserver-image.json`
  - `compat/{image name}/sciserver-image.json`
  - relative to `cwd`, may be overridden with `--root dirname` arg
- `sciserver-image.json` may contain a string-valued field named `version`
  - `version` defaults to `1.0` if missing
  - `version` string must match re `[0-9.]*`
- `sciserver-image.json` may contain a string-valued field named `target`
  - `target` defaults to `{image name}` if missing
  - `target` string must match re `[a-zA-Z0-9-_]+`
  - this in turn implies that `{image name}` must match the same re
  - `target` must be unique among candidates
- `sciserver-image.json` must contain a string-valued field named `image`
  - `image` string must match re `[a-zA-Z0-9-_]+`
  - `{image}:{version}` is explicitly _not_ intended to be unique among images
- `compat` images require a `Dockerfile`
- dockerfile `FROM` lines have no leading whitespace
- paths to base images are discarded, i.e. `compat/foo:1.2.3` and `science/foo:1.2.3` both collapse to `foo:1.2.3`

### questions
- only `science` images may have `target`?
- line 95 condition seems like it should be unreachable

### internals
- info dict
  - contents of `sciserver-image.json`
  - `version`
  - `target`
  - `image`
  - `path`
  - `dependsOn`, `neededBy`, `final` (indicating a "leaf" image)
- `candidates` dict: name -> info
- `getCandidates` initializes `candidates` dict with all containers described in `science`
- `getImages` returns all self-declared image tags from `candidates`
- `getBuildDependencies` initializes a map of dependencies within candidates (i.e. candidates depending on other candidates, not compat dependencies)
- `checkCandidates` enforces
  - uniqueness of `target`s
  - DAG-shaped dependency graph
  - all pairs `(image, version)` are referenced by exactly one image which has no dependents
- `getBuildCandidates` initializes a list of candidates which have been force-included or changed since last commit (detected using git diff) and not force-excluded
- `generateBuildPlan`
  - Build order goes
    - altered/included images with dependents and altered/included images with no parent first
    - altered/included images with parents go after their parents
    - unaltered/excluded images which depend on altered/included images
