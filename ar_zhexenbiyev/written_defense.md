Written defense: Arsen Zhexenbiyev
==================================

Projects: htmd Subscript ([bjones1/htmd#10](https://github.com/bjones1/htmd/pull/10))
and Markdown fragments in the CodeChat Editor
([bjones1/CodeChat_Editor#170](https://github.com/bjones1/CodeChat_Editor/pull/170)).

Design decision 1: write a subscript as Markdown only when its own edge whitespace makes it safe
------------------------------------------------------------------------------------------------

### Links

* Pull request: [bjones1/htmd#10](https://github.com/bjones1/htmd/pull/10).
* Instructor review that prompted the change:
  [comment on `translation_approach.md` line 794](https://github.com/bjones1/htmd/pull/10#discussion_r4571055186)
  ("This is impractical -- htmd doesn't have easy access to characters outside
  the subscript block. See the spec for emphasis/strong emphasis.").
* Specification:
  [`translation_approach.md` lines 784-793](https://github.com/ASPLightNext/htmd/blob/3df4b1e760b361ed00ec623a371f67f9f25f4c4b/translation_approach.md#L784-L793)
  (the rule),
  [lines 817-827](https://github.com/ASPLightNext/htmd/blob/3df4b1e760b361ed00ec623a371f67f9f25f4c4b/translation_approach.md#L817-L827)
  (step 3, the conditions), and
  [lines 874-883](https://github.com/ASPLightNext/htmd/blob/3df4b1e760b361ed00ec623a371f67f9f25f4c4b/translation_approach.md#L874-L883)
  (the rejected neighbor check, kept as future work).
* Table entries in
  [`submission.md`](https://github.com/ASPLightNext/htmd/blob/3df4b1e760b361ed00ec623a371f67f9f25f4c4b/submission.md):
  part 3, round 1 (the original "neighbors now come from the emitted Markdown"
  rule) and round 8 (rerun) ("Rerun against the whitespace-only rule: every
  case behaves as specified with no neighbor inspection; the emitted-neighbor
  proposal was moved to a not-implemented note").

### Summary

A single `~` in pulldown-cmark follows the rules of `_`: it cannot be
intraword, so whether `~a~` reads as a subscript depends on the characters
just outside the element. Our first specification looked at those characters
in the emitted Markdown, and the implementation did this with deferred
private-use marker characters that were resolved after the surrounding text
was written. After the instructor's review we dropped all neighbor inspection.
htmd now writes `~content~` only when the content is not empty, has leading
*and* trailing whitespace that can be moved outside the tildes, and holds no
unescaped `~`. Every other subscript is serialized as `<sub>…</sub>` in
Faithful mode and written as its plain content in Pure mode.

### Analysis

**Why it matters.** This decision sets what the subscript handler is allowed
to know. htmd's element handlers translate one element at a time and return
its Markdown; they do not see the text that will be emitted before or after
it. A rule that needs those characters either can't be implemented in this
architecture or forces a second pass over the output. Moving the edge
whitespace outside the tildes guarantees, on its own, that the opening `~`
follows whitespace and is followed by non-whitespace, and the reverse for the
closing `~`. So the result is correct whatever the neighbors are
(`x<sub> a </sub>y` → `x ~a~ y`).

**How it shaped the design.** The handler became local and stateless, like
the emphasis handler. The marker machinery was removed from both the
specification and the code. With it went a class of bugs that the
implementation reviews had found: real characters in the private-use range
being mistaken for markers, and unmatched markers left in the output. The rest
of the section follows from the same rule:

* nested subscripts work like emphasis inside emphasis (the inner one stays
  Markdown and the outer one is serialized, because its content now holds an
  unescaped `~`);
* Pure mode drops the tildes when Markdown isn't safe, because `H~2~O` would
  read as literal tildes;
* every `~` in text is escaped as `\~`, so a literal tilde can never complete
  a delimiter.

**Alternatives rejected.**

1. *Check the emitted neighbors* (our original design). It covers more cases,
   such as `x <sub>i</sub> y` → `x ~i~ y`. But it needs a post-pass, and the
   markers it relies on can collide with real text. The instructor judged it
   impractical, and the review rounds bore that out. We kept it as a
   "not implemented" note in case htmd later gains access to neighboring text.
2. *Use the emphasis strategy unchanged* (only check that the content doesn't
   start or end with punctuation, and escape neighbors with character
   references). This works for `*`, which may be intraword, but not for `~`,
   which can never be intraword. `H~2~O` would still be text.
3. *Always serialize `<sub>`.* This is simple and lossless, but it gives up
   Markdown even where it is provably safe.

The chosen rule is conservative. Some subscripts that could be Markdown are
written as HTML. In exchange, Faithful mode never loses information, and every
`~a~` htmd emits really does read back as a subscript.

Design decision 2: count Markdown fragment blocks on the translated HTML, before gather lists
---------------------------------------------------------------------------------------------

### Links

* Pull request: [bjones1/CodeChat_Editor#170](https://github.com/bjones1/CodeChat_Editor/pull/170).
* Specification:
  [`server/src/processing/cache-spec.md` lines 238-261](https://github.com/ASPLightNext/CodeChat_Editor/blob/2371783b95264de168c5ac62646267a73656c84c/server/src/processing/cache-spec.md#L238-L261)
  (fragment boundaries and what counts as a block),
  [lines 307-311](https://github.com/ASPLightNext/CodeChat_Editor/blob/2371783b95264de168c5ac62646267a73656c84c/server/src/processing/cache-spec.md#L307-L311)
  (why `Fragment::content` stays in layer 3), and
  [lines 362-366](https://github.com/ASPLightNext/CodeChat_Editor/blob/2371783b95264de168c5ac62646267a73656c84c/server/src/processing/cache-spec.md#L362-L366)
  (the save/reopen round trip).
* Table entries in
  [`submission.md`](https://github.com/ASPLightNext/CodeChat_Editor/blob/2371783b95264de168c5ac62646267a73656c84c/submission.md):
  Dustin Johnson's specification round 2 ("Defined boundaries on HTML before
  hydration"), and Aruzhan Matzhan's specification rounds 1 ("it didn't say
  when blocks are counted relative to hydration") and 2 ("a paragraph holding
  only `<fragment>` tags isn't a block").
* LLM finding:
  [`review.md` finding 2](https://github.com/ASPLightNext/CodeChat_Editor/blob/2371783b95264de168c5ac62646267a73656c84c/review.md#L22-L30).

### Summary

In a Markdown document, a fragment encloses top-level blocks: its section by
default, or the anchor block plus `following` more blocks. The first draft
said only that blocks were "counted in the rendered HTML". In places it also
described them in terms of the Markdown source. The LLM reviews pointed out
that this was ambiguous, and that hydration inserts a top-level
`<div class="cc-gather-items">` after every gather element, which would change
the counts. We decided that blocks are the element children of the root of the
HTML translated from Markdown. They are counted after `<fragment>` content is
moved out and after `<xref>` and backlink hydration, but before gather lists
are inserted. A paragraph holding only `<fragment>` tags is not a block.

### Analysis

**Why it matters.** The extent decides `Fragment::content`. The cache stores
that content and pushes it to every gather element that lists the fragment.
If the gather lists were counted, a fragment's content would depend on gather
output (layer 5), while gather output depends on fragment content: a cycle.
Gathering would then change the fragment, which would outdate the gather list,
and so on. The spec already excludes backlinks from fragment content (layer 4)
for exactly this reason. Counting before gather lists means the extent depends
only on the document's own source. So `Fragment::content` stays in layer 3,
and Markdown fragments need no new cache layer and no new kind of dependency.

**How it shaped the design.** The implementation (`markdown_fragment_extent`,
`holds_only_fragments`, `top_level_index` in `processing.rs`) works on the
parsed DOM in the existing `hydrate_html` phase order. It runs after
`hydrate_dom` and before `hydrate_gathers`, rather than with a separate
Markdown scanner. A gather element in the same document needs no special case,
because fragment contents are stored before gather lists are built. The
"paragraph of only `<fragment>` tags isn't a block" rule keeps the extent
stable across a save. An unclosed tag alone in a paragraph is at the top level
when the file is opened, but saving closes it into `<p><fragment …></fragment></p>`.
If only one of those forms were a block, `following="0"` would enclose a
different block after reopening. Boundaries are never stored. They are
recomputed from the saved Markdown, so this stability has to come from the
rule itself.

**Alternatives rejected.**

1. *Count on Markdown source lines.* Markdown is not one block per line. A tag
   on a line next to paragraph text joins that paragraph (CommonMark paragraph
   continuation; round 3 found that our "alone on its line" wording was wrong
   for this reason). A raw HTML block can also produce several elements. This
   would need a second parser and would disagree with what the user sees.
2. *Count on the fully hydrated HTML.* It is the simplest to describe, but it
   creates the layer-5 cycle above, and adding a gather element would silently
   shift every `following` count after it.
3. *Store the computed boundaries in the file.* Rejected so that the saved
   source keeps only the tag the user wrote. Edits that add blocks or change
   heading levels are meant to change the extent.
