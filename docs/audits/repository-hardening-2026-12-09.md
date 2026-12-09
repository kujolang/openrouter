# openrouter repository hardening

## Native transport result verification

Reviewed this boundary on `main` at `008d543a691fe0da3c6d1d967dbdd36cebe8a07c`. When a native transport returned a plain dictionary, Kujo did not enter the named fallback arm of the Result match. The public method returned no usable failure envelope and the fixture failed when it tried to read the result. The request boundary now checks for a Result before matching and uses its established failure shape.

The added test failed with an invalid index operation before the change. The offline release gate passed 11 tests afterward on Kujo 1.10.0 with the SDK source at the manifest pin. `git diff --check` passed. No live calls or performance measurements were needed for this error-path correction.

## Response decoding follow-up

Reviewed `main` at `6469eed8b6c7a2bec53648f204cf9d1aff1320a4` and verified `24e3f5abef889095a0db8a248e1a15ca2ab3d95b`. A native key matching an unquoted JSON literal could change JSON data before parsing. The raw JSON receipt now retains the literal when no decoded string needs redaction. The stream mapper parses original frames before applying redaction to returned stream diagnostics. Existing handling for reconstructed content or tool arguments is preserved.

Both regressions failed before the fix. The release gate passed 13 fixture tests on Kujo 1.6.0 and 1.10.0 with the manifest-pinned SDK. The source consumer and `git diff --check` passed. The first runtime attempt encountered local disk pressure. A fresh run passed both gates. Live requests and performance measurement were outside this follow-up.
