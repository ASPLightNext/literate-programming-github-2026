Final project written defense
=============================

* Name: Zhexenbiyev Arsen
* GitHub userid: `ASPLightNext` (commits to CodeChat Editor as `Arsen-kbtu`)
* Project 1: htmd: subscript support
* Project 2: CodeChat Editor: `<fragment>` for Markdown 2

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/10)

* File:
  [`translation_approach.md`](https://github.com/ASPLightNext/htmd/blob/3df4b1e760b361ed00ec623a371f67f9f25f4c4b/translation_approach.md)

* Line number(s) in the modified file:
  [784-793](https://github.com/ASPLightNext/htmd/blob/3df4b1e760b361ed00ec623a371f67f9f25f4c4b/translation_approach.md?plain=1#L784-L793)
  (the rule),
  [817-827](https://github.com/ASPLightNext/htmd/blob/3df4b1e760b361ed00ec623a371f67f9f25f4c4b/translation_approach.md?plain=1#L817-L827)
  (step 3, its conditions) and
  [874-883](https://github.com/ASPLightNext/htmd/blob/3df4b1e760b361ed00ec623a371f67f9f25f4c4b/translation_approach.md?plain=1#L874-L883)
  (the rejected neighbor check, kept as future work), at commit `3df4b1e`

* Table entry from the associated spec review round:

  | Round     | Findings | Main changes made                                                                                                                                                   |
  | --------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 8 (rerun) | 0        | Rerun against the whitespace-only rule: every case behaves as specified with no neighbor inspection; the emitted-neighbor proposal was moved to a not-implemented note. |

Summary: htmd writes a subscript as Markdown (`~a~`) only when its content is
not empty, has both leading and trailing whitespace that can be moved outside
the tildes, and holds no unescaped `~`; every other subscript is serialized as
`<sub>…</sub>` in Faithful mode and written as its plain content in Pure mode.
This replaced our first design, which inspected the characters emitted around
the element.

Analysis: A single `~` in pulldown-cmark follows the rules of `_`, not `*`: it
cannot be intraword, so whether `~a~` reads as a subscript depends on the
characters just outside the element. Our first specification looked at those
characters in the emitted Markdown, and the implementation did so with deferred
private-use marker characters that were resolved after the surrounding text was
written. The instructor's review pointed out that this is impractical: htmd's
element handlers translate one element at a time and don't have easy access to
the characters outside it, and the emphasis section already faces the same
problem ([instructor comment](https://github.com/bjones1/htmd/pull/10#discussion_r4571055186)).
Following the emphasis approach, we dropped neighbor inspection entirely.
Moving the content's edge whitespace outside the tildes guarantees, on its own,
that the opening `~` follows whitespace and the closing `~` precedes it, so
`x<sub> a </sub>y` → `x ~a~ y` is correct whatever the neighbors are.

This made the handler local and stateless, like the emphasis handler, and the
marker machinery disappeared from both the specification and the code, along
with the problems the implementation reviews had raised about it: width
calculations that had to be corrected to keep genuine private-use characters,
and the risk of an unmatched marker being left in the output. The
rest of the section follows from the same rule. A subscript inside a subscript
needs no rule of its own: the inner one stays Markdown, which leaves an
unescaped `~` in the outer content, so the outer one is serialized, just as
`<em><em>a</em></em>` becomes `<em>*a*</em>`. Pure mode drops the tildes when
Markdown isn't safe, because `H~2~O` would read as literal tildes. Every `~` in
text is escaped as `\~`, so a literal tilde can never complete a delimiter.

We considered three alternatives. Checking the emitted neighbors (our original
design) covers more cases, such as `x <sub>i</sub> y` → `x ~i~ y`, but it needs
a post-pass over the output and markers that can collide with real text; we
kept it only as a "not implemented" note in case htmd later gains access to
neighboring text. Reusing the emphasis rule unchanged (only reject content that
starts or ends with punctuation) works for `*`, which may be intraword, but not
for `~`: `H~2~O` would still be text. Always serializing `<sub>` is simple and
lossless, but it gives up Markdown even where it is provably safe. The chosen
rule is conservative: some subscripts that could be Markdown are written as
HTML, but in exchange Faithful mode never loses information, and every `~a~`
htmd emits does read back as a subscript.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/170)

* File:
  [`server/src/processing/cache-spec.md`](https://github.com/ASPLightNext/CodeChat_Editor/blob/2371783b95264de168c5ac62646267a73656c84c/server/src/processing/cache-spec.md)

* Line number(s) in the modified file:
  [238-261](https://github.com/ASPLightNext/CodeChat_Editor/blob/2371783b95264de168c5ac62646267a73656c84c/server/src/processing/cache-spec.md?plain=1#L238-L261)
  (fragment boundaries and what counts as a block),
  [307-311](https://github.com/ASPLightNext/CodeChat_Editor/blob/2371783b95264de168c5ac62646267a73656c84c/server/src/processing/cache-spec.md?plain=1#L307-L311)
  (why `Fragment::content` stays in layer 3) and
  [362-366](https://github.com/ASPLightNext/CodeChat_Editor/blob/2371783b95264de168c5ac62646267a73656c84c/server/src/processing/cache-spec.md?plain=1#L362-L366)
  (the save/reopen round trip), at commit `2371783`

* Table entry from the associated spec review round:

  | Round | Findings                                   | Main changes made                                                                                                                                  |
  | ----- | ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 2     | 3 necessary (1 medium, 2 minor); 4 optional | Defined boundaries on HTML before hydration, explicitly listed the source-file rules being replaced, and corrected the formatted example and overlap statement. |

Summary: In a Markdown document, the blocks a fragment encloses are the element
children of the root of the HTML translated from Markdown, counted after
`<fragment>` content is moved out and after `<xref>` and backlink hydration,
but before gather lists are inserted; a paragraph holding only `<fragment>`
tags isn't a block.

Analysis: A fragment in a Markdown document encloses top-level blocks: its
section by default, or the anchor block plus `following` more blocks. The first
draft said only that blocks were "counted in the rendered HTML", and in places
described them in terms of the Markdown source. The LLM reviews found this
ambiguous and pointed out that hydration inserts a top-level
`<div class="cc-gather-items">` after every gather element, which would change
the counts. This matters because the extent decides `Fragment::content`, which
the cache pushes to every gather element listing the fragment. If gather lists
were counted, fragment content would depend on gather output (layer 5) while
gather output depends on fragment content: a cycle in which gathering changes
the fragment, which outdates the gather list, and so on. The spec already
excludes backlinks from fragment content (layer 4) for the same reason.
Counting before gather lists keeps the extent dependent only on the document's
own source, so `Fragment::content` stays in layer 3 and Markdown fragments need
no new cache layer and no new kind of dependency.

This shaped the implementation: `markdown_fragment_extent`,
`holds_only_fragments` and `top_level_index` in `processing.rs` work on the
parsed DOM inside the existing `hydrate_html` phase order, after `hydrate_dom`
and before `hydrate_gathers`, instead of in a separate Markdown scanner. A
gather element in the same document needs no special case, because fragment
contents are stored before gather lists are built. The rule that a paragraph
holding only `<fragment>` tags isn't a block keeps the extent stable across a
save: an unclosed tag alone in a paragraph is itself at the top level when the
file is opened, but saving closes it into `<p><fragment …></fragment></p>`; if
only one of those forms counted, `following="0"` would enclose a different
block after reopening. Because boundaries are never stored but recomputed from
the saved Markdown, this stability has to come from the rule itself.

We considered three alternatives. Counting on Markdown source lines fails
because Markdown isn't one block per line: a tag on a line next to paragraph
text joins that paragraph (review round 3 found that our "alone on its line"
wording was wrong for this reason), and one raw HTML block can produce several
elements; it would also need a second parser that disagrees with what the user
sees. Counting on the fully hydrated HTML is the simplest to describe, but it
creates the layer 5 cycle above, and adding a gather element would silently
shift every `following` count after it. Storing the computed boundaries in the
file was rejected so that the saved source holds only the tag the user wrote,
and so that edits which add blocks or change heading levels change the extent
on purpose.
