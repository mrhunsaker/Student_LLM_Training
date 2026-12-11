# Student AI Literacy and Accessibility Training

A student-facing AI literacy course for grades 6–12, designed for students who are blind or have low vision as well as their sighted peers.

The course introduces generative AI, practical learning uses, accessibility opportunities, limitations, privacy, bias, misinformation, academic integrity, and responsible use. It emphasizes that AI can support learning and access but must not replace a student's thinking or be passed off as the student's own work.

## Read the course
The mdBook source is in [my-book/src](my-book/src/). The table of contents is [SUMMARY.md](my-book/src/SUMMARY.md). The book is configured in [book.toml](my-book/book.toml).

## Accessibility commitments
- Text-first instruction; no essential information conveyed only by images or color.
- Semantic Markdown headings and lists.
- Descriptive links and meaningful navigation labels.
- Keyboard-first and screen-reader-aware activities.
- Equivalent nonvisual options for visual tasks.
- Clear guidance for screen readers, braille displays, magnification, and other access methods.
- Explicit distinction between assistive technology and AI-generated work.
- Accessibility testing of the rendered book, not just its source.

## Course structure
Thirteen lessons move from AI foundations to practical use, prompting, verification, privacy and bias, academic integrity, image and document access, screen-reader navigation, AI-enabled accessibility, a responsible-use capstone, appropriate task selection, and mental-health safety. The course includes a knowledge check, practice activities, a student AI use agreement, and accessibility testing resources.


The curriculum includes dedicated lessons on AI-enabled accessibility (JAWS PictureSmart AI, NVDA vision add-ons, AI agents, and persistent accessibility instructions), appropriate student task selection (project building, coding practice, source-grounded review quizzes, and academic integrity), and parasocial attachment, emotional dependence, mental-health risks, and human help-seeking. Student-facing admonitions use the mdbook-admonish preprocessor; see the build instructions below.

## Build and preview
Install [mdBook](https://rust-lang.github.io/mdBook/) and the [mdbook-admonish](https://tommilligan.github.io/mdbook-admonish/) preprocessor. From the repository root, run:

```sh
cargo install mdbook-admonish --vers "1.5.0" --locked
mdbook-admonish install my-book
cd my-book
mdbook build
mdbook serve
```

The admonition preprocessor and its stylesheet are required to render the student-facing note, warning, and danger callouts correctly. Re-run `mdbook-admonish install my-book` when upgrading the preprocessor so its stylesheet assets stay current.

Check the repository's Actions and Pages settings for deployment status.

## Age and safety
Use only tools approved by the school and family and permitted for the student's age. Students can complete the core course without creating an AI account or submitting personal information. Activities use fictional examples.
