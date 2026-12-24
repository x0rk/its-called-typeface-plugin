---
name: choose-a-typeface
description: "Use when someone asks about type for what they are making: which font or typeface to use for a website, an app, a brand or logo, a deck, a poster, a menu or anything else people will read; a better one than they have; which go together; whether one is free for commercial use; what font is in a picture; or to put a typeface they chose into their page, app or project. Chooses typefaces with the \"it's called typeface MCP\" tools and shows them in the user's own words before anything in their work changes. Not for a font size, converting or debugging a font file, or design work where nobody asked about type."
---

# Choosing a typeface

Use the "it's called typeface MCP" tools (the `typeface` server). They read a catalogue of typefaces tagged by mood,
use and class, with each family's licence. Recommend from the catalogue rather
than from memory: it knows what each family is licensed for.

## Only when asked

Use these tools when the user asks about type, or says yes when you offer.

- **Offer, don't act.** If you are designing something and the user hasn't
  mentioned type, you may offer once, in one line, to find a typeface for it.
  Call nothing until they say yes. If they don't take it up, leave type alone.
- **Each call uses one of the user's AI credits.** Don't look around for its own
  sake.
- **Their type is theirs.** If the project already sets one (a design system, a
  `font-family`, brand fonts, a named typeface), say so, and ask before you
  change it.
- **If the tools aren't connected**, or refuse, say so, and answer as best you
  can without them. Say that the licences are unchecked.

## 1. Read the brief

Work out these before calling anything, from what the user said and from the
project itself (its README, its existing CSS, what it is for). What the type has
to do comes before how it feels.

- **The job.** The longest thing it will set and the smallest size. Whether it
  needs figures in columns, an italic, or many weights. Every language it will
  be read in: pass each writing beyond Latin as `script`.
- **Where it will be used.** A website or app can take any font file. In Word,
  Google Docs, Canva or a phone's own editor, the typeface has to be offered
  there or be one they can add: say so, and ask them to check it is.
- **Mood**, one to three words: minimal, friendly, techy, warm, quiet, serious,
  retro, quirky, bold, editorial, vintage, playful, elegant, luxury, rugged,
  brutalist, futuristic, cold.
- **Use** (`use_case`): ui, body-text, headlines, logos-branding, posters,
  captions-small-text, code, packaging.
- **Class** (`category`), only if the user named one: sans, serif, slab, mono, display,
  script, handwritten.
- **Their words.** The real headline, product name or sentence the type will
  set. Take it from the page you are working on.

Their own words are read too: "law firm", "restaurant menu" and "online store"
work as a use. If you are unsure which words the catalogue has, call
`list_typeface_filters` once.

Ask a question only when the answer would change what you recommend, one at a
time. Otherwise assume, say what you assumed, and show them something.

If what they already use does the job, say that. A change is not always the
answer.

## 2. Find candidates

- `recommend_typefaces` with the mood, use and class, and the user's words as
  `sample_text`. For anything that will ship, pass `licence: "open"` so every
  result is free to use commercially. Use `licence: "any"` only when
  the user is willing to buy.
- `recommend_typefaces` with `similar_to` when they want something like a typeface they
  named, and above all a free alternative to one that costs money: pass the
  named typeface as `similar_to` and `licence: "open"`.
- `search_typefaces` when the user names a typeface, a designer or a foundry and
  wants to know about it. It finds names; it does not find similar typefaces.
- `identify_typeface` when they show you a picture and ask what font is in it.
  Look at it, pass what you see (the ratios above all), then compare the
  pictures it returns with theirs, letter by letter. When the first few are too
  close it says which characters settle it and draws them in each: look for them
  in the picture, or ask for one. Say how sure you are. When none is the same, say
  it is not in the catalogue: the nearest is a lookalike, not the answer.
- `pair_typefaces` when they need a heading and a body face that go together. Give
  it the family they already have and say which part that family plays in
  `role`: the partners it returns play the other.

Offer two to four, not ten, and make them differ: a sans, a serif and something
with more character tells the user more than three sans that look alike. Say
which you would pick and why.

For each: one sentence on why it fits this project, its licence line exactly as
the tool gave it, and its preview link. When a result has `good_to_know`, pass
it on as the plain fact it is ("it comes in one weight"). It is there to help
them choose, not a mark against the typeface or whoever made it.

When they ask for others, call again with the ones already shown in `exclude`.
Several families often fit equally well, so the first is not the only answer.

One typeface is enough for most things, and two for nearly all. Keep monospace
for code, unless they want its look.

## 3. Show it before applying it

Do not change the project's type on a description alone.

- Call `preview_typefaces` with the shortlist, the user's words, and the weight the
  text will be set at (`weight: 700` for a headline). It returns a picture of
  each, in the order you asked. Look at them and say what you see: which is
  wider, which has the taller x-height, which reads best at that length.
- For body text, an app or a table, pass `view: "reading"`: a paragraph at the
  size it is read at, with the letters and figures easily taken for one another.
- If it says a typeface has no letter for some of their words, tell them, and
  offer one that does.
- Give the user each family's page link. It opens the family set in their own
  text, where they can change the size, the weight and the words.

## 4. Put the chosen one in their work

Only once they have chosen a typeface and asked for it. Ask the typeface
server's tool for that family's font files and CSS, follow what it returns,
and tell them what you changed. Use the files and CSS from that tool, not
another source. When the server can't hand a family over, it says where the
family comes from and names open-licensed families like it: tell them both.

- Pass `project: "nextjs"` when the project is a Next.js app.
- It gives a line height and letter spacing worked out from that typeface's own
  letters. Start from those rather than keeping the last typeface's.
- Put it where the project already sets its type (a theme, a token, a font
  variable), and change only the part it was chosen for.
- Look at the page after. If the file isn't found, another font shows and
  nothing reports an error.

## Rules

- Never call a family free unless its licence line says so.
- A family whose licence status is `maker` is its maker's to offer: link to
  them.
- If nothing fits, say so and try different words. Do not fall back to a
  generic default without telling the user.
- Never run a typeface or its maker down, and don't rank one maker against
  another. Say what each is good for.
- Don't choose by what a class is said to mean ("serifs look trustworthy").
  Choose by the job and by how it looks in their words.
