# HarmonyOS ArkTS for Orca

Syntax highlighting for HarmonyOS ArkTS (`.ets` and `.d.ets`) in Orca's file editor. Includes TypeScript syntax, ArkTS `struct`, decorators, comments and bracket pairing. Requires Orca 1.4.246 or later.

This is a data-only plugin and requests no capabilities. To try a local checkout:

```sh
orca plugin dev load /path/to/orca-arkts
```

Orca's syntax plugin API currently targets file editors; Markdown and chat code fences are outside this plugin's scope.

## License and credits

MIT. The grammar incorporates the ArkTS grammar by Naily Zero and the TypeScript grammar distributed by Shiki. See [ArkTS license](syntaxes/ARKTS-LICENSE.txt) and [Shiki license](syntaxes/SHIKI-LICENSE.txt).
