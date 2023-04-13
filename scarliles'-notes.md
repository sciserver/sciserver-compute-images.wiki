# scarliles' notes

## image builder
### assumptions and behaviors
- directory structure is `science/{image name}/sciserver-image.json`
- `sciserver-image.json` may contain a string-valued field named `version`
  - `version` defaults to `1.0` if missing
  - `version` string must match re `[0-9.]*`
- `sciserver-image.json` may contain a string-valued field named `target`
  - `target` defaults to `{image name}` if missing
  - `target` string must match re `[a-zA-Z0-9-_]+`
  - this in turn implies that `{image name}` must match the same re
- `sciserver-image.json` must contain a string-valued field named `image`
  - `image` string must match re `[a-zA-Z0-9-_]+`
