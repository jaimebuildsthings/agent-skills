# Style

When the project has a style guide, it wins over these rules.

## Sentences

- **Active voice**, so it is clear who acts: "The server rejects the request", not "The request is rejected".
- **Second person and imperative** for instructions: "Run the migration", not "The user should run the migration".
- **Present tense**: "The command returns a list", not "will return".
- **Verbs, not nouns made from them**: "configure", not "perform the configuration of".
- **Cut filler**: "in order to" becomes "to", "it is possible to" becomes "you can", and "there are" sentences start with their real subject.
- **Plain words** over jargon. Define a term the reader may not know where it first appears, and use that one term throughout.
- **Leave out** "simply", "easy", "just" and "obviously": they insult a reader who is stuck.
- **Write for a global reader**: no idioms, cultural references or jokes that need context.
- **Write what is true now.** Leave out "new", "currently" and plans for future versions.

## Structure

- **Sentence case** for titles and headings, with no ending punctuation.
- **Numbered lists** for steps in order; **bulleted lists** for everything else; **tables** to compare items across the same attributes.
- **Parallel structure**: list items and headings at the same level start the same way.
- **Short paragraphs**, about three to five sentences.
- **Descriptive link text** that says where it goes, never "click here" or "this page".

## Procedures

- Introduce the procedure with a sentence that adds context, not one that repeats the heading.
- One action per step, starting with the verb.
- **Condition before instruction**: "If the build fails, run `make clean`", not the reverse.
- **Goal before action** when the step's purpose is not obvious: "To keep logs, set `retain` to `true`."
- Mark optional steps with "Optional:".
- Show the result of a step when the reader needs it to continue.
- Link to a procedure that lives elsewhere instead of repeating it.

## Code and examples

- Introduce each sample with a sentence ending in a colon.
- Samples must run as written. Mark placeholders clearly, such as `<PROJECT_ID>`, and say what to replace them with.
- Keep commands separate from their output, so a reader can copy the command alone.
- Show omitted code with a comment in the sample's language, not "...".
- Put code, commands, file names, flags and values in `code font`. Put UI labels in **bold**.

## Accessibility

- Give every image alt text that says what the image shows, and never put information only in an image.
- Never rely on color or position alone: "the red button" or "the box on the right" fails some readers.
- Write dates unambiguously: "2026-03-04" or "March 4, 2026", not "3/4".
