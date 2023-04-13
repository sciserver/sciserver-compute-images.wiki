# scarliles' notes

## image builder
### assumptions and behaviors
- directory structure is `science/{image name}/sciserver-image.json`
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




