# Writing style

This file says how the specification and the proposals are written.
Every review checks a change against this file.

## Terms

Use the terms that §3 of the specification defines, with the meaning
it gives them:

- stack, stack root
- agent client, agent stack client
- plugin
- launcher
- builder
- consumer
- runtime
- dependency set
- content-addressed store

§6.2 adds two words: a stack *carries* its agent client, or it
*borrows* it.

Use one term for one thing, and one thing for one term. Do not use a
synonym to vary the text.

The reference implementation says *harness* for an agent client. Use
*agent client*, except in a quote from the implementation.

## Normative words

The specification defines no requirements of its own (§2). It writes
recommendations with SHOULD, SHOULD NOT and MAY, as RFC 2119 and
RFC 8174 define them.

- Do not write `MUST`, `MUST NOT`, `SHALL` or `REQUIRED`, except in a quote
  from a composed specification or in a proposed amendment to one.
- Write a recommendation in capitals. Lowercase "should", "must" and
  "may" do not make a recommendation. Do not use them where a reader
  can read one as a recommendation.

## Writing rules

The writing rules come from ASD-STE100, Simplified Technical English.
Use its rules. Do not check words against its dictionary. The terms
above and the RFC 2119 keywords are technical words for these rules.

In normative text, apply the rules strictly. Normative text is a
numbered recommendation, a layout, a launch step, a field list, or a
checklist.

- Write a procedure sentence in 20 words or fewer.
- Write a descriptive sentence in 25 words or fewer.
- Write one topic in a sentence.
- Use the active voice.
- Do not make a noun cluster of more than three words.
- Give one meaning to a word.

In rationale, use the rules as a ceiling. Rationale is a motivation,
a considered alternative, a design decision, or an open question.
An argument can use longer sentences. Rewrite a sentence that breaks
two rules, or that a reader must read two times.

In all other text, use the rules as a ceiling, as for rationale.

Everywhere:

- Do not use marketing words.
- Do not add words that only soften a statement.

## Markdown

- Wrap lines at 80 columns or fewer. Code blocks and table rows are
  the exceptions.
- Write a table separator row with spaces: `| --- | --- |`.
- Put a blank line before and after a heading, a list, and a code
  block.
- Keep section numbers, headings and anchors. Other documents refer
  to them.
