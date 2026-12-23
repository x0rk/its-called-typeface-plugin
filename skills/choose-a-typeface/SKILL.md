---
name: choose-a-typeface
description: "Use when designing or building anything people will read, even if nobody mentions fonts or type: a website or landing page, an app's interface, a brand or logo, a deck, a poster, a menu, packaging, an email, a social post, a book or report, or a redesign of any of them. Use it too when someone asks what font to use, wants a better one, asks which go together or whether one is free, or sets up type in code (CSS, Tailwind, Next.js). Chooses typefaces with the \"it's called typeface MCP\" tools, shows them in the user's own words, and installs the chosen one's fonts. Not for a font size, converting or debugging a font file, or work with no design in it."
---

# Choosing a typeface

Use the "it's called typeface MCP" tools (the `typeface` server). They read a catalogue of typefaces tagged by mood,
use and class, with each family's licence. Do not recommend from memory when the
tools are available: the catalogue knows what each family is licensed for.

## When nobody asked about type

Making something to be read is choosing a typeface, whether or not it was
mentioned. Choose one well, quietly:

- **The work comes first.** Never stop it to talk about type, and never open
  with a question about fonts. If the mood can't be read from what you have,
  choose the plainest one that fits rather than ask.
- **Their type is theirs.** If the project already sets one (a design system, a
  `font-family`, brand fonts, a named typeface), use it and say nothing. Look
  before you choose.
- **One look.** One call to `recommend_typefaces`, with `licence: "open"`, their
  own headline as `sample_text` and `limit: 3`; one more to
  `pair_typefaces` if the piece has running text. Each call uses one of the
  user's AI credits, so don't look around for its own sake.
- **Use it, and say so in a line.** Set the work in the best of them, with
  `install_fonts` where there is a project to put the files in. Then, last of all
  and in two sentences: what you set it in and why it fits; and one other they
  could have instead, with its page. Not the ones you passed over, and not how
  you chose.
- **Once.** If they change it, or don't take it up, leave type alone for the rest
  of the conversation.
- **If the tools aren't connected**, or refuse, carry on with what you would have
  used. Don't mention it.

The rest of this is for when they did ask, or took you up on it.

## 1. Read the brief

Work out four things before calling anything, from what the user said and from
the project itself (its README, its existing CSS, what it is for):

- **Mood**, one to three words: minimal, friendly, techy, warm, quiet, serious,
  retro, quirky, bold, editorial, vintage, playful, elegant, luxury, rugged,
  brutalist, futuristic, cold.
- **Use** (`use_case`): ui, body-text, headlines, logos-branding, posters,
  captions-small-text, code, packaging.
- **Class** (`category`), only if the user named one: sans, serif, slab, mono, display,
  script, handwritten.
- **Their words.** The real headline, product name or sentence the type will
  set. Take it from the page you are working on.

If you are unsure which words the catalogue has, call `list_typeface_filters` once.

## 2. Find candidates

- `recommend_typefaces` with the mood, use and class, and the user's words as
  `sample_text`. For anything that will ship, pass `licence: "open"` so every
  result can be installed and used commercially. Use `licence: "any"` only when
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

Offer two to four, not ten. For each: one sentence on why it fits this project,
its licence line exactly as the tool gave it, and its preview link.

## 3. Show it before applying it

Do not change the project's type on a description alone.

- Call `preview_typefaces` with the shortlist, the user's words, and the weight the
  text will be set at (`weight: 700` for a headline). It returns a picture of
  each, in the order you asked. Look at them and say what you see: which is
  wider, which has the taller x-height, which reads best at that length.
- Give the user each family's page link. It opens the family set in their own
  text, where they can change the size, the weight and the words.
- In a project with a page to look at, go one further once files are installed
  (step 4): write a throwaway `font-preview.html` that shows the real headline
  and a real paragraph in each candidate side by side, and tell the user to open
  it. Delete it when they have chosen.

## 4. Install its fonts

Call `install_fonts` with the `typeface` and the `weights` the design uses. For a
family under an open licence it returns everything needed:

1. Download each file it lists into the project's font folder
   (`public/fonts/`, `static/fonts/`, wherever the project keeps assets).
   Follow redirects.
2. Add the `@font-face` CSS it returns, with the `url()` paths pointing at
   where you saved the files.
   - Plain CSS: paste it at the top of the stylesheet.
   - Next.js: use `next/font/local` with the same files and weights, exposed as
     a CSS variable.
   - Tailwind: point `--font-sans`, `--font-serif` or `--font-mono` at the
     family.
3. Set text in it with the `font-family` it returns. Keep the fallback stack, so
   text is readable before the font arrives and the layout does not jump.
4. Keep the licence with the files. The archive `install_fonts` links to holds
   it.

Install only the weights the design uses. Two is usual.

If `install_fonts` says the family's fonts cannot be installed from here, it says where
to get it and names open-licensed families like it. Tell the user both, offer
to install one of the alternatives, and do not look for the files elsewhere.

## Rules

- Never call a family free unless its licence line says so.
- A family whose licence status is `maker` is its maker's to offer: link to
  them.
- If nothing fits, say so and try different words. Do not fall back to a
  generic default without telling the user.
