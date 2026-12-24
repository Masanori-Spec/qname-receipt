# QNameReceipt 1.0

[配布ZIPをダウンロード](./QNameReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline XML xsi:type binding review

An XML attribute can still contain exactly t:Value after a serializer changes the namespace declaration for t. The expanded type then changes, even though the attribute text does not. Both documents may be valid against the same XSD when the old and new named types accept a shared value. A later value may only be valid under one type.

QNameReceipt compares explicit xsi:type attributes on stable-ID XML elements. It makes the effective type namespace and local name visible, separates lexical-only aliases, binding drift, explicit literal changes, unresolved values and added/removed types, and offers selective restoration only for unchanged literals with changed expanded names. Restoration uses an already-bound alias on the newer element and changes only the selected xsi:type attribute values. An optional fully specified local XSD catalog adds real validation before and after restoration.

## Quick start

Python 3.10+ and lxml. Tested Python 3.12.16/lxml 6.1.1/libxml2 2.14.6 and Python 3.13.5/lxml 5.4.0/libxml2 2.9.14. Use an installed trusted dependency or the official version in requirements.txt. No network, external schema lookup, account or paid service.

```sh
python qname_receipt.py audit examples/before.xml examples/after.xml --schema examples/records.xsd --schema-part examples/a.xsd --schema-part examples/b.xsd
python qname_receipt.py restore examples/before.xml examples/after.xml examples/partial-plan.json reviewed.xml --schema examples/records.xsd --schema-part examples/a.xsd --schema-part examples/b.xsd
```

1. Audit the two documents. The default stable identity is a direct unqualified id attribute; use --id-attr xml:id if that is the stable identifier. IDs must be globally unique and in the supported lexical subset. Identity is supplied by you, not proof of real-world identity.
2. Review element expanded names, attribute literals, resolved type namespace/local name, before/after lines and available existing aliases. A change can be intentional. A candidate requires the same ID, same expanded element name, same literal but different resolved type. A changed literal is an explicit edit to review, not a restore candidate. Invalid/unbound types and missing IDs are reported, not guessed.
3. Copy only plan_template to a separate JSON file. Add selections with candidate_id and one exact replacement string from that candidate's replacement_options. Preserve both file SHA-256s, identity attribute and schema catalog SHA (or null if none supplied). Empty selections are refused.
4. Run restore with those same inputs and, if used, the exact reviewed schema catalog. Specify a new .xml output; existing paths are refused. Source stays unchanged. Verify the new file using your application's usual schema/contract review.

Successful audit/restore JSON stdout exit 0; optional audit --fail-on-attention returns 3 for binding/identity/type issues, untracked typed nodes or invalid supplied XSD results. Lexical alias changes with the same expanded type alone do not raise attention. Refusal stderr exit 2. Do not redirect onto your input.

## Synthetic example

The catalog contains urn:example:A and urn:example:B, each defining a type named Value. Both accept common; only A accepts A-only and only B accepts B-only. The records schema explicitly imports both from provided local files.

- prefix: t:Value stays literal but t changes A to B. a:Value still resolves to A in the newer scope; eligible.
- default: unprefixed Value switches A to B as the default namespace changes. Same alias a:Value can restore it.
- shadow: its local t declaration stays bound to A; unchanged expanded type.
- rename: t:Value to a:Value is a lexical edit but the same expanded type A.
- edited: different literal and expanded type; no automatic restoration.
- blocked: all old A aliases are shadowed/unavailable on the new element; no new prefix declarations inferred.
- incompatible: old type A with A-only value, new type B with B-only value. Both input documents are XSD-valid, and the alias exists, but restoring A while retaining B-only would be invalid. The supplied actual XSD gate refuses output.
- New/removed IDs and a removed xsi:type attribute are reported; other contents and record order remain as revised.

The partial plan restores prefix and default only; actual XSD validation accepts the output. The invalid plan deliberately selects incompatible and is refused without creating output.

## Namespace and validation contract

XSD QName semantics use the containing element's in-scope namespace bindings. An unprefixed type uses that element's default namespace if present, otherwise no namespace. A QName is recorded as (exact namespace string, local name); no URI normalization or schema-type equivalence inferred. The supported lexical QName subset is ASCII NCName prefix/local without surrounding whitespace. Reserved xml/xmlns prefixes are outside the supported xsi:type lexical subset.

Only existing aliases in the target element's effective namespace scope are offered, including an unprefixed alternative if its default namespace matches the old target. No namespace declaration added, removed or rebound. If an old no-namespace type is now under a nonempty default namespace, a prefix cannot represent the empty namespace and the candidate is blocked. Unchanged literals whose meaning already agrees are not candidates.

The newer XML is parsed and reserialized as UTF-8 with an XML declaration, not byte-patched. A structural snapshot compares all unselected parsed attributes, expanded element names, element prefixes, effective namespace maps, text/tails, comments and tree depths with the reparsed output; selected attributes are separately checked for exact replacement and restored expanded QName. Unselected/untracked xsi:type literals and bindings are checked. This does not preserve attribute lexical layout, XML declaration, entity spelling, redundant namespace declaration positions, or digital signatures.

For the optional XSD gate, provide a root schema and each required import/include with explicit --schema-part. Their restricted basenames and exact bytes form an in-memory catalog fingerprint. The resolver handles only those exact listed schema locations; network/external paths, missing/implicit locations, redefine/override/notation, DTD and instance schema hints are refused. It compiles native lxml XMLSchema with no attribute-default insertion. Audit reports actual before/after validity and error type/count. Restore requires the supplied old document to be valid and the restored document to validate; the revised input may initially be invalid. Without a catalog, the tool verifies QName/structure only, never schema validity. Even XSD-valid data may violate other business rules.

Native XSD implementations may differ: in a controlled no-namespace schema import, an absent default declaration accepted the unprefixed Value in both tested libxml2 versions (2.14.6 and 2.9.14), while explicit xmlns="" was refused by both. The QName model treats both as empty namespace; schema results are actual native observations, not a claim of all validator behavior. See verification/ and use the schema gate for your target consumer.

Reports contain IDs, namespace URIs, literal types, lines and hashes, not ordinary element values. IDs/URIs/types and output documents may still be confidential. This is not an anonymizer or a general XML security sanitizer.

## Primary sources and difference

- [W3C XML Schema 1.0 Structures, QName resolution](https://www.w3.org/TR/xmlschema-1/) and [Datatypes QName](https://www.w3.org/TR/xmlschema-2/): a QName's value is namespace and local name, dependent on the namespace bindings in scope; xsi:type resolves a type definition.
- [lxml validation](https://lxml.de/5.4/validation.html) provides real XMLSchema validation. A validator establishes validity for the selected schema, not that a QName's meaning stayed the same across two valid documents. This tool adds stable-ID binding drift review, existing-alias alternatives and selected restoration with schema and unselected-structure gates.
- Existing ScopeKeyLedger explicitly excludes xsi:type; BaseTether reviews URI resolution, not type names. Local README/Masanori-Spec QName and xsi:type keyword search found no direct overlap. Limited screening, not exhaustive novelty.

## Strict scope

Trusted local UTF-8 XML 1.0, up to 4 MiB each, 40,000 nodes, 5,000 typed nodes, 256 bindings per scope, 512 characters per xsi:type literal. No BOM, DTD/entity declarations, external resolution, prolog/epilog siblings, processing instructions, XInclude, XML signature elements or xsi:schemaLocation hints. Comments within the root are allowed. No schema default type inference, other QName-valued attributes, QName list/union types, XSD type equivalence, XML signature preservation, mapping across changed element IDs, or new namespace construction. Global stable IDs are direct id or xml:id ASCII NCNames (max 128 chars). Only same-literal drift can be selected.

Plan ≤1 MiB, duplicate keys rejected. Explicit schema catalog ≤16 XSD files, each ≤1 MiB and 4 MiB total, unique ASCII .xsd basenames, no symlink file, explicit local import/include basenames. No XSD 1.1 guarantee, full schema-package or application semantic verification. Inputs remain private; parser is not a hostile-file sandbox. Real user files, other validation engines, Windows/macOS, application-specific schema behavior and demand unverified.

## Verification

```sh
python tests/oracle.py
/usr/bin/python3 tests/oracle.py
python tests/cli_guards.py
```

Independent model generates namespace scopes before constructing XML and compares actual SAX namespace events, owner matches, literal/expanded names, aliases, selected edits and unselected values. Real XMLSchema validation tests both prefixed and unprefixed types, both local type namespaces, incompatible values, empty namespace controls and gate behavior. Both installed lxml/libxml2 environments are checked separately. Each environment: 160 independently generated document pairs, 320 SAX inputs, 138 SAX-restored documents, 3,205 owner checks, 958 binding drifts (665 eligible, 293 blocked), 38 alias-only changes, 170 explicit literal edits, 353 selected restores, 138 deterministic result/receipt checks, 15 actual CLI audit/restore pairs. Each performed 120 actual XSD validation checks and 36 gate cases: 23 accepted (including 17 repaired invalid revised documents), 13 refused. The actual absent-vs-explicit-empty-default control and 55 CLI refusals are recorded in verification/.

Rebuild the worked examples:

```sh
python tests/fixtures.py rebuilt
python qname_receipt.py audit rebuilt/before.xml rebuilt/after.xml --schema rebuilt/records.xsd --schema-part rebuilt/a.xsd --schema-part rebuilt/b.xsd > rebuilt/audit.json
python tests/make_plans.py rebuilt
python qname_receipt.py restore rebuilt/before.xml rebuilt/after.xml rebuilt/partial-plan.json rebuilt/restored.xml --schema rebuilt/records.xsd --schema-part rebuilt/a.xsd --schema-part rebuilt/b.xsd > rebuilt/receipt.json
```
