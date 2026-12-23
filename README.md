# it's called typeface MCP

A plugin from it's called typeface that helps Claude choose typefaces. Ask which
typeface to use for a landing page, a dashboard, a logo or a deck, and it recommends typefaces from a
tagged catalogue, pairs a heading face with a body face, tells you each one's
licence, shows a preview before you commit, and installs its fonts.

It is a thin wrapper around one remote MCP server. Nothing runs on your machine.
The first time Claude uses it, you sign in with an it's called typeface account
(free to make). Each tool call uses one AI credit. A free account comes with
100 one-time AI credits, Patron has 750 AI credits a month, and Studio has
unlimited AI credits: https://itscalledtypeface.com/pricing

## What it adds

| | |
|---|---|
| `recommend_typefaces` | Typefaces for a mood, a use and a class, best fit first |
| `search_typefaces` | Find a family by name, designer or foundry |
| `get_typeface` | One family in full: styles, axes, features, licence, CSS stack |
| `pair_typefaces` | Heading and body partners for a family, with the reason |
| `preview_typefaces` | Up to four families set in your own headline, as a picture of each |
| `identify_typeface` | What a typeface in a picture may be, from what your app sees in it; the picture stays with the app |
| `install_fonts` | An open-licensed family's font files, its `@font-face` CSS, and the `font-family` to set |
| `list_typeface_filters` | The moods, uses, classes and scripts the catalogue knows |
| `list_favourites` | The typefaces you saved on the site, and your boards |
| `account_status` | Your plan, the AI credits used and left, and when they reset. It uses no credit |
| `/its-called-typeface:choose-a-typeface` | A skill for when you ask about type: it picks typefaces from the catalogue, shows them in your own words, and installs the one you choose in your project |

Every tool is read-only. What you ask is never kept with your account: only how
many AI credits you have used.

## What it sends and fetches

The plugin has no hooks, scripts or commands, and runs nothing on your machine.
It connects Claude to one server, `https://itscalledtypeface.com/mcp`, and
everything it sends goes there: your sign-in, and what Claude passes to the
tools. Previews, family pages and font files are links on itscalledtypeface.com.
A family that isn't free links to its maker's own site. With `identify_typeface`,
the picture itself is never sent, only what Claude reads from it.

Claude calls these tools only when you ask about type, or say yes when it
offers. Font files go into your project only for a typeface you chose, and
Claude tells you which files it added.

## Install

Claude Code:

```
/plugin marketplace add x0rk/its-called-typeface-plugin
/plugin install its-called-typeface@typeface
```

Any other MCP client, by URL:

```
https://itscalledtypeface.com/mcp
```

Streamable HTTP. It asks you to sign in (OAuth), the way any connector with an
account does.

## Try it

- "What font should I use for a fintech dashboard?"
- "Use a better font for this landing page. It should feel warm and editorial."
- "What pairs well with DM Sans for headings?"
- "Is Inter free for commercial use?"
- "Find me a free monospace font with italics for a code editor."
- "Show my headline 'Ship faster' in four typefaces, then install the one I pick."

## What it does not do

It hands over font files only for families under an open licence. For any
other family it says where the family comes from; get the files there, under
that licence.
