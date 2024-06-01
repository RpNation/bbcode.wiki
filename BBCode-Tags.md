List of BBCode tags and valid syntax spec, listed in alphabetical order.

# Accordion `[accordion]{slide}` `[accordion][slide]`

Provides collapsable accordions with customizable text.

```bbcode
[accordion]
  {slide=name}content{/slide}
  {slide=name}content{/slide}
[/accordion]

[accordion]
  [slide=name]content[/slide]
  [slide=name]content[/slide]
[/accordion]
```

**Options - Accordion**

```bbcode
[accordion]
[accordion bright bcenter bleft fright fleft width="#%"]
[accordion=bright|bcenter|bleft|fright|fleft|##%]
```

- `bright` - align the accordion to the right
- `bcenter` - align the accordion to the center
- `bleft` - align the accordion to the left
- `fright` - float the accordion left
- `fleft` - float the accordion right
- `width` - size the width of the accordion. Accepts either `%` percentages or `px` pixels.

single option with `|` splits are provided for legacy code.

**Options - Slide**

```bbcode
{slide=title|options}
[slide=title]
[slide title="title" left right center open style="CSS"]
```

- `title` - The title of the accordion slide
- `open` - Sets the accordion slide to be open by default
- `left` - align the title to the left of the slide
- `right` - align the title to the right of the slide
- `center` - align the title to the center of the slide
- `style` - add custom CSS to the title slide

Single option with `|` splits are provided for legacy code. Only works with `{slide}` syntax.

# Alignment

# Anchor

# Background

# Block

# Blockquote

# Border

# Centerblock

# Check

# Code

# Color

# Comment

# Headers & Sub-Headers `[h]` `[sh]`

Provides header and sub headers (mapped to h1 and h2 respectively). This is primarily a compatibility bbcode for legacy code. it is recommended to use markdown instead.

```bbcode
[h]Header[/h]
[sh]Sub-header[/sh]

[h1]header level 1[/h1]
[h2]header level 2[/h2]
[h3]header level 3[/h3]
[h4]header level 4[/h4]
[h5]header level 5[/h5]
[h6]header level 6[/h6]
```

- [x] Highlights
- [x] Justified Text
- [x] Blockquotes
- [x] Sub Script ⌨️
- [x] Super Script ⌨️
- [x] Google Font Library
- [ ] HTML Comment⌨️
- [x] Paragraph Indent
- [x] Bold, Italic, Underline, Strikethrough Ⓜ️
- [x] Color
- [x] Font Size
- [x] Left, Center, Right
- [x] Spoiler
- [x] Line Break
- [x] NOBR/No Line Break
- [x] Inline Spoiler

# Layout & Design

- [x] Dividers
- [x] Image Float
- [x] Fieldsets
- [x] Sides
- [x] Tabs
- [x] Accordions
- [x] ~~Tables~~ now using markdown tables
- [x] Center Block
- [x] Background
- [x] Border
- [x] Scroll Box
- [ ] Div Box
- [x] Anchors
- [ ] Rows & Columns

## Media & Embeds

- [ ] Google Docs(PDF)
- [x] Height Restrict
- [x] Image
- [x] ~~Challonge - Add as an iframe supported site in settings instead.~~

# Aesthetics

- [x] Print
- [x] Text Message
- [x] Blocks
- [x] Progress Bar
- [x] Sticky Note
- [x] Mail
- [x] Newspaper
- [x] Checks
- [ ] Font Awesome Icons
- [x] OOC
