# renovate-config

Shared [Renovate] configuration preset for the `cull-oci` organisation.

[Renovate]: https://github.com/renovatebot/renovate

## Usage

Add to the repository's `.renovaterc.json5`:

```json5
{
  $schema: "https://docs.renovatebot.com/renovate-schema.json",
  extends: ["local>cull-oci/renovate-config"],
}
```
