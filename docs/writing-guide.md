# Writing guide for episode scripts

Each episode is a Markdown file in `episodes/`, named `<two-digit number>-<slug>.md` using the number and slug from
`course.toml`. A text-to-speech voice reads it aloud, and the same text is shown as the transcript.

## The listener

An adult who remembers school biology roughly: they have heard of DNA, genes and inheritance but could not explain
transcription. They are listening on a phone, often while walking, and cannot see a diagram or re-read a sentence.
They want to understand genetics properly, up to current work on epigenetic reprogramming.

## Length

2,100 to 2,300 words per episode (check with `wc -w`). At the voice's 160 words per minute that is 13 to 14 minutes.

## File format

- Body text only. Do not write the episode title or number: the renderer speaks "Episode N. Title." before the text.
- Three to six `## ` section headings. Headings appear in the transcript but are NOT spoken, so the text must read
  correctly without them.
- The last section is `## Recap`: four to six sentences restating the main points, then one sentence saying what the
  next episode covers. The final episode ends with a course summary instead.
- Plain paragraphs separated by blank lines. No lists, tables, bold, italics, links, footnotes, block quotes or code.

## Writing for the ear

- One idea per sentence. Mostly short and medium sentences. No nested clauses that make the listener hold a thought.
- Define every new term in the sentence where it first appears, then keep using the same term. Do not vary terms
  for elegance: if it is "transcription factor" once, it is "transcription factor" every time.
- Repeat nouns rather than relying on "it", "this" or "the former" across sentences.
- Say where you are going at the start of a section and restate the result at the end. Repetition that would be
  padding on a page helps a listener.
- Use a term from an earlier episode freely, with a few words of reminder the first time it reappears. The syllabus
  lists what each episode introduces. Do not use a term from a later episode without defining it.
- Few numbers, rounded, and only when they help: "about three billion base pairs", not "3.05 billion".
- Describe structures in words in a fixed order (outside to inside, or start to end), since there is no picture.

## Text the voice can read

- No symbols: write "percent", "five-prime end", "micrometres", "to" instead of an arrow or dash range.
- No parentheses or square brackets. Put the aside in its own sentence or drop it.
- No abbreviations such as "e.g.", "i.e.", "etc.", "vs".
- Write numbers as words, except four-digit years ("2006") and names that contain digits ("Oct4", "H3K27me3").
- Write gene, protein and technique names in their standard form ("mRNA", "CRISPR", "DNMT1", "Oct4"). Pronunciation
  is fixed centrally in `lexicon.toml`, so do not respell names phonetically.
- Prefer the spoken-out name where one exists: "messenger RNA" on first use and "mRNA" afterwards, "microRNA" rather
  than "miRNA", "long noncoding RNA" rather than "lncRNA".
- When a notation is itself worth knowing, explain it aloud once. For example: "This mark is written H3K27me3. H3 is
  the histone, K27 is lysine number twenty-seven, and me3 means three methyl groups."
- British spelling.

## Style

- State things directly. No decorative metaphor, no flourish, no hype words ("fascinating", "incredible",
  "remarkable", "journey", "unlock", "the secret of"). No rhetorical questions used as filler; a real question that
  the next sentences answer is fine.
- Analogies only when they explain a mechanism, and say where the analogy stops working.
- No greetings, sign-offs, "welcome back", "in this episode we will", or "thanks for listening". Start with the
  question the episode answers and, from episode 2 on, one or two sentences linking it to what came before.
- Speak to the listener as "you" where natural. No first-person narrator persona.
- Order material for understanding, not by date of discovery. Name an experiment or a scientist only when the
  experiment explains the idea or the name is one the listener will meet again (Yamanaka, Waddington, Horvath).

## Accuracy

- State only what is well established, and say plainly when something is uncertain, disputed or preliminary. The
  later episodes cover active research: separate "shown in mice" from "shown in people", and "one study" from
  "replicated".
- Give years for key studies in running text ("in 2006"), not citations.
- Do not invent figures. If you are not sure of a number, give the order of magnitude or leave it out.
- Knowledge is current to 2026. For fast-moving topics say "as of 2026".
