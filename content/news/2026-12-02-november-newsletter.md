---
title: "November 2026 in Rustvim"
date: 2026-12-02
category: news
url: /news/2026/november/
---

November's development focused on two closely related parts of the editor:
multibyte text handling and window-line rendering. The multibyte migration
is now complete. Work on `win_line`, the function that turns a buffer line
into screen rows, continues.

The goal remains the same: move the editor's implementation into
maintainable Rust while preserving the editing behavior, configuration,
and plugin interfaces we already use.

The multibyte subsystem handles much more than decoding UTF-8. It helps
determine how characters form display clusters, how many terminal cells
they occupy, where the cursor can move, how words are classified, and how
text changes case or converts between encodings.

Most of this migration took place during November. The final removal of
`mbyte.c` landed on December 1, just before this update. Its
responsibilities now live in Rust modules, with interfaces that let the
remaining C code continue using them.

The implementation separates general Unicode operations into
`rustvim_unicode` and editor-specific behavior into
`rustvim_core::mbyte`. This keeps Unicode properties and byte decoding
separate from options such as `ambiwidth`, `iskeyword`, and user-defined
character widths.

Unicode property tables are generated from vendored Unicode 18.0.0 data.
Together with Rust's `unicode-segmentation` library, this replaces the
previous `utf8proc` dependency, which has been removed from the build.

Compatibility makes this work more involved than replacing C functions
with standard Rust string operations. An editor must handle malformed and
incomplete byte sequences, and existing behavior sometimes depends on
those bytes being preserved. The migration therefore uses byte-oriented
APIs and explicit decoding results where ordinary Rust strings would be
too restrictive.

Display width adds another distinction. An `e` followed by a combining
acute accent occupies three UTF-8 bytes and contains two codepoints, but
normally appears as one character in one terminal cell. Keeping source
bytes, character boundaries, and screen widths distinct is essential for
both editing and rendering.

The rendering work tackles these distinctions inside `win_line`. Its
implementation is already in Rust on the development branch, but the
migration remains **work in progress**. Moving the code into a Rust file
was an initial step; the continuing work replaces inherited pointer-based
state and control flow with clearer ownership and smaller operations.

During November, this included separating the screen-row loop from the
cell-drawing loop, making source byte offsets explicit, bounding decoding
and scrolling by line length, and extracting operations for row prefixes,
glyph placement, highlighting, and row submission. Status columns, virtual
lines, selection highlighting, and spelling state also received attention.

Rendering must preserve interactions between wrapping, concealment,
virtual text, syntax highlighting, spell checking, and editor callbacks.
Some callbacks can invalidate previously borrowed buffer text. The
implementation therefore needs explicit boundaries around those calls,
with source progress retained independently of a temporary text pointer.

Regression coverage grew alongside both migrations. Added tests exercise
character-width overrides, malformed input, grapheme handling, concealment
priorities, scrolling with spell checking, and virtual-text highlight
callbacks. The multibyte tests also include checks that decoding stops
before unreadable memory.

November also brought the launch of the
[Rustvim Book](https://book.rustvim.org/). Documentation is developing
alongside the implementation, with new source walkthroughs for Unicode and
multibyte processing and a glossary explaining the different units used to
describe text and screen layout.

The next focus is completing the `win_line` migration: reducing the
remaining unsafe implementation code, clarifying its interfaces with C,
and checking behavior as each part changes. Completing the rendering
migration remains the milestone for [Rustvim 0.1.0](/roadmap/).

Follow development in the
[Rustvim repository](https://github.com/tupos/rustvim), and report rendering
or text-handling regressions with a small reproducible example. Those
examples help preserve the behavior that makes Vim and Neovim familiar.
