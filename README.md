# XPathOrderReceipt v1.0

[配布ZIPをダウンロード](./XPathOrderReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline compatibility workbench for XPath 1.0 positional predicates in
bounded XML extraction profiles. Detect node selection drift from reverse
axes, per-context versus grouped positional filtering, and attribute-filter
order. Preserve selected old intermediate/final steps and protect all
other candidate steps, with the minimum explicitly authorized
scope/ordering flips.

## Problem

For a record history, preceding-sibling::item[1] selects the nearest
preceding sibling in reverse-axis order. Parenthesizing the complete
node-set and then applying [1] selects the earliest sibling in document
order instead. With multiple input contexts, selecting the first child
of each context makes a different node-set from picking the first child
of their union. Filtering by @kind before selecting position 1 also differs
from picking position 1 first and then filtering by @kind.

Even when a final result converges or two values are identical, different
intermediate node identity is a real extraction drift. Examples include
multiple packing groups, selecting the latest status before an event,
choosing the first qualifying item for each group, and deduplicating
results from overlapping contexts.

This workbench models a small explicit subset and captures every query step,
including stable physical node IDs, tag, kind and value. It never changes the
XML or arbitrary XPath source code. It changes only authorized scope/order
fields of a declared candidate TSV profile.

## Quick start

Python 3.12 or 3.13 standard library only for audit/apply/undo.
Optional native consumer/tests use lxml and its libxml2 XPath 1.0 evaluator
(verified lxml 6.1.1/libxml2 2.14.6 and lxml 5.4.0/libxml2 2.9.14).
Extract this ZIP into a directory and choose nonexistent output filenames:

    python xpath_order_receipt.py audit examples/03-local-first-per-parent/old.tsv examples/03-local-first-per-parent/candidate.tsv examples/03-local-first-per-parent/cases.json examples/03-local-first-per-parent/control.json receipt.json

    python xpath_order_receipt.py apply examples/03-local-first-per-parent/old.tsv examples/03-local-first-per-parent/candidate.tsv examples/03-local-first-per-parent/cases.json examples/03-local-first-per-parent/control.json receipt.json repaired.tsv

    python xpath_consumer.py repaired.tsv examples/03-local-first-per-parent/cases.json observed.json

    python xpath_order_receipt.py undo receipt.json repaired.tsv restored.tsv

Audit returns 0 for ready, 3 for hold (no authorized joint solution), and
writes a receipt in either case. Apply/undo return 0 for success, 2 for
malformed input, stale/altered receipt, hold, changed patched profile
or existing output. Consumer returns 0 after native observations, 2 on
invalid input/unavailable lxml/native failure. No existing file is
overwritten. The pure model needs no lxml, network, account or paid service.
The consumer constructs fixed XPath expressions only from validated
declarations, and never accepts arbitrary XPath code, loads schemas,
external DTDs or real user application settings.

## Input

### Old and candidate profile TSVs

UTF-8, 1–4 step rows, each exactly eight literal TAB-separated fields
(step, stable step ID, axis, tag, kind filter, position, scope, order).
Example (spaces for readability; actual tabs in examples):

    step   select   child   item   ok   1   local   kind-first

The old/candidate step ID lists must match in identity and order,
representing corresponding extraction stages. Axes, tags, filters and
position values can differ across releases; the repair can only flip
scope/order. IDs for steps, nodes, concrete tags and nonempty filter values
are lowercase ASCII letter followed by up to 31 lowercase letters,
digits, underscores. Step IDs unique. No XML namespace or prefixed QName.

Axes: child, descendant, descendant-or-self, self, parent,
ancestor, ancestor-or-self, preceding-sibling, following-sibling,
preceding, following. Only elements are selected, including wildcard *
or a concrete tag (document root node, attributes, text etc. are outside
the node test). The XPath meanings apply: preceding excludes ancestors,
following excludes descendants; for parent of document element there is
no matching parent element. Reverse document order for ancestor /
ancestor-or-self / preceding / preceding-sibling (parent is singleton).
The input context is an element identity set, not XPath string code.

Kind filter: - means absent; an empty field means compare @kind to the
empty string (not missing attribute); otherwise exact ASCII ID. Position:
- means absent; integer 1 through 8 or last. Scope: local (axis step
predicates per current context using the axis's positional order, then
union), or global (union/deduplicate all raw step candidates in document
order, then apply predicates as a filter expression). Without position
scope must be local. Order: kind-first or position-first. The latter
requires both predicates; otherwise kind-first. Position is taken among
nodes surviving preceding predicates, not original ordinal in the XML.

Generated XPath forms for nonempty kind and position with preceding
sibling axis (P is an expression returning current contexts):

    (P)/preceding-sibling::item[@kind='ok'][1]
    ((P)/preceding-sibling::item)[@kind='ok'][1]
    (P)/preceding-sibling::item[1][@kind='ok']
    ((P)/preceding-sibling::item)[1][@kind='ok']

Blank and # comment lines, LF/CRLF or no final newline allowed; no BOM,
bare CR, XML-separator/NUL characters. 64,000 bytes per profile.

### Casebook JSON

Array of 1–24 records, exactly id (unique step-style ID), xml (string
containing bounded XML), contexts (1–12 existing unique element IDs),
selected (0–4 unique existing step IDs). For each selected stage, exact
old **output element sequence** must be reproduced; all other stages
must exactly match the original candidate sequence. XML document is the
same for old, candidate, and repaired evaluation of this case; multiple
cases may supply different documents and context sets. Context list order
is not semantic; XPath starts with a union of the uniquely identified
elements. Normalized output node sequence is document order as verified
with the two native libxml2 versions, including each node once. The
XPath 1.0 node-set itself is not an ordered sequence data type.

    [
      {"id":"prior_status",
       "xml":"<doc id=\"root\"><item id=\"a\" kind=\"ok\" value=\"first\"/><item id=\"b\" kind=\"ok\" value=\"last\"/><item id=\"c\"/></doc>",
       "contexts":["c"],"selected":["select"]}
    ]

Every output node includes id, tag, kind and value, with null for a
missing optional attribute and "" for explicitly empty. The identity
is an ordinary unique id attribute, not a DTD ID type or XPath id()
function. Exact output identity and order matter; equal values alone
do not pass. Each result's per-stage trace has scope/order/axis, input
context IDs, tag-matched axis visit count and distinct candidates before
predicates, plus up to three context examples with first eight axis-order
candidate IDs and remaining count. These traces diagnose differences,
but only full output node lists are the preservation contract. Intermediate
outputs matter even if final nodes agree. All lookups use parsed attribute
values, no schema/default or source-byte equality claim for XML.

Restricted XML: UTF-8 when generated for native evaluation, 1–32,000
code points per case, <=80 elements, <=12 nesting levels including the
root. Every element has unique id; optional kind (empty or ID) and
value (0–128 Unicode code points, no control/surrogate/line or paragraph
separators), no other attributes or namespace declarations. Only
whitespace character data between elements. XML attribute/character
reference parsing follows the actual parsers; value semantics, not XML
lexical spelling, are observed. XML declaration, DOCTYPE, ANY entity
declaration, comment, CDATA, processing instruction, namespace declaration
(including unused prefixes) and embedded forbidden characters are refused
before native evaluation. Predefined and valid numeric references inside
attributes are allowed. The pure parser uses ElementTree with start-ns
rejection; actual lxml parser uses resolve_entities=False, no_network=True,
load_dtd=False and huge_tree=False. This is an intentionally restricted
non-executable data form, not a generic XML security guarantee.

### Control JSON

Exactly max_edits (integer 0..8) and flips (array of 0–8 unique records
with step and field, scope/order). A scope flip must target a step with an
active position predicate; an order flip must have both active kind/position.
Each costs one edit. Other fields/axes/values/step positions/documents are
not changed. Example:

    {"max_edits":2,
     "flips":[{"step":"select","field":"scope"},
              {"step":"select","field":"order"}]}

Ordinary inputs max 512,000 bytes, receipt max 16,000,000 bytes.
JSON duplicate keys, nonfinite constants, unexpected fields, invalid types
and references are refused. Only synthetic or appropriately authorized
nonpersonal XML should be used; no secrets.

## Method and exactness

The model builds a document-order array and parent/child/subtree
relationships for elements. For each current context it generates
axis-ordered candidates matching the tag. Apply kind/position predicates
to each local group in step order and then union/deduplicate, or
union/deduplicate first and apply both to document-order candidates
for global. Every next step takes the previous result set (normalized
document order).

Independent oracle parses XML into a DOM tree and assigns tuples of
sibling ordinals to nodes. Axes are derived from path tuple prefix /
relative order / shared-parent relationships; positional filtering is
computed by enumerating numerical positions. Candidate edit combinations
are independently enumerated as Boolean assignments. Native lxml
evaluation of each prefix of the generated XPath expression verifies the
actual XPath sequence including grouped filters and reverse axes. The
consumer is standard lxml XPath, not a simulation of native output.

The solver enumerates all feasible subsets of up to eight authorized
field flips in increasing number of edits, evaluates every case/step, and
retains every minimum solution at the first successful cost. Lexicographic
(step ID, field) determines the representative. This is exact minimality
within the finite approved set (at most 256 subsets), not a claim about
unrecorded XML/queries or arbitrary XPath alternatives. A correction may
be vetoed by a protected intermediate or later step, even if selected
steps alone can be repaired. In the event of no coherent solution hold.

Ready receipt includes chosen field flips, original candidate bytes,
exact SHA-256 input digests, repaired digest, compared observations,
minimum solutions and tested count. Apply re-audits every original and
requires exact canonical receipt bytes; it writes a new profile changing
only selected candidate scope/order fields. Unchanged line content,
comments, all line endings and final-newline presence stay identical.
No-op is byte-identical. Undo verifies original candidate digest,
recomputes declared field flips, checks patched bytes/digest and restores
exact original profile bytes. Hashes guard mismatch, not authenticity.
Receipt contains original candidate and observed values/IDs, so keep
private. Full input XML is not copied into the receipt; its casebook
hash ties it to the originating input.

## Official sources and existing alternatives

- W3C [XPath 1.0 §2.2/2.4](https://www.w3.org/TR/1999/REC-xpath-19991116/#predicates)
  defines axis order and predicate context positions, and
  [§3.3](https://www.w3.org/TR/1999/REC-xpath-19991116/#node-sets)
  explicitly distinguishes preceding::foo[1] from (preceding::foo)[1].
  The [abbreviated syntax](https://www.w3.org/TR/1999/REC-xpath-19991116/#path-abbrev)
  also motivates the per-context vs grouped first-child difference.
  These are existing language rules, not novel XPath semantics.
- [lxml XPath/XSLT documentation](https://lxml.de/6.0/xpathxslt.html)
  documents standard libxml2 XPath evaluation; [xmllint](https://gnome.pages.gitlab.gnome.org/libxml2/xmllint.html)
  and [XMLStarlet](https://xmlstar.sourceforge.net/doc/UG/ch03.html) document
  direct XPath/XML querying. They are complementary engines/tools for
  evaluating declared queries. This project's concrete addition is
  two-release intermediate/final element identity contracts, protected
  candidate observations, bounded minimum predicate field repairs and
  byte-reversible profile evidence. It does not replace a full XPath engine.
- Existing StoreReceipt deals with DOCX custom XML-linked content and
  physical node identity; TemplateDispatchReceipt with XSLT template
  priority. This work models step-predicate placement and positional
  context rather than office binding or template dispatch.

Comparison based on documentation/observed source-language operations,
not exhaustive market research or a patent claim. No competitor binary
or external code installed/copied; actual lxml uses installed libraries.

## Verification

Linux, Python 3.12.16 with lxml 6.1.1/libxml2 2.14.6; Python 3.13.5 with
lxml 5.4.0/libxml2 2.9.14. Both passed:

- Independent DOM path oracle and independent Boolean-state search:
  183 contracts, 575 cases, 1,315 step-case observations, 938 allowed
  candidate states, 15,722 real XPath evaluations / 3,370 native result
  nodes per runtime, including 4,257 dense axis/group/order/predicate
  observations. 162 ready, 21 hold, 138 no-op, 27 selected step restorations,
  437 protected steps, 22 collateral-veto states, 162 verified inverses.
  One multiple-minimum contract. 24 same-final/intermediate differences,
  seven same-value/identity differences. Unique eight-field repair with
  all 256 subsets explored and independently checked.
- Actual public CLI on 36 synthetic examples, 54 case rows, 97 step-cases:
  32 repair/undo successes, four hold/application refusals, 104 native
  consumer CLI processes / 285 native XPath evaluations per runtime.
  Guards: 20 invalid profiles, 27 invalid XML forms (including DTD,
  namespace and injection-shaped syntax), 19 malformed casebooks, 11
  malformed controls, 66 consumer refusals, stale/altered inputs and
  receipts/existing outputs, successful 6,141,431-byte receipt apply/undo.

See verification/*.json and per-example files. For replay use a separate
fresh extraction, move examples aside first (generator requires it not
to exist):

    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/fixtures.py

Only the bounded element-node XPath 1.0 axis/attribute equality/position
subset above is supported. No arbitrary XPath, namespaces, XML declarations,
DTD/schema/entities beyond standard references, text/attribute/node tests,
arithmetic/functions other than position index/last, complex predicates,
XPath variables/functions outside generated expression, arbitrary context
string, extensions, XPath 2/3 or streaming, other engines or real XML
document/application integrations. No market demand or performance claim.
MIT license.
