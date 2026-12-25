<!-- chapter: 2 -->
<!-- title: Layout, Typography, and Pixels -->
<!-- question: How wide is a div? -->

## The Question

It is 3:12 in the morning, and a phone on a bedside table has just made the sound that nobody chooses as a ringtone. The engineer who owns it is awake, in the technical sense. She opens Atlas, and the incident is at the top of the list, where it should be. Its title is not "Checkout latency elevated." It was written by a monitoring system, and it reads `java.sql.SQLTransientConnectionException: HikariPool-1 - Connection is not available, request timed out after 30000ms.`

The row is wider than the phone. The severity badge is where it belongs. The title has wrapped to three lines, and the first of them runs off the right edge of the glass partway through the word `Exception`. The column that says when the incident opened is somewhere out there beyond it. The page now scrolls sideways as well as down, which on a phone held in one hand means that every attempt to scroll the list also drags it a little to the left. The row goes on for 108 pixels past the edge of the screen.

Nothing is broken, in the sense that matters to a test suite. The stylesheet is the one that was reviewed. The row is a flex container with three children, the middle child is told to take the remaining space, and in every screenshot attached to the pull request it did exactly that. Every title in the team's test data was three words long.

So here is a question that sounds too simple to deserve a chapter. How wide is a `<div>`?

You have an answer, and you have had it for years: a `<div>` is as wide as its parent. That answer is correct often enough that most of us never find out what it is an approximation of. The width of a box turns out to be the result of a negotiation between two parties, the container that offers space and the content that demands it, and the stylesheet you write is neither of them. It is the rules of the negotiation. The outcome depends on a container whose size you do not control, because you do not choose the reader's screen, and on content whose size you do not control, because you do not write the incident titles. And then, some time after the negotiation has concluded, a font arrives and it starts again.

Chapter 1 drew the rendering pipeline as a ladder: style, layout, paint, layers, raster, composite. We climbed past it in a few paragraphs. Now we go into the rungs, starting with the one that decides where everything is.

## The Naive Model

Ask an experienced frontend engineer how CSS sizes things and you will hear the box model. Every element is a rectangular box. The box has content, and around the content there is padding, and around that a border, and around that a margin. A block element, a `<div>` or a `<p>`, takes the full width of its parent and is as tall as its content needs. An inline element, a `<span>` or an `<a>`, flows along with the text and wraps where the text wraps. You may set `width` and `height` yourself, in which case the box is that size. And when blocks stacked in a column are not what you want, you make the parent a flex container or a grid, and its children line up in rows and columns and share the space between them.

This is a good model, and we mean that as praise. It is an accurate description of block layout in what CSS calls normal flow, and normal flow is most of most pages. It explains why a paragraph fills its column, why padding makes things bigger, why a tall child makes its parent tall. It is in every introduction to CSS because it is the right first model.

Its limitation is in how it talks about the thing being sized. It says a box *has* a width, the way a plank has a length: a property of the object, which you could read off the object if you looked closely enough. Hold on to that idea for one more page.

## Breaking the Model

Each of the following is a page you can build in a minute, and each does something the box model does not predict.

- **One element, six parents.** Put the word "short" in a `<div>` with a little padding, a border, and no `width`, and place it in a 600-pixel block, then in a flex row, then float it, then position it absolutely, then make it an inline-block, then put it in a grid. It is 600 pixels wide, then about 54 four times over, then 600 again. Same element, same content, same absence of a width.
- **A flex item that refuses to shrink.** A 320-pixel flex row holds a 56-pixel badge, a 48-pixel time, two 8-pixel gaps, and a title with `flex: 1`. Arithmetic gives the title 200 pixels. With the title from the scene above, it is 311 pixels wide, and 431 pixels of content sit in a 320-pixel row.
- **A hundred percent that overflows.** A child with `width: 100%` and 20 pixels of padding on each side, inside a 300-pixel parent, is 340 pixels wide.
- **A hundred percent that does nothing.** A child with `height: 100%` inside a parent with no declared height is as tall as its own content. Give the parent `min-height: 200px`. The parent is now 200 pixels tall, and the child is still as tall as its own content.
- **A box taller than the only thing in it.** A `<div>` whose only child is an image 200 pixels tall is 204 pixels tall.
- **Fixed, but not to the window.** An element with `position: fixed; top: 0; left: 0` sits in the top left corner of the window, until some ancestor is given `transform: translateX(0)`, a transform that moves nothing. Now the element sits in the top left corner of that ancestor, and scrolls away with it.
- **Sticky, until it is not.** A `position: sticky` header sticks. Someone adds `overflow: hidden` to a wrapper three levels up, to clip a rounded corner. The header now scrolls away with everything else.
- **A width that changes by itself.** A line of text is 621 pixels wide when the page first appears. Three seconds later, with no script running and nobody touching anything, it is 478 pixels wide.
- **Two answers to one question.** A box that is a third of a 299-pixel container reports an `offsetWidth` of 100 and a `getBoundingClientRect().width` of 99.65625.

None of these is a browser bug, and none is obscure. Each is specified behavior, or follows directly from it, and each has cost somebody an afternoon. The box model predicts none of them, because in each case the size came from outside the box: which box contains it, what kind of layout that container performs, what the content happens to be, and what moment it is.

*Assumption to notice:* we assumed a box's size is a property of the box. It is the output of an algorithm whose inputs are the container, the content, and the time.

## First Principles, Part One: Width Down, Height Up

### Boxes, and what contains them

Layout does not operate on elements. Between the DOM and the geometry there is a second tree, the *box tree*, which style computation produces and layout consumes. Most elements generate one box. Some generate none: an element with `display: none` has no box and neither do its descendants, and an element with `display: contents` has no box of its own although its children do. Some generate more than one: a list item generates a box for its marker, and `::before` and `::after` generate boxes that correspond to no element at all. Text that sits directly inside a block, alongside block-level children, is wrapped in an *anonymous* box that no selector can reach. When DevTools highlights a gap that seems to belong to nothing you can select, an anonymous box is a likely owner.

Every box is laid out with reference to a rectangle called its *containing block*, and this is the first place where everyday vocabulary is slightly wrong in a way that matters: the containing block is not always the parent. For an ordinary box in normal flow, it is the content area of the nearest ancestor that is a block container, which usually is the parent. For a box with `position: absolute`, it is the padding box of the nearest ancestor that is itself positioned, which may be many levels up. For `position: fixed` it is the viewport, with exceptions we have already bumped into. Percentages resolve against the containing block. Offsets such as `top` and `left` resolve against the containing block. When a percentage produces a number you did not expect, the first question to ask is which box is the containing block.

A CSS value passes through stages. The *specified value* is what the cascade selected: `50%`, `auto`, `2em`. The *computed value* is that value made as absolute as it can be without laying anything out: `2em` becomes `32px`, but `50%` stays `50%` and `auto` stays `auto`, because nobody yet knows fifty percent of what. The *used value* is the result after layout, an actual number of pixels. Layout is the process that turns `auto` into a number.

### The equation

The width of a block in normal flow is the solution of an equation. The rule is specification-defined and has not changed since CSS 2.

```
margin-left + border-left + padding-left + width
     + padding-right + border-right + margin-right  =  width of containing block
```

Seven terms on the left must sum to one number on the right, and the number on the right is already known, because the containing block was laid out first. The stylesheet supplies some of the seven. Whichever are `auto` are solved for.

Take one box, and ask the opening question of it as we change one thing at a time.

```html
<section style="width: 600px">
  <div class="box">short</div>
</section>
```

Take the plainest case first: `.box` has no declarations. Its margins, borders, and padding compute to zero and its width is `auto`. One unknown, so the width is 600. That is where "a block is as wide as its parent" comes from. It is a true statement about the solution of this equation when width is the only unknown, and no more than that.

*Predict:* the box is given `padding: 10px` and `border: 1px solid`. How wide is its content area now, and how wide is the box from edge to edge?

The `auto` width solves to 578, so that the whole still sums to 600. An `auto` width is whatever is left over.

*Predict:* the box now gets `width: 100%` in place of `auto`, and keeps its padding and border. How wide is it, edge to edge, and where is its right edge?

The percentage resolves against the containing block, so the width is 600, and now nothing is `auto`. The left side sums to 622. The right side is 600. The specification calls this *over-constrained* and says which term gives way: where text runs left to right, the right margin is discarded and recomputed, here to minus 22. The box is 622 pixels wide and its right edge hangs 22 pixels outside its container. `width: 100%` and `width: auto` are different instructions. One states a number. The other asks for the remainder. That is the hundred percent that overflowed, and it is the reason `box-sizing: border-box` exists: it changes which rectangle the word `width` names, so that padding and border are counted inside the 600 and not on top of it.

The same equation contains the oldest centring trick in CSS. Declare a width of 400 and set both horizontal margins to `auto`. There are two unknowns, and the specification resolves them by splitting the remainder equally, 100 pixels to each side. The trick never worked vertically, because height has no such equation.

### The other axis

For a block in normal flow with `height: auto`, the height is the distance from the top of its first child in the flow to the bottom of its last. The block is as tall as its content. And the height of that content depends on its width, because text wraps: a paragraph that is four lines tall in a 600-pixel column is eight lines tall in a 300-pixel one.

Put the two axes together and layout acquires a direction of travel. To lay out a block, the engine takes the available width from the containing block, solves for the block's own width, and hands that width down to the children. Each child does the same, and eventually reports back how tall it turned out to be. The parent stacks those heights and reports its own height upward. Width travels down the tree as a constraint. Height travels back up as a result.

```
                     ┌────────────────────┐
     width: 360 ───▶ │       <body>       │ ───▶ height: 1,412
                     └────────────────────┘
                        │ 336          ▲ 1,388
                        ▼              │
                     ┌────────────────────┐
                     │       <main>       │
                     └────────────────────┘
                  │ 336   ▲ 92      │ 336   ▲ 1,296
                  ▼       │         ▼       │
             ┌──────────────┐   ┌──────────────┐
             │   <header>   │   │     <ul>     │
             └──────────────┘   └──────────────┘

     going down:  "here is how wide you may be"
     coming up:   "here is how tall I turned out"
```

The asymmetry is the reason the algorithm has this shape. CSS was designed for documents, and a document on a screen has one dimension that is known, the width of the window, and one that is not, the length of the text. So you fix the known dimension, let the content determine the other, and give the reader a scrollbar. Much of what feels perverse about vertical layout in CSS, the vertical centring that needed a decade of workarounds, the percentage heights that do nothing, follows from this one decision, made for a medium that scrolls in one direction.

"Width" and "height" in this chapter stand for what the specifications call the *inline size* and the *block size*: the size along the direction in which text runs, and the size along the direction in which lines stack. In English those are width and height. In vertical Japanese they are the other way round. The accurate statement is that inline size goes down and block size comes up, and the newer properties (`inline-size`, `margin-block`, `padding-inline`) are named accordingly. We will go on saying width and height, as a teaching simplification, and Chapter 22 will hold us to account for it.

### Percentages, and a cycle

A percentage width resolves against the width of the containing block, and that number is always available, because width came down from above before this box was considered. A percentage height resolves against the height of the containing block, and when that height is `auto` the number is not available: it will be computed *from* this box, later, on the way back up. The child is asking for a share of a quantity that depends on the child. That is a cycle, and CSS breaks it by decree. A percentage height against a containing block whose own height depends on content behaves as `auto`. That is the hundred percent that did nothing: the declaration was read, and resolved to `auto`.

Give the parent `height: 200px` and the cycle is gone, since the parent's height no longer depends on anything inside it, and the child is 200 pixels tall. The specifications call such a size *definite*: known without laying out the content. The old ritual of putting `height: 100%` on `html`, then on `body`, then on every wrapper down to the element you cared about was a way of building an unbroken chain of definite heights from the viewport, which has one, down to a single box.

`min-height` does not join that chain, and this catches experienced people. A parent with `min-height: 200px` and `height: auto` is 200 pixels tall on the screen, but its height is still, formally, the larger of 200 and whatever its content requires, and that is a function of content. The child's percentage still has nothing definite to resolve against. The parent is plainly 200 pixels tall, and a hundred percent of it is 20.

Percentage *padding* and *margin* are kept out of the cycle by a different decree: they resolve against the containing block's width on all four sides, top and bottom included. `padding-top: 10%` in a 300-pixel container is 30 pixels, however tall the container is. For a decade, that was the way to make a box with a fixed aspect ratio: `padding-top: 56.25%` on an empty element, sixteen to nine by way of the one percentage that looks vertical and resolves horizontally. The `aspect-ratio` property now says the same thing directly.

There are also layouts in which a height is definite without being declared, and they are the modern escape from the ritual. A flex item stretched across its container, and a grid item in its grid area, both have a size that the parent's algorithm settled before looking inside them, so a percentage inside them has something to resolve against.

A size that comes from outside a box, from its container, the viewport, or a declared length, is *extrinsic*. A size that comes from inside, from content, is *intrinsic*. Normal flow uses an extrinsic width and an intrinsic height, and that pairing can never form a cycle. Nearly everything surprising in layout is a place where the pairing is reversed or mixed: a box that wants its width from its content, or its height from its container.

## First Principles, Part Two: What Content Wants

Ask a paragraph how wide it would like to be and it has two honest answers. If it never had to wrap, it would be a single line, every word laid end to end. That is its *max-content* width. If it were squeezed as hard as possible, breaking wherever a break is allowed, it would be as wide as its longest unbreakable piece, which is usually its longest word. That is its *min-content* width. Below min-content, content starts to stick out of its box. Above max-content, the extra space stays empty. Every piece of content has this pair of numbers, and they belong to the content alone, whatever container it finds itself in. They are its *intrinsic sizes*.

A box that takes its width from its content needs a rule for choosing a width between the two, and CSS has one rule for all such boxes:

```
fit-content  =  min( max-content,  max( min-content, available width ) )
```

Read it from the outside in. The box would like to be its max-content width. If less than that is available, it accepts what is available and lets its content wrap. But it will not go below its min-content width, even when the available space is smaller still. Older specifications call the result the *shrink-to-fit* width and newer ones call it *fit-content*.

That accounts for the one element in six parents. A block in normal flow uses the equation: `auto` means the remainder, and the box is 600 pixels wide whatever is inside it. A float, an absolutely positioned box, and an inline-block are sized by fit-content, and a flex item in a row arrives at the same number by the algorithm of Part Four. With the word "short" inside, max-content is the width of the word, about 32 pixels, plus padding and border; far more than that is available; and the formula returns 54. Replace the word with a long paragraph. Now max-content is thousands of pixels, the 600 available is less, and all six boxes are 600 wide. For a moment the two rules agree, and the naive model looks right again. Now replace the paragraph with a single unbroken string of 120 characters.

*Predict:* six widths again. Which boxes are wider than their 600-pixel container?

All but the first. For an unbreakable string, min-content and max-content are the same number, 982 pixels on our machine, and the inner `max` in the formula refuses to go below it. Five boxes are 982 pixels wide inside a 600-pixel container. (The grid item arrives at the same width by a different route, through the sizing of its column, which we come to shortly.) The plain block is the odd one out in the other direction. It is still exactly 600 wide, because its width came from the equation and never consulted the content, and the string runs out through its right edge.

In the plain block, the *box* is the right size and its *content overflows it*. In the other five, the box itself grew, and now it is the box that overflows its container. These are different failures with different repairs, and when a page scrolls sideways the first job is to find out which one you have.

### Where a line may break

The min-content width of text is set by where lines are allowed to break, and that is a less obvious matter than "at the spaces." Browsers follow the Unicode line-breaking algorithm, with adjustments of their own, and its rules were written for prose in many scripts. Nobody wrote them with machine-made strings in mind. Take four machine-made strings and a box 120 pixels wide.

*Predict:* which of these can wrap? A hostname, `payments-api-7f9c4d8b6-x2kqp.prod.us-east-1.internal`. A class name, `java.sql.SQLTransientConnectionException`. A URL with five slashes in its path. An identifier, `payments_api_connection_pool_exhausted_error`.

In the Chromium we tested, only the hostname. A line may break after a hyphen, and the hostname wraps into four tidy lines. The full stops, the slashes, and the underscores offer nothing, and each of the other three strings is, as far as layout is concerned, one unbreakable unit forty to sixty characters long. This is engine behavior resting on a Unicode standard, and the details differ between engines and versions. What you can rely on everywhere is that a long run of letters, digits, and underscores has no break in it, and that identifiers, hashes, tokens, file paths, and lines of stack trace are exactly the content that test data never contains.

CSS provides overrides. `overflow-wrap: anywhere` permits a break at any point in an otherwise unbreakable string, when there is no other way to make the line fit. `overflow-wrap: break-word` does the same thing to the line, with one difference that is invisible until it bites. Breaks introduced by `anywhere` are taken into account when the min-content width is calculated, and breaks introduced by `break-word` are not. With `break-word`, the text will wrap if its box is made narrow, but the box still *reports* a min-content width equal to the whole unbroken string, and any algorithm that consults min-content will treat the box as unshrinkable. The two values render identically in a plain block and differently inside a flex item.

### What asking costs

Intrinsic sizes have a price, and it shapes how layout engines are built. An extrinsic width costs nothing to find, because it is handed down. An intrinsic width has to be *measured*, and the only way to measure content is to lay it out, at least in part: shape the text, find the break opportunities, add up the pieces. A box sized by fit-content needs its content measured for min-content, measured again for max-content, and then laid out for real at the width that results. When shrink-to-fit boxes nest, every outer measurement requests the inner ones again. Engines cache these measurements hard, and *Inside the Platform* describes what happened in an engine that did not. "As wide as its content" sounds like the cheaper request, and it is the more expensive of the two.

## First Principles, Part Three: Formatting Contexts

The six parents of that one element were several different layout algorithms. CSS calls the algorithm a box uses to arrange its children a *formatting context*, and the `display` property selects it. Four matter for application work: block, inline, flex, and grid. They differ in everything except their contract, which is the one from Part One. A formatting context receives constraints from above (here is the space available) and returns a size. Inside, it lays out its children by passing constraints down to them and collecting sizes from them. That uniformity is what lets a grid inside a flex item inside a block work at all. Each level speaks the same protocol to the level above and the level below, and knows nothing else about either.

### Blocks, and the margins between them

A *block formatting context* stacks boxes vertically, each solved by the width equation, each as tall as its content. Two of its behaviors account for a large share of CSS folklore.

The first is that vertical margins *collapse*. Where the bottom margin of one block meets the top margin of the next, the gap between the blocks is the larger of the two margins and not their sum. This began as a typographic rule: paragraphs with a margin of one em above and below should sit one em apart, not two. Less intuitively, margins also collapse *through* a parent. If a parent has no padding and no border along its top edge, its first child's top margin adjoins its own, and the two merge into a single margin that sits outside the parent.

*Predict:* a `<div>` with a grey background contains one paragraph with `margin: 30px 0`. How tall is the grey area: the height of the paragraph, or that height plus 60?

It is the height of the paragraph. The paragraph's margins have escaped through the top and bottom of the `<div>`, and now push the `<div>` itself away from its neighbours. This is the header with an unexplained strip of page background above it, and it is why adding one pixel of padding or border to the parent "fixes" the layout. The margins no longer adjoin, so they stop collapsing.

The second behavior concerns floats, which are older than every other layout tool and matter now mostly for what they left behind. A float is taken out of the flow, so its parent's height does not include it, and the content that follows wraps around it. The repair for both effects was to make some box *establish a new block formatting context*. Such a box contains its own floats, keeps outside floats out, and does not let margins collapse across its boundary. For years the way to obtain one was as a side effect of `overflow: hidden`. The direct spelling today is `display: flow-root`, which does this and nothing else.

The idea outlived floats. A box that establishes an independent formatting context is sealed, in the sense that nothing inside it interacts with layout outside except through its size. Flex containers, grid containers, flex items, grid items, inline-blocks, and absolutely positioned boxes all establish one. Later in the chapter this sealing turns out to be what makes containment and container queries possible.

### Lines

Inside a block that contains text, a different algorithm takes over. An *inline formatting context* places boxes one after another along a line, and when the line is full it starts another. Each line is a *line box*, and the block's height is the sum of its line boxes.

How tall is a line box? Not the font size. Each piece of inline content contributes a box whose height is its `line-height`, and the pieces are positioned so that they share a *baseline*, the invisible rule that letters sit on. The line box is drawn around the highest top and the lowest bottom. The specification then adds one more contributor to every line, whether or not the line has any text on it: the *strut*, an imaginary character of zero width in the block's own font and line height. The strut is why an empty line still has height. It is also why a box can be taller than the only thing in it.

An image is inline content. By default its bottom edge is placed on the baseline, like a very large capital letter. But the line box extends below the baseline, because the strut, like any character, keeps room for descenders, the tails of g and y. So beneath the image lies a strip, as deep as a descender in the parent's font, that belongs to the line. At a font size of 16 pixels it is about 4 pixels deep, which is where the 204 came from. You can remove it by taking the image out of the line (`display: block`), by aligning it to something other than the baseline (`vertical-align: bottom`), or by collapsing the line (`line-height: 0` on the parent). The general point outlasts the trick. Anything inline is laid out as text, by rules designed for text, and it inherits the geometry of text even when it contains no characters.

`line-height` has a trap in how it inherits. A unitless value such as `1.4` is inherited as a multiplier, which each descendant applies to its own font size. A value with a unit, such as `1.4em`, is computed once into pixels and inherited as that length, so a large heading inherits a line height computed for body text and its lines collide. That is the reason behind the style-guide rule to use unitless values. The default, `line-height: normal`, is no number at all. It tells the browser to use the line spacing the font recommends for itself, and that differs from font to font.

## First Principles, Part Four: Sharing Out Space

Block layout gives each child the full width and stacks the children. Flexbox and grid exist for the other common situation, in which several children sit side by side and share a width that is too small or too large for them. Both are algorithms for dividing space, and both repay being understood as arithmetic, because the arithmetic is what your declarations are arguments to.

### Flex

A flex container lays its items along a *main axis*, horizontal by default. For each line of items it proceeds roughly as follows. This is a teaching simplification of an algorithm that runs to several pages, but each step is real.

First, every item gets a starting size, its *flex base size*, from `flex-basis`. If the basis is a length, that is the size. If it is `auto`, the item's `width` is used, and if that is also `auto`, the item's max-content width. The item starts at the size its content would like.

Second, the container adds up the base sizes and compares the total with its own width. The difference is the *free space*, and it may be positive or negative.

Third, if there is space to spare, it is handed out in proportion to each item's `flex-grow`. If there is a shortfall, it is taken back in proportion to each item's `flex-shrink` *multiplied by its base size*.

That multiplication surprises people. Suppose three items with bases of 300, 200, and 100 pixels sit in a 400-pixel container, each with the default `flex-shrink: 1`.

*Predict:* the items must lose 200 pixels between them. How much does each lose?

Not 66.7 each.

```
   container: 400          sum of bases: 600          free space: −200

   item     base     shrink × base     share     loses     final
   ───────────────────────────────────────────────────────────────
    A       300          300            3/6      100.0     200.0
    B       200          200            2/6       66.7     133.3
    C       100          100            1/6       33.3      66.7
```

Larger items give up more, so that all three shrink by the same proportion, one third, and none reaches zero before the others. Growth has no such weighting: spare space is divided according to `flex-grow` alone.

Fourth, and this is the step the scene at the top of the chapter ran into, each result is checked against the item's minimum and maximum sizes. An item that would violate one is fixed at the limit, and the remaining space is redistributed among the others.

The first three steps are also the way to read the shorthand. `flex: 1` expands to a grow factor of one, a shrink factor of one, and a basis of zero. A zero basis turns *all* of the container's width into free space, to be divided by the grow factors, so items with `flex: 1` come out equal whatever they contain, as long as none is held up by its minimum, which is the next subject. `flex: auto` has the same factors and a basis of `auto`: items start at the size of their content and only the *remainder* is divided, so items with more content end up wider. The difference between equal columns and proportionate ones lives entirely in the base size.

### The automatic minimum

What is a flex item's minimum width if you have not declared one? For most boxes, the initial value of `min-width` amounts to zero. For flex items the specification makes an exception: `min-width: auto` on a flex item resolves to its *content-based minimum size*, which for most items is the min-content width. The stated purpose is "a more reasonable default." Without it, a row of buttons in a narrow container would shrink until their labels overlapped. With it, items stop shrinking at the point where their content would start to stick out of them.

Now run the algorithm on Atlas's row, in the 320-pixel container of the flex item that refused to shrink. (The real row has padding and a heavier typeface, and its own numbers, which the Atlas section gives.)

```css
.row   { display: flex; gap: 8px; }
.badge { flex: none; width: 56px; }
.title { flex: 1; }
.time  { flex: none; width: 48px; }
```

The badge and the time are inflexible and take 104 pixels. The gaps take 16. The title's base is zero and it is the only item that may grow, so it is offered all 200 pixels that remain. That is the number the author of the stylesheet had in mind. Then the fourth step asks whether 200 violates the title's minimum, and the title's minimum is its min-content width, which is the width of `java.sql.SQLTransientConnectionException:`, one unbreakable unit 311 pixels long. The title is fixed at 311. There is no space left to redistribute and no other item that may shrink. The row's contents now measure 431 pixels. The row itself is still 320, because a flex container, like any block, takes its own width from *its* container, and so its contents overflow it by 111 pixels. With three-word titles, min-content was the width of the word "Checkout", the minimum never came into play, and the code could not be told apart from correct code.

The remembered fix is `min-width: 0` on the title, and now it has a reason. It replaces the automatic minimum with an explicit zero, which permits the item to be narrower than its content. Apply it, and the title is 200 pixels wide.

*Predict:* is the row repaired?

The *box* is repaired. The text inside it is still an unbreakable string 311 pixels long, and it now overflows the 200-pixel title and is painted straight across the time column. We have converted the second kind of overflow from Part Two into the first kind. The text needs a place to break, and `overflow-wrap: anywhere` provides one. With both declarations the title is 200 pixels wide, and wraps.

`overflow-wrap: anywhere` *on its own*, without `min-width: 0`, also repairs the row, because the breaks it introduces reduce the min-content width, and the automatic minimum shrinks with it. `overflow-wrap: break-word` on its own does not, because its breaks are not counted. And the fix many of us learned first, `overflow: hidden` on the item, works for a third reason: the specification applies the automatic minimum only to items that are not scroll containers, and `overflow: hidden` makes the item one. Hiding had nothing to do with it.

### Grid

Grid divides space from the other end. A flex container asks each item what it wants and then negotiates. A grid container defines *tracks*, its rows and columns, on the container itself, places the items into them, and then sizes the tracks. A track can be sized by a length, by content (`min-content`, `max-content`, `auto`), or as a share of what remains, with the `fr` unit. Because the columns belong to the container, items in different rows line up with each other, which flex items on different lines never promise to do.

Write the same row as a grid with `grid-template-columns: 56px 1fr 48px`, and put the long title in the middle column.

*Predict:* does the grid have the same problem?

It does, and for the same reason. The specification defines a bare `1fr` as `minmax(auto, 1fr)`: a flexible maximum with an automatic minimum, and the automatic minimum is once again based on the min-content size of whatever is in the track. The middle column is 311 pixels wide. This is known as grid blowout, and its remembered fix, `minmax(0, 1fr)`, is the same repair as `min-width: 0`, applied to the track in place of the item. (`min-width: 0` on the grid item works as well.)

One cause, then, in two layouts: a flexible box will not go below the size of its content unless you tell it that it may. The default protects short content from being crushed, at the price of letting long content break its container. Which default is better depends on which content you have, and the authors of the specification could not know that. Neither can you, when the string you are styling will be written by someone else.

*Assumption to notice:* we assumed content would be the length it was in the test data. A layout is only as robust as the most hostile string it has been tried against, and real strings are written by machines, in other languages, and by users.

## First Principles, Part Five: When It Does Not Fit

Overflow is what the negotiation looks like when it fails: the content's intrinsic size was larger than the size its box ended up with. The default response in CSS is `overflow: visible`, which means the content is painted anyway, outside its box, over whatever is there.

Visible overflow has a property that makes it hard to find. It does not affect the layout of anything else. Siblings do not move aside and the parent does not grow. The overflowing content is painted and takes up no room. But it does count toward one thing. Every ancestor that can scroll keeps track of how far its content extends, its *scrollable overflow area*, and overflowing content extends that area even though it changed nobody's size. The outermost such ancestor is the viewport. So one long string in one row, overflowing a box deep in the tree, makes the *page* wider than the phone, and the page scrolls sideways while every box in the tree reports a perfectly reasonable width. That is the scene. (Not everything painted outside a box counts. A shadow or an outline is *ink overflow*: it is drawn beyond the box's edge and extends no scrollable area, which is why a shadow never gives a page a scrollbar.) To find the culprit, look for boxes whose content extends beyond them:

```js
for (const el of document.querySelectorAll("*")) {
  if (el.clientWidth > 0 && el.scrollWidth > el.clientWidth) {
    console.log(el);
  }
}
```

The deepest element this prints is the place where content first exceeded a box.

The other values of `overflow` are `hidden`, `scroll`, `auto`, and `clip`. The first three make the box a *scroll container*: content is clipped to the box and can be brought into view by scrolling, with scrollbars always (`scroll`), when needed (`auto`), or never (`hidden`). A box with `overflow: hidden` is still a scroll container. It has a scroll position, script can change it, and so can the browser: focusing an input that lies in the hidden part, or following a link to an anchor inside it, scrolls the box, and content that was carefully clipped is now displaced, with no scrollbar to bring it back. If you have seen a card or a carousel whose contents had mysteriously moved after someone pressed Tab, this is what happened. `overflow: clip` is the value that means what `hidden` sounds like: clip, with no scrolling by any means, and no scroll container.

The two axes are also less independent than the property names suggest. CSS does not permit `overflow-x: hidden` together with `overflow-y: visible`. If either axis is scrollable, a `visible` on the other computes to `auto`, so asking for horizontal clipping alone gets you a vertical scroll container into the bargain. `clip` is exempt, and `overflow-x: clip` leaves the other axis as it was.

### What a scroll container does to its descendants

Becoming a scroll container changes the meaning of things inside the box, and the header that stopped sticking is the usual way people find out. `position: sticky` does not mean "stick to the top of the screen." It means: behave as a normal box in the flow, but when scrolling would carry you past a given offset from the edge of your *nearest ancestor scroll container*, stay at that offset, for as long as your containing block is still in view. Usually that scroll container is the viewport, and everything works. Add `overflow: hidden` to any ancestor between the header and the viewport, and that ancestor becomes the nearest scroll container. It never scrolls, since its height is `auto` and nothing overflows it, so the header is never carried past anything and never sticks. The page scrolls, and the header goes with it. Change `hidden` to `clip` and the header sticks again, because a clipping box is not a scroll container. On a test page of ours, scrolled by 400 pixels, the header was 400 pixels above the top of the window under `hidden`, and at zero under `clip`.

### The viewport is not one size

The outermost container causes production bugs out of proportion to its simplicity, because it is not one size.

Viewport units measure the viewport as though scrollbars did not exist. (The specification now makes an exception for a root element that shows or reserves a scrollbar unconditionally. With the default `overflow`, what follows stands.) Where scrollbars overlay the content, as on phones and on a Mac with a trackpad, that makes no difference. Where they take up space, as on Windows by default and on a Mac with a mouse plugged in, `width: 100vw` is wider than the space available by the width of the scrollbar, fifteen pixels or so, and the page acquires a horizontal scrollbar that its designer has never seen. `width: 100%` and `width: auto` do not have this problem, because they resolve against the containing block, from which the scrollbar has already been subtracted. `scrollbar-gutter: stable` reserves the space whether the bar is present or not, which also stops a page from shifting sideways at the moment its content grows long enough to need one.

On phones, the height of the viewport changes while the user scrolls, because the browser's own bars slide away. `100vh` is defined against the *large* viewport, with the bars retracted. On first load the bars are showing, so an element that is `100vh` tall extends beneath the bottom of the visible area, which is where designs tend to put their most important button. There are now three sets of units: `svh` for the small viewport, with the bars showing; `lvh` for the large one; and `dvh` for the dynamic one, which tracks whatever is currently true. The dynamic unit sounds like the right answer and is the expensive one. Its value can change during a scroll, and everything sized by it is laid out again when it does.

### Where a positioned box is

A positioned box leaves the flow and is placed by offsets against a containing block, and the fixed element that was not fixed to the window is by now a question about which containing block. For `position: absolute` it is the nearest positioned ancestor. For `position: fixed` it is the viewport, unless some ancestor has a `transform`, a `filter`, a `perspective`, certain kinds of containment, or a `will-change` that names one of those. Then that ancestor becomes the containing block for all its fixed and absolute descendants. The reason is mechanical. A transformed element is painted as a unit and then moved as a unit. A descendant cannot be inside that unit and also stay still against the window while the unit moves. The specification resolves the contradiction in favour of the unit.

This is why a dialog or a toast, rendered inside a component that someone later animated, stops covering the screen. It is the reason frameworks have portals, which render an overlay as a child of `<body>`, and the reason the platform grew a *top layer*: a `<dialog>` opened with `showModal()`, or an element shown as a popover, is drawn above everything and positioned against the viewport wherever it lives in the tree. Chapter 5 returns to dialogs for what they do to focus.

Paint order has a problem of the same shape. `z-index` does not place a box on a global stack. It orders a box *within its stacking context*, and a stacking context is painted as an indivisible unit inside its parent context. An element with `z-index: 9999`, inside a context that sits below a neighbouring context, is below everything in that neighbour, and no number will lift it out. Stacking contexts are created by a positioned box with a `z-index`, and also by `opacity` below one, `transform`, `filter`, `isolation: isolate`, and a number of other properties.

So CSS has three different things with "context" or "containing" in their names. They are created by overlapping sets of properties, and a great deal of confusion comes from knowing one and assuming the others.

| | What it governs | Typical creators |
|---|---|---|
| Formatting context | How children are laid out; where floats and collapsing margins stop | `display: flow-root`, flex, grid; scrollable `overflow` |
| Containing block | What percentages and offsets resolve against | Block containers; positioned ancestors; `transform`, `filter` |
| Stacking context | What is painted as one unit | `z-index` on a positioned box; `opacity`; `transform`; `filter` |

`transform` appears in two rows, and that is the lesson of the table. One declaration, added to animate a card, changed what the card's descendants are positioned against and what they can be painted above. A scrollable `overflow` appears in one row and creates a scroll container as well, which is a fourth thing. When a property is added for its visual effect and something unrelated breaks, ask which of these the property creates.

## First Principles, Part Six: Text, Fonts, and Time

Text is the content whose size is hardest to know, and most of a page is text. Everything so far has treated "the width of the text" as given. It is computed, by the most intricate code in a layout engine, from data that may not have arrived yet.

### From characters to glyphs

A string in the DOM is a sequence of characters. What gets drawn is a sequence of *glyphs*, the shapes stored in a font file, and the two do not correspond one to one. The letters f and i may become a single ligature glyph. An é may be stored as two characters, a letter and a combining accent, and drawn as one glyph. A family emoji is seven code points and one picture. In Arabic, a letter takes one of up to four shapes depending on its neighbours. Turning characters into positioned glyphs is called *shaping*, and its output, the glyphs and how far each one advances the pen, is the only source of truth about how wide a piece of text is.

Before shaping comes a choice of font, and it is made for each character separately. `font-family` is a list, and for each character the browser walks the list until it finds a font that has a glyph for it, falling through to whatever the system provides if none does. A heading in your brand font that contains one Japanese name, an arrow, or an emoji is drawn in two or three fonts, each with its own metrics, and its line may be taller than its neighbours because of it.

After shaping comes line breaking: walk the break opportunities, measure the shaped runs between them, and fill each line as far as it will go. All of this depends on the available width, and all of it is redone when the width changes. That is why text dominates the cost of layout, why engines cache the shaped form of the words they have seen, and why a server cannot tell a client how tall a paragraph will be. The server does not know which font the client will use.

Newer controls can make a paragraph more work still. `text-wrap: balance` asks for lines of roughly equal length, which is what a heading wants. It requires trying several ways of breaking the text, and browsers restrict it to short blocks of a few lines for that reason. `text-wrap: pretty` asks the browser to avoid leaving one word alone on the last line; at the time of writing it had shipped in Chromium and Safari and not in Firefox.

### What a font says about itself

Besides its glyphs, a font file carries a small table of vertical metrics: its *ascent*, how far its tallest letters rise above the baseline; its *descent*, how far its tails drop below; and its *line gap*, extra space the designer recommends between lines. They are stored in the font's own units, and we quote them as fractions of an em. In practice, browsers compute `line-height: normal` as the sum of the three. For Inter, the published values are an ascent of 0.969, a descent of 0.241, and no line gap, so `normal` is 1.21. For Arial they are 0.905, 0.212, and 0.033, which is 1.15. At a font size of 16 pixels, that is nominally 19.4 pixels for a line of Inter and 18.4 for a line of Arial. Engines round font metrics, each in its own way, so measured values differ from these by a fraction of a pixel.

A font also determines width, glyph by glyph. Averaged over ordinary English text, Inter's letters are about 7 percent wider than Arial's. A title that fits on one line in Arial may need two in Inter.

One pixel per line and seven percent per string are small numbers, until the font changes after layout has already run.

### When a font is requested

An `@font-face` rule does not download a font. It declares that a font exists, under a name, at a URL. The request is made when layout first finds text that needs that particular face. A rule for weight 600, on a page that only uses weight 400, is never fetched.

Think about where that places a font in Chapter 1's dependency graph. The browser cannot request it until it has the stylesheet (to know the rule), has the DOM (to know there is text), and has begun layout (to know the text uses that face). In a client-rendered application the text does not exist until the bundle has been downloaded, executed, and rendered. The font request sits at the very end of the critical path, discovered last, with a file of fifty or a hundred kilobytes still to fetch. This is the late discovery that `<link rel="preload">` exists to repair, and Atlas's shell has carried one for its font file since Chapter 1 moved the font to our own origin.

### What happens in the meantime

While the font is in flight there is text to draw and no font to draw it with. The `font-display` descriptor of the `@font-face` rule chooses what the browser does, and the specification describes the choices on a timeline of three periods, which begins when the font is first needed.

During the *block period*, text in that face is rendered invisibly. It is laid out, with the metrics of a fallback font, and it takes up space, but nothing is drawn. During the *swap period* that follows, the text is drawn in the fallback font, and if the real font arrives it replaces the fallback. Then comes the *failure period*: the fallback stays for the life of the page, even if the font turns up.

```
              font first needed
              │
   block      ████████████████▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ ─▶
   swap       █▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ ─▶
   fallback   █▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒──────────────────────────────────────────── ─▶
   optional   █─────────────────────────────────────────────────────────── ─▶
              │               │
              0             about 3 s

   █  block period: text is laid out but invisible
   ▒  swap period: fallback is shown, and the font replaces it on arrival
   ─  failure period: fallback stays, and the font is not used on this page
```

The durations are the specification's recommendations, about three seconds for a "short" period and a hundred milliseconds or less for an "extremely small" one, and a browser is free to choose its own. This part is a heuristic. The default, `auto`, is whatever the browser decides, and in practice resembles `block`.

Each policy is a different bet. `block` bets that the font matters more than the words, and shows nothing for up to three seconds, the *flash of invisible text*. `swap` bets that the words matter more, shows them at once in the fallback, and replaces the font whenever it arrives, even ten seconds in: the *flash of unstyled text*. `fallback` is `swap` with a deadline, after which the page stays as it is. `optional` gives the font a hundred milliseconds, which in practice means "use it if it is already in the cache," and never changes the text afterwards. A font fetched during this visit is for the next one.

### A swap is a layout

Both names describe what the reader sees. Neither says what layout does. When the font swaps in, every run of text that uses it is shaped again with the new glyphs. Every width changes. Lines break in different places. Paragraphs gain or lose lines. With `line-height: normal`, every line changes height as well. Every box below moves. This is the width that changed by itself: the 621-pixel line became a 478-pixel line because a font requested at time zero arrived at time three seconds. Nothing re-rendered, in a framework's sense of the word. No state changed, and the DOM is identical. The layout is different because one of its inputs was the time.

*Assumption to notice:* we assumed the font the designer chose is the font the reader sees. For the first moments of a cold load, and for the whole visit on a bad connection, the reader sees the fallback, and the page has to work in both.

You cannot prevent the swap without giving up either the font or the early text. What you can do is make the two layouts nearly identical, by making the fallback imitate the web font's metrics. The descriptors for this belong to `@font-face`, and they go on a second face that wraps a local font:

```css
@font-face {
  font-family: "Inter Fallback";
  src: local("Arial");
  size-adjust: 107.12%;
  ascent-override: 90.44%;
  descent-override: 22.52%;
  line-gap-override: 0%;
}
body { font-family: "Inter", "Inter Fallback", sans-serif; }
```

The numbers come from arithmetic. `size-adjust` scales every glyph of the fallback, and setting it to the ratio of the two fonts' average character widths, 1.0712, makes Arial's text as wide on average as Inter's. The three overrides replace Arial's vertical metrics with Inter's, so that `normal` comes out at 1.21 for both. One subtlety explains the odd-looking values: `size-adjust` scales the overrides too, so each must be divided by it. Inter's ascent of 0.9688 becomes 0.9688 ÷ 1.0712 = 0.9044, and its descent of 0.2412 becomes 0.2252.

Line heights now match exactly. Widths match *on average*, which means most lines break where they did before and some do not, because a string made mostly of i and l differs from the average by a different amount in each font. The shift is reduced, and some of it remains. The local font also has to exist: Arial is present on Windows and macOS and absent on Android, where the equivalent face would wrap Roboto and carry different numbers. And at the time of writing, the three override descriptors were long established in Chromium and Firefox and had only just arrived in Safari, which had supported `size-adjust` alone for some years. Test the fallback in the browsers you care about, by blocking the font request and looking at the page.

A *variable font* removes one hazard at its source. It carries a whole range of weights in one file, so a page that uses regular and semibold makes one request, and no weight can arrive later than another. The file is larger than a single static face, sometimes larger than two, so this too is a trade. And one kind of movement has nothing to do with loading: in many fonts, Inter among them, the digits have different widths, so a clock or a counter jitters sideways as it ticks. `font-variant-numeric: tabular-nums` selects digits of equal width where the font provides them.

## First Principles, Part Seven: Late Arrivals

Fonts are one input to layout that turns up after layout has run. Images are another, and they are the bigger boxes.

### Boxes whose content is elsewhere

CSS calls an image, a video, an iframe, or a canvas a *replaced element*. Its content lies outside the reach of CSS and comes with dimensions of its own: a photograph is 4,000 pixels by 3,000 whether or not any stylesheet agrees. These *natural* dimensions, and the ratio between them, feed layout the way intrinsic sizes do for text. If CSS specifies neither width nor height, the image is its natural size. If CSS specifies one, the other follows from the ratio. (A replaced element with no natural size at all, such as an iframe, falls back to 300 by 150 pixels, a number that has surprised everyone who has met it.)

The difficulty is that the natural dimensions are in the file, and the file arrives late. Until its first bytes are decoded the browser knows nothing about an `<img>` beyond its markup, and lays it out as an empty box with no height. Then the image arrives, the box becomes 200 pixels tall, and everything beneath it moves down by 200 pixels. Chapter 1 set this aside as "a different problem." This is that problem.

The repair is to state the dimensions in the markup. `<img width="400" height="200">` has always set the size of the image. Since around 2020 in Chromium and Firefox, and a little later in Safari, the same two attributes also give the element a default `aspect-ratio` of `auto 400 / 200`. That second effect is the one that matters in a responsive layout, where the stylesheet says:

```css
img { max-width: 100%; height: auto; }
```

The stylesheet overrides the attribute's height with `auto`, as it must if the image is to scale. Before the ratio mapping existed, `auto` meant "from the natural dimensions," which were unknown, so the box collapsed to nothing until the file arrived, attributes or no attributes. Now `auto` can be resolved from the ratio. The width comes down from the container, the height is that width times 200 over 400, and the box is the right size before one byte of the image has been received. The `auto` inside the ratio means that if the file turns out to have a different shape, the file wins.

In a responsive layout the attributes set no size. They tell layout the *shape* of something that has not arrived yet.

*Assumption to notice:* we assumed an image knows its size. The file knows it. The page does not, until the file arrives or somebody tells it, and the only one in a position to tell it is whoever writes the markup.

Where the ratio of the box and the ratio of the file differ, as with a square avatar and a rectangular photograph, `object-fit` chooses between distorting the image, which is the default, and cropping or letterboxing it with `cover` or `contain`.

### Choosing a file before there is a layout

Responsive images run into the direction of layout in a way that explains an API which otherwise looks like bureaucracy. `srcset` offers the browser several files and declares their widths:

```html
<img srcset="shot-480.jpg 480w, shot-960.jpg 960w, shot-1920.jpg 1920w"
     sizes="(min-width: 800px) 720px, 100vw"
     src="shot-960.jpg" width="1920" height="1080"
     alt="Error rate, last six hours">
```

To choose well, the browser needs to know how wide the image will be drawn. That is a question for layout. But the request for the image is issued by the preload scanner of Chapter 1, which runs ahead of the parser precisely so that requests can start before the DOM, the stylesheet, or any layout exists. The browser has to pick a file before it can know the width that would tell it which file to pick.

`sizes` is the way out, and it should be called what it is: the author's *prediction* of the layout, written in the only terms available before layout, which are the dimensions of the viewport. "On viewports at least 800 pixels wide this image will be 720 pixels wide; otherwise it will be as wide as the viewport." The browser multiplies by the device pixel ratio and takes the smallest file that is large enough. It never checks the prediction. If the layout changes and the attribute does not, the browser goes on fetching files that are too large, which wastes bytes, or too small, which looks blurred. This is the weakness of Decision 3 in another costume: one fact written down in two places, which will drift.

Lazy loading makes the opposite trade. An image with `loading="lazy"` is not requested until layout shows that it is near the viewport, so the request cannot come from the preload scanner and starts later. For an image far down the page, that is the point. For the main image at the top it is a self-inflicted delay, and that image should load eagerly and, if it matters, carry `fetchpriority="high"`. Because a lazy image waits for layout in any case, the browser *can* know its real width before choosing a file, and `sizes="auto"` asks it to. At the time of writing that worked in Chromium and Firefox and partly in Safari.

Chapter 10 owns what happens to an image after it arrives, and two facts from it matter here. Newer formats such as AVIF and WebP make the transfer smaller and do nothing for the memory an image occupies once decoded, which is its width times its height times four bytes whatever the format. And decoding takes time, so an image can be laid out, in place, and blank for a frame or two; `decoding="async"` tells the browser not to hold up other content waiting for it.

### Movement, measured

Fonts and images are two sources of late change. Content inserted by script after the first render is a third. They share a symptom: things the user is looking at move. The platform has a definition of this, with a number attached. A *layout shift* occurs when an element that is visible in the viewport starts at a different position in one frame than it did in the frame before. A shift is a change of position. A change of pixels in place, such as a hover colour, or a font swap that happens to leave every box where it was, is a repaint and not a shift. Each frame in which a shift happens gets a score.

```
   layout shift score  =  impact fraction  ×  distance fraction
```

The *impact fraction* is the share of the viewport covered by the old and new positions, taken together, of everything that moved. The *distance fraction* is the greatest distance anything moved, as a share of the viewport's larger dimension.

```
        before                      after
   ┌──────────────┐           ┌──────────────┐
   │    header    │           │    header    │       a 74-pixel banner is
   ├──────────────┤           ├──────────────┤  ─┐   inserted under a
   │    row 1     │           │░░░ banner ░░░│   │   74-pixel header
   │    row 2     │           ├──────────────┤   │
   │    row 3     │           │    row 1     │   │   old and new positions
   │    row 4     │           │    row 2     │   │   of all that moved:
   │    row 5     │           │    row 3     │   │   90% of the viewport
   │    ...       │           │    ...       │   │
   └──────────────┘           └──────────────┘  ─┘

   viewport 360 × 740:    impact 0.90  ×  distance 74 / 740  =  0.09
```

Two exclusions keep the definition fair. A shift within 500 milliseconds of a tap, a click, or a key press is flagged as expected, on the theory that the user asked for it. Nobody is surprised when an accordion opens. And a change of `transform` is not a shift at all, since the element's place in the layout did not change, which is one reason animation is done with transforms. At the time of writing only Chromium reports these scores to script, through the Layout Instability API. The shifts themselves happen in every browser. Chapter 9 takes up how the scores are aggregated into a metric and what a good value is.

### The browser's own repair

Browsers have a mitigation of their own for the commonest case. With *scroll anchoring*, when content changes size above the part of the page you are looking at, the browser picks a visible element as an anchor and adjusts the scroll position by exactly the amount the anchor moved. The page grows above you, and what you are reading stays where it was.

Now consider the same insertion on a page that has not been scrolled.

*Predict:* the page is at the top. A banner is inserted above the list. Does scroll anchoring protect the rows?

It does not, and it cannot. The specification lists the conditions under which anchoring is suppressed, and one of them is a scroll offset of zero. At the top of a page, no amount of scrolling could keep the content still *and* show the new banner, and the browser rightly assumes the banner is meant to be seen. Everything moves down by the height of the banner and the shift is recorded in full. That is the exact situation of every cookie notice, promotion bar, and "new version available" strip that loads a moment after the page does, and it is the moment at which the user is most likely to be reaching for something. Anchoring also arrived unevenly: Chromium and Firefox have had it for years, and Safari only recently.

The general repair is the one we applied to images: reserve the space before the content arrives. Give the slot for a late banner its height from the start, or put late arrivals where they displace nothing, overlaid or below what the user is reading. It is this chapter's opening observation turned into an instruction: if a box's size depends on something that arrives late, make it depend on something else.

## Layout as Work

Chapter 1 said that changes enter the pipeline at different rungs, and that layout is an expensive one because it is "global-ish."

### Dirty boxes

Engines do not lay out the whole page after every change. When script changes the DOM or a style, the affected boxes are marked *dirty*, and so are their ancestors. Nothing else happens yet. Layout is lazy. It runs when its result is needed, which is at one of two moments. Normally the moment is just before the next frame is painted, once, for all the changes made since the last frame. A hundred style changes in one event handler cost one layout.

The other moment is when script asks a question whose answer depends on layout. `offsetWidth`, `offsetHeight`, `getBoundingClientRect()`, `scrollTop`, `clientHeight`, `getComputedStyle()` for many properties, `innerText`, and `focus()` are all questions of that kind, and there are dozens more. If any box is dirty when one of them is called, the engine has no choice. It must run style and layout there and then, synchronously, in the middle of your function, to give a correct answer. This is a *forced synchronous layout*. One of them is rarely a concern. The damage is done by a loop.

```js
for (const row of rows) {
  const w = list.offsetWidth;                // read: forces layout if dirty
  row.style.height = (20 + w % 2) + "px";    // write: makes layout dirty
}
```

Each pass writes a style, which dirties the layout, and the next pass reads a dimension, which forces the layout to be recomputed. With two thousand rows, that is two thousand layouts. And each layout is not a constant amount of work, because changing the height of one row moves every row after it. Two thousand layouts, each touching up to two thousand rows, is millions of units of work where thousands would have done. The work grows with the square of the number of rows, which is what *quadratic* means. Hoist the read out of the loop, so that all the writes happen together and one layout follows, and the DOM ends in the same state.

The pattern is called layout thrashing, and it seldom looks like the example. It looks like a component that measures itself in a React effect and sets a style from the measurement, rendered two thousand times in a list. Each instance is innocent. The interleaving happens across instances. One repair is to separate reading from writing, all the reads and then all the writes. A better one is to stop asking. `ResizeObserver` reports an element's size after layout has run for its own reasons, and `IntersectionObserver` reports visibility the same way. Neither forces anything. Chapter 3 will say exactly where in a frame their callbacks run.

*Assumption to notice:* we assumed layout happens once, when the page loads. It happens whenever its inputs have changed and something needs the answer, and script decides how often that is.

### How far a change spreads

The cost of one layout depends on how much of the tree is dirty, and that depends on how far a change can propagate. A row that grows taller pushes down every later sibling and makes its parent taller, which pushes the parent's siblings, and so on up. The spread stops at a box whose own size and position cannot be affected by what is inside it. Height coming up the tree is the strength of the model, and here it is the cost: in normal flow, nothing stops the spread before the root.

CSS lets you declare a stopping place. `contain: layout` promises that nothing inside the box affects the layout of anything outside it except through the box's own size, and in exchange the box becomes a sealed formatting context and a containing block. `contain: paint` promises that nothing inside is drawn outside the box, which lets the browser skip painting the contents altogether while the box is off-screen. `contain: size` promises that the box's size does not depend on its contents at all, which means you have to give it one. These promises are enforced. Under paint containment, overflow is clipped. Under size containment, an element with no declared size collapses to zero. Containment trades flexibility for a boundary the engine can rely on.

`content-visibility: auto` puts the three together and adds a condition. The box has layout and paint containment at all times, and style containment as well, which keeps counters from leaking across the boundary. While it is off-screen it has size containment too, and the browser *skips its contents*: no style, no layout, and no paint for the subtree. As the box nears the viewport, its contents are rendered as usual. A skipped box has no content to take a height from, so `contain-intrinsic-size` supplies a placeholder, and its `auto` keyword tells the browser to remember the real size once the box has been rendered and to use that from then on.

```css
.row {
  content-visibility: auto;
  contain-intrinsic-size: auto 70px;
}
```

What distinguishes this from removing off-screen rows with script is that the content is still in the document. The specification requires that skipped content stay reachable by find-in-page, by keyboard focus, and by assistive technology, and when one of those reaches it the browser renders it. The costs are of a different kind. The total height of the list is an estimate until every row has been seen, so the scrollbar's thumb changes size as real heights replace placeholders. And every row still exists as elements, with the memory and the creation cost that implies. Chapter 10 picks up at the point where this stops being enough.

### The one permitted cycle

For years the most requested feature in CSS was a way for a component to style itself according to the width of its container, where media queries could only see the viewport. For years the answer was that it could not be done, and the reason is this chapter's model. If a container's width may depend on its contents, as it does for a float, a flex item, or anything else that is shrink-to-fit, and the styles of the contents may depend on the container's width, then a rule that makes the content wide when the container is narrow has no solution. It is the percentage-height cycle again, on the other axis.

Container queries shipped once the cycle had a breaker. To be queried, an element must declare `container-type: inline-size`, and that declaration applies *inline-size containment*: the element's width is computed as though it had no contents. Its width can then only come down from above. With that guaranteed, the engine can lay out the container, learn its width, and only then compute the styles of its descendants.

```css
.card-slot { container-type: inline-size; }

@container (min-width: 400px) {
  .card { display: grid; grid-template-columns: 96px 1fr; }
}
```

The price is the containment. A query container cannot be sized by its content along the queried axis, and one placed inside a shrink-to-fit parent collapses to nothing. A query on a container's *height* requires full size containment, which means declaring the height, which is rarely possible in a medium whose heights come from content. Width queries are everywhere and height queries are rare, and that is the direction of layout showing through the API. Chapter 15 designs components with container queries. Here it is enough to see why they have the shape they have.

## From Boxes to Pixels

The output of layout is geometry. Every box has a position and a size, and nothing has been drawn. The remaining rungs of the ladder turn that geometry into pixels.

### Pixels

A CSS pixel is not a pixel of the screen. The specification anchors it to a *reference pixel*, which is defined as an angle: about what one pixel of a 96-dpi display subtends at arm's length. A device maps that to however many physical pixels come closest, and `devicePixelRatio` is the mapping: 1 on an old desktop monitor, commonly 2 on a laptop, and anywhere from 2 to 4 on a phone. Nor is the ratio constant for a device, since zooming the page changes it.

Layout does not work in whole pixels of either kind. Percentages, `fr` units, and text metrics produce fractions, and engines keep them. Chromium lays out in units of one sixty-fourth of a pixel, which is why a third of 299 came back from `getBoundingClientRect()` as 99.65625, a multiple of 1/64. The older properties `offsetWidth` and `clientWidth` are defined to return integers, so they round, and code that adds up rounded widths accumulates an error of up to half a pixel per element. When fractional boxes are finally painted, their edges are snapped to device pixels, and neighbours can snap in different directions. The one-pixel seam between two adjacent backgrounds that appears at 110 percent zoom and nowhere else is this. The unit of 1/64 is an implementation detail of particular engines. Fractional layout, and snapping at paint, are common to all of them.

### Paint order, and layers

Paint walks the box tree and emits the display list in an order the specification fixes. Within each stacking context it is: the context's own background and borders, then descendants with a negative `z-index`, then blocks in the flow, floats, inline content, and last the positioned descendants in `z-index` order. That is why a stacking context behaves as a unit. Its contents are emitted together.

The display list is then divided into *layers*, and the motive is reuse. If part of the page is going to move relative to the rest, drawing it into its own bitmap once means that moving it is a matter of compositing the same bitmap in a new place, and compositing is the one rung that needs neither the main thread nor any repainting. Which content gets its own layer is the engine's decision, and here we are firmly among implementation details and heuristics. In Chromium the reasons include an active animation or transition of `transform` or `opacity`; a `will-change` that names one of those; 3D transforms; video and canvas elements; and scrollable areas, whose contents form a layer that slides beneath a clip. The reason that gets people into trouble is *overlap*. An element that must be drawn on top of something with its own layer cannot be drawn into the layer underneath, so it is promoted too, whether or not you asked.

A layer is not a stacking context, although the same properties often create both. A stacking context is an ordering rule in the specification, which every engine must honour. A layer is a bitmap that one engine chose to keep, and several stacking contexts usually share one.

Layers cost memory, and on a phone the arithmetic is unforgiving. A bitmap needs four bytes per device pixel.

```
   bytes  =  width × height × devicePixelRatio² × 4

   one full-screen layer on a 412 × 915 phone at a ratio of 2.625:
   412 × 915 × 2.625² × 4   ≈   10.4 MB
```

A list with `will-change: transform` on every row asks for a layer per row. Large layers are rasterized in tiles, as needed, which bounds the damage. But the instinct to "promote it to the GPU" as a general cure is backwards. A layer is a cache. It pays for itself when its contents stay the same while its position, scale, or opacity changes, and otherwise it is pure cost. `will-change` is best applied shortly before an animation and removed after it.

### Scrolling

Scrolling is the animation every page performs, and Chapter 1 said why it usually stays smooth when everything else is stuck. The content of a scrollable area is rasterized into tiles that extend beyond the visible part, and when the user drags, the compositor thread moves those tiles and presents the frame without help. The main thread is told afterwards. A `scroll` event is a report that scrolling has happened. It does not ask permission. What Chapter 1 left out is how a page loses this.

Three things spoil it. The first puts the main thread back in the path: an event listener that might cancel the scroll. A `wheel` or `touchstart` listener may call `preventDefault()`, so the compositor has to wait for the main thread to run it before it knows whether to scroll at all, unless the listener was registered with `{ passive: true }`, which is a promise not to cancel. So many pages got this wrong that Chromium, and other engines after it, began treating such listeners on the window, the document, and the body as passive by default. The `touch-action` property states the same intent ahead of time, with no script. The second does not involve the main thread at all: scrolling faster than the raster threads can produce tiles, which shows as blank areas that fill in a moment later. The third is doing with script what the compositor could have done alone. An element repositioned from a `scroll` handler trails the scroll by at least a frame, because the handler runs after the fact. `position: sticky` exists so that the commonest such effect can be computed by the compositor along with the scroll itself.

### Motion

Animation is where the ladder becomes a budget. At 60 frames a second there are 16.7 milliseconds per frame, and the rung at which an animated property enters the pipeline decides who pays, on every frame, for as long as the animation runs.

```
   animated property               style  layout  paint  composite  thread
   ───────────────────────────────────────────────────────────────────────────
   width, height, top, margin        ●      ●       ●        ●      main
   color, background, box-shadow     ●              ●        ●      main
   transform, opacity                                        ●      compositor
```

An animation of `transform` or `opacity`, on an element with its own layer, is handed to the compositor when it starts and does not need the main thread again. Some engines extend the short list, to `filter` for instance. None extends it to anything that affects layout.

There are three ways to declare an animation and one model beneath them. A CSS *transition* animates from the old computed value to the new one whenever a listed property changes. A CSS *animation* runs through named keyframes. `element.animate()` creates one from script. All three produce objects in the Web Animations model, which has three parts: a *timeline*, which supplies the current time; an *effect*, which says what the target looks like at each point of a duration; and an *animation*, which connects the two and can be paused, reversed, sped up, or sought. `element.getAnimations()` returns them whichever syntax created them, which makes it the first thing to reach for when debugging. A transition that "isn't running" can be inspected as an object, and awaited through its `finished` promise.

A transition needs a *before*. It starts when a computed value differs between one style computation and the next, so an element that is inserted and given its final style in the same task has no previous value, and appears at once in its end state. (`@starting-style` exists to supply one.) And a transition needs two numbers to interpolate between, which is why `height` cannot be animated from `0` to `auto`: `auto` is not a number until layout has run. Chromium has an opt-in, `interpolate-size`, that makes the browser resolve the keyword for this purpose, and at the time of writing it was the only engine that did. Either way, an animated height is a layout on every frame, on the main thread, moving everything below it.

Atlas had one of these. On the detail page, the panel for changing an incident's status opened with a transition on `max-height`, the usual workaround for `auto`. A recording on the target phone showed a layout of the whole page in every frame of the transition, with the timeline of updates beneath the panel moving each time. We replaced it with a fade and a small `transform`, and gave up the slide: the content below the panel now moves once, at the start.

The technique known as FLIP (first, last, invert, play) gets round this, and the platform has since adopted it. Measure the element where it is. Apply the final layout at once and measure again. Apply a `transform` that makes the element *look* as though it were still in its first position. Then animate that transform away. There has been one layout, and every frame of the animation is compositor work. The price is that for the duration the element is a scaled picture of itself, and scaled text looks stretched.

*View transitions* are this idea carried out by the browser. Call `document.startViewTransition()` with a callback, and the browser takes a snapshot of the current page, runs the callback, which may change the DOM by any means you like, lays out the new state, and animates from the snapshot to the new state using a tree of pseudo-elements that sits above the page. Those animations are ordinary CSS animations on the pseudo-elements, of opacity for the cross-fade and of transform and size for anything that moves, so they can be restyled, and engines run most of the work off the main thread. An element given a `view-transition-name` is captured separately and travels from its old position and size to its new ones, which is how a row in a list appears to grow into the heading of a detail page. The same can happen across a full navigation between two pages of the same origin, if both opt in with `@view-transition`. Same-document transitions were in all three engines at the time of writing, and the cross-document kind had reached Firefox only very recently. One operational caution: rendering is held while your callback runs, and while the animation plays the overlay sits on top of the page, so a long transition is a slow interface however smooth it looks.

*Scroll-driven animations* replace the timeline. With `animation-timeline: scroll()` or `view()`, the animation's progress is tied to a scroll position, or to an element's passage through the viewport, in place of the clock. The compositor already owns scrolling, so for the properties it can animate alone it computes both in the same frame, and the progress bar or reveal effect that used to need a `scroll` listener, and lagged, needs no script. Chromium has had these since 2023. Safari and Firefox gained them much more recently, so for now they are an enhancement to add on top of a page that works without them.

Large movement on a screen makes some people ill. For a person with a vestibular disorder it can cause nausea, and operating systems have a setting to ask for less of it, which `@media (prefers-reduced-motion: reduce)` reports. Honouring it means replacing movement with a fade or with nothing. A shorter duration is still movement.

## Inside the Platform

The last several sections were written in terms of specifications: what sizes must result. How an engine arrives at them is its own business, and the three engines organize the work differently. What follows are implementation details, as each project describes them, and they change.

Chromium's layout engine was rewritten over several years under the name LayoutNG, and its design is this chapter's model turned into a function signature. Laying out a box is a function that takes the box and a *constraint space* (the available size, whether each dimension is definite, and little else) and returns an immutable *fragment*: a size, and the positions of the child fragments. Constraints in, size out. Because the output depends only on the inputs it can be cached, and when the same box is laid out again under the same constraint space, the engine hands back the fragment it already has. Min-content and max-content sizes come from a separate function and are cached in the same way.

The engine it replaced kept one mutable tree and wrote sizes into it in place, which made caching unreliable, and Chromium's engineers have described the consequence. A flex or grid container often lays out its children twice, once to measure them and once for real. If the children are flex or grid containers themselves, they do the same, and without a dependable cache each level doubles the work of the level beneath it. Ten levels of nesting can mean a thousand layouts of the innermost box. Pages hit this in practice, and what it looked like was a layout that took seconds after a trivial change. This is the engine "that did not" from Part Two, and it is the best evidence we know for the claim that asking a box for its intrinsic size has a price.

WebKit and Gecko keep long-lived trees of layout objects, which WebKit calls renderers and Gecko calls frames, mark them dirty, and recompute in place, with intrinsic sizes cached on the objects. Gecko's word for layout, *reflow*, is the one that escaped into general use. The observable results are the same, by specification. The performance cliffs are in different places, which is a reason to profile in more than one browser before concluding that a layout is cheap.

For text, Chromium and Firefox shape with the same open-source library, HarfBuzz, and Safari relies on Apple's Core Text. All three cache shaped runs. Shaping results for common scripts agree closely across engines. Line heights and fallback fonts agree less well, because the fallback comes from the operating system.

Compositing differs most of all. Chromium decides on layers after paint, working from the display list, and rasterizes them into tiles. Safari hands its layers to Core Animation, the system compositor that native applications on Apple platforms use. Firefox's WebRender differs from both: the display list for the whole page goes to a renderer designed along the lines of a game engine, which draws with the GPU and caches what did not change, so the question "does this element have its own layer" has a different answer there. When Chromium's DevTools shows a list of layers and a reason for each, it is showing one engine's strategy. What the engines share is the shape of the ladder: transforms and opacity are cheap everywhere, and layout is expensive everywhere. The rungs in between are not standardized.

## Experiments

Everything above is a claim, and claims about layout are cheap to check. A page of twenty lines and one call to `getBoundingClientRect()` settles most of them. We ran these experiments in a Chromium-based browser, and the numbers quoted are from that run. Yours will differ with your fonts and platform. The relationships between them should not. Running the experiments in Firefox and Safari as well is the quickest way to learn which of this chapter's claims are specification and which are one engine.

Several of them need the laboratory server from Chapter 1, for its `?delay=` parameter. Its table of types needs two more entries, so that it can serve an image and a font:

```js
const types = {
  ".html": "text/html", ".css": "text/css",
  ".js": "text/javascript", ".json": "application/json",
  ".svg": "image/svg+xml", ".woff2": "font/woff2",
};
```

You will also need an image, saved as `box.svg`,

```html
<svg xmlns="http://www.w3.org/2000/svg" width="400" height="200">
  <rect width="400" height="200" fill="#456"/>
</svg>
```

and any web font file you have to hand, copied into the directory as `font.woff2`. Which font does not matter, so long as it does not resemble your system's monospace.

The discipline is the same as before: read the setup, write down a prediction, and only then run it. Some of these pages you have already met, with their results, as counterexamples. For those, check that your machine agrees, and save your prediction for the variation that follows, which the chapter has not answered.

### Experiment 1: One element, six parents

```html
<!doctype html>
<style>
  body { margin: 0; width: 600px; }
  .box { border: 1px solid; padding: 10px; }
</style>
<section><div class="box">short</div></section>
<section style="display: flex"><div class="box">short</div></section>
<section><div class="box" style="float: left">short</div></section>
<section style="clear: left; position: relative; height: 50px">
  <div class="box" style="position: absolute">short</div></section>
<section><div class="box" style="display: inline-block">short</div></section>
<section style="display: grid"><div class="box">short</div></section>
<script>
  const boxes = [...document.querySelectorAll(".box")];
  window.measure = () => boxes.map(b => b.getBoundingClientRect().width);
  window.fill = text => boxes.forEach(b => b.textContent = text);
</script>
```

*Predict:* the six values that `measure()` returns. Then call `fill()` with a sentence repeated forty times, and predict again. Then call `fill("x".repeat(120))`, and predict a third time.

What you should find: 600, 54, 54, 54, 54, 600; then 600 six times; then 600 followed by five values near 982. The first box is solved by the width equation and never looks at its content. The middle four are fit-content. The grid item fills its column, and the column is sized by its content once the content cannot shrink.

Now put the word "short" back and add `width: 100%` to `.box`.

*Predict:* the six widths.

Five of the boxes become 622 pixels wide, and one stays at 600. Working out which one, and why, is a fair test of Part Four.

### Experiment 2: The item that will not shrink

```html
<!doctype html>
<style>
  body { margin: 0; font: 16px/1.4 Arial, sans-serif; }
  .row { display: flex; gap: 8px; width: 320px; outline: 1px solid red; }
  .badge { flex: none; width: 56px; }
  .title { flex: 1; }
  .time { flex: none; width: 48px; }
</style>
<div class="row">
  <span class="badge">SEV1</span>
  <span class="title">java.sql.SQLTransientConnectionException:
    HikariPool-1 - Connection is not available</span>
  <span class="time">03:12</span>
</div>
```

*Predict:* the width of `.title`, and the row's `scrollWidth` beside its `clientWidth`.

Then give `.title` each of these in turn, removing one before trying the next: `min-width: 0`; `overflow-wrap: anywhere`; `overflow-wrap: break-word`; `overflow: hidden`. For each, predict the title's width, and whether anything overflows anything.

What you should find: the title starts at about 311 pixels, and the row has a `scrollWidth` of 431 against a `clientWidth` of 320. `min-width: 0` makes the title 200 wide, with its text spilling across the time. `overflow-wrap: anywhere` makes it 200 wide and wrapped, with nothing spilling. `overflow-wrap: break-word` changes nothing at all. `overflow: hidden` makes it 200 wide and cuts the text off. Four declarations, three mechanisms, and only one of them both shrinks the box and breaks the text.

Now change `.row` to `display: grid; grid-template-columns: 56px 1fr 48px` and repeat all four. Then change `1fr` to `minmax(0, 1fr)`.

### Experiment 3: A percentage of nothing

```html
<!doctype html>
<style>
  body { margin: 0; font: 16px/20px Arial, sans-serif; }
  .parent { border: 1px solid; }
  .child { height: 100%; background: silver; }
</style>
<div class="parent"><div class="child">a</div></div>
<div class="parent" style="height: 200px"><div class="child">b</div></div>
<div class="parent" style="min-height: 200px"><div class="child">c</div></div>
<div class="parent" style="min-height: 200px; display: flex">
  <div><div class="child">d</div></div>
</div>
```

*Predict:* the height of each silver box.

What you should find: 20, 200, 20, 200. The first has nothing definite to resolve against. The second has. The third has a parent that is visibly 200 pixels tall and formally of indefinite height. In the fourth, the unnamed `<div>` in the middle is a flex item stretched to the height of its container; the stretch makes its height definite, and the percentage inside it resolves. Now remove that middle `<div>`, so that the flex item itself carries `height: 100%`.

*Predict:* 20 or 200? Run it, and then run it in a second browser.

### Experiment 4: The gap under the image

```html
<!doctype html>
<style>
  body { margin: 0; }
  .frame { background: tomato; width: 400px; }
</style>
<div class="frame"><img src="/box.svg" width="400" height="200"></div>
```

*Predict:* the height of `.frame`. Then predict it again with `font-size: 64px` on the frame, which contains no text. Then, back at the default font size, with `line-height: 3` on the frame.

What you should find: about 204, then about 216, then about 219. A strip of the frame's background shows beneath the image, and it grows with a font that is never used to draw anything, and with a line height that has no line of text to space. Now remove the strip in three ways, separately: `display: block` on the image; `vertical-align: bottom` on the image; `line-height: 0` on the frame. Each gives 200. Say which part of the explanation in Part Three each one defeats.

### Experiment 5: The font that arrives late

```html
<!doctype html>
<style>
  @font-face {
    font-family: "Late";
    src: url("/font.woff2?delay=3000");
    font-display: swap;
  }
  p { font: 24px "Late", monospace; display: inline-block; }
</style>
<p id="p">The quick brown fox jumps over the lazy dog</p>
<script>
  const p = document.getElementById("p");
  const log = label => console.log(label,
    Math.round(performance.now()), p.getBoundingClientRect().width);
  log("first");
  document.fonts.ready.then(() => log("fonts ready"));
</script>
```

*Predict:* what you will see during the first three seconds, and the two widths that are logged.

What you should find: the sentence appears at once in the monospace fallback, and at three seconds it changes font and width. On our machine the widths were 621 and 478. Now change `swap` to `block`.

*Predict:* what you will see, and the first logged width.

The text is invisible for three seconds and its first width is still 621. Invisible text is laid out, with the fallback's metrics, and takes up room. Change to `fallback` with a delay of 5000: the font arrives after its swap period has ended, and the text never changes. Change to `optional` with the original delay: it never changes either.

Last, the request itself. Empty the paragraph in the HTML, and add a line to the script that fills it after two seconds:

```js
setTimeout(() => { p.textContent = "Now there is text"; }, 2000);
```

*Predict:* at what time, in the Network panel, does the request for the font start?

At two seconds, not at zero. Until some text needed the font, the rule was only a declaration.

### Experiment 6: Reading layout in a loop

```html
<!doctype html>
<div id="list"></div>
<script>
  const list = document.getElementById("list");
  for (let i = 0; i < 2000; i++) {
    const row = document.createElement("div");
    row.textContent = "row " + i;
    list.append(row);
  }
  const rows = [...list.children];

  function interleaved(h) {
    for (const row of rows) {
      const w = list.offsetWidth;                 // read
      row.style.height = (h + w % 2) + "px";      // write
    }
  }
  function batched(h) {
    const w = list.offsetWidth;                   // read once
    for (const row of rows) row.style.height = (h + w % 2) + "px";
  }
  function time(fn, h) {
    const start = performance.now();
    fn(h);
    list.offsetWidth;          // both versions pay for one final layout
    return Math.round(performance.now() - start);
  }
</script>
```

*Predict:* the ratio between `time(interleaved, 20)` and `time(batched, 30)`. A factor of two? Of ten?

What you should find: on our laptop, about 880 milliseconds against 3, a factor of nearly three hundred. (Pass a different height on each call, or nothing is invalidated and there is nothing to measure.) Record the interleaved version in the Performance panel and look at what the main thread did: one long task made almost entirely of layout, which Chromium flags as forced.

Then double the list to 4,000 rows.

*Predict:* does the interleaved time double?

On a second run, ours went from 890 milliseconds to 3,450, very nearly four times, while the batched version went from 3 to 7. Twice the rows meant twice as many layouts, each over twice as many rows.

### Experiment 7: Watching things move

This one needs Chromium, the only engine that reports layout shifts to script.

```html
<!doctype html>
<p>Above the image.</p>
<img src="/box.svg?delay=2000">
<p>Below the image.</p>
<script>
  new PerformanceObserver(list => {
    for (const entry of list.getEntries()) {
      console.log(entry.value.toFixed(4), entry.hadRecentInput,
        entry.sources.map(s => s.node));
    }
  }).observe({ type: "layout-shift", buffered: true });
</script>
```

*Predict:* how many entries are logged, when, and which node they name.

What you should find: one entry at two seconds, naming the second paragraph, with `hadRecentInput` false. The score is small, under 0.01 in our window, because one short line moved in a large viewport. The score measures how much of the viewport moved and how far, not how much it mattered. Add `width="400" height="200"` to the image and reload. There are no entries, because the box was 200 pixels tall from the start.

For the second half, build a page of sixty rows, each 100 pixels tall, and a function that inserts a 300-pixel banner before the first row. Call the function from the console with the page scrolled to the top. Then scroll down a few screens and call it again, noting `scrollY` before and after.

*Predict:* in which case do the rows on screen move, and what does `scrollY` read after each insertion?

What you should find: at the top, every row moves down, `scrollY` stays at zero, and a large shift is logged, 0.29 in our window. After scrolling, the rows on screen stay exactly where they were, `scrollY` has grown by 300 without any scroll by you, and nothing is logged. Set `overflow-anchor: none` on the root element and do it once more, and the rows jump.

### Experiment 8: Two animations and a busy main thread

```html
<!doctype html>
<style>
  .dot { width: 40px; height: 40px; background: teal; margin: 20px; }
  #a { animation: by-transform 1s infinite alternate linear; }
  #b { animation: by-margin 1s infinite alternate linear; }
  @keyframes by-transform { to { transform: translateX(300px); } }
  @keyframes by-margin { to { margin-left: 320px; } }
</style>
<div class="dot" id="a"></div>
<div class="dot" id="b"></div>
<button id="block">Block the main thread for two seconds</button>
<script>
  document.getElementById("block").onclick = () => {
    const start = performance.now();
    while (performance.now() - start < 2000) {}
  };
</script>
```

*Predict:* what each square does while the loop runs. Then, before you call `document.getAnimations()` in the console: will anything it returns tell you which of the two animations runs off the main thread?

What you should find: the first square keeps moving, and the second stops dead for two seconds and then jumps to where it ought to be. They looked identical until the main thread was taken away. `document.getAnimations()` returns two `CSSAnimation` objects on the same document timeline, and nothing in them says that one of the two runs on another thread. That decision was the engine's, made from the property being animated. Finally, make the page tall, press the button, and try to scroll while the loop runs.

## Atlas: Real Content Arrives

Atlas has been in use for a month, and three things have happened that its authors did not arrange. A monitoring system has been connected, and it opens incidents with titles of its own composition. Responders have begun attaching screenshots of dashboards to incidents, because at three in the morning a graph is worth a paragraph. And nobody has ever removed anything from the list, which now holds about two thousand incidents, open and resolved. Only one of these was built on purpose. Together they are the difference between test data and data.

The question Atlas asks in every chapter is which of its assumptions has stopped being true. Three have: that content is short, that an image knows its size, and that the list is small.

### The row that would not shrink

The row's stylesheet is the one from Part Four, with 12 pixels of padding. On the 360-pixel phone of the opening scene, the title is offered 360 − 24 − 56 − 48 − 16 = 216 pixels. Atlas sets titles in semibold, in which the first unbreakable unit of the monitoring system's title is 336 pixels wide. Part Four predicts what follows, and measurement agrees. The title is 336 pixels wide, the row's contents end at 12 + 56 + 8 + 336 + 8 + 48 = 468, and the document's `scrollWidth` is 468 against a viewport of 360, and the loop from Part Five prints the page's containers down to the row and stops there: the row's contents are wider than the row, and its widest child is the title.

The repair is the pair of declarations whose mechanisms we now know.

```css
.title { flex: 1; min-width: 0; overflow-wrap: anywhere; }
```

Measured again, the document's `scrollWidth` equals the viewport's width, at every width down to 240 pixels. The row holds. It also has a new shape. The monitoring system's title wraps to six lines, and its row is about 160 pixels tall where its neighbours are 47. A screen that showed fifteen incidents now shows five or six. The overflow is repaired, and the height of a row now depends on its title.

### Screenshots

The detail view renders an incident's attachments as images, each as wide as the column.

```html
<img src="/attachments/9f2c/error-rate.png" alt="Error rate">
```

Atlas does not say how big they are, because Atlas does not know. They are whatever a responder's screen captured. On the target phone, the text of the incident renders first. Then each screenshot arrives in its own time, and pushes everything beneath it down by its height. The timeline of updates sits beneath the attachments, and it is what the responder came to read. With an observer for `layout-shift` entries running on a throttled, cold load of an incident with three attachments, we record three shifts, scoring 0.11, 0.14, and 0.09. The text under the reader's eyes moves three times in the two seconds after the page looked ready.

Nothing in the stylesheet can repair this, because the stylesheet does not have the missing fact. `aspect-ratio: 16 / 9` on the images would be a guess, and screenshots of phones, cropped graphs, and photographs of whiteboards would each prove it wrong. But the fact does exist, earlier in the system. The server receives the upload and decodes the image to make a thumbnail. At that moment it knows the dimensions, and it throws them away. So the repair is a change to the API, not to the CSS. Each attachment in the response now carries its width and height,

```json
{ "url": "/attachments/9f2c/error-rate.png", "width": 2880, "height": 1620 }
```

and the client passes them through.

```html
<img src="/attachments/9f2c/error-rate.png" width="2880" height="1620"
     loading="lazy" decoding="async" alt="Error rate">
```

With `max-width: 100%; height: auto` in the stylesheet, each box has its final size as soon as the JSON has been rendered, and the same recording shows no shifts. Attachments uploaded before the change have no stored dimensions. For those the client reserves a 16:9 box with `object-fit: contain`, which is the guess we just rejected, kept as the least bad placeholder until a job has filled in the real numbers.

Notice where the fix landed. Layout stability on the detail page turned out to be a property of an upload handler. The interface could only reserve space for something whose size it had been told, and the only component able to tell it was on the other side of the API. Chapter 16 builds a general argument from cases like this one.

### Two thousand rows

Atlas has been assuming, without anyone having written it down, that the list is small enough to render in full. With two thousand incidents, rendering in full means two thousand rows of three boxes each, with text in every one to shape and break. On the target phone, the last step of the critical path, which Chapter 1 wrote down as "render" and did not bother to size, now takes about 300 milliseconds: some 160 in script, creating elements, and 140 in style and layout. Usable time has gone from 2,400 milliseconds to about 2,700, in the wrong direction from a requirement of 2,000. And the 140 is paid again whenever something invalidates the whole list: a font swap, a rotation of the phone, a change of text size.

Almost none of that layout is for anything on the screen, where ten or twelve rows are visible at most. This is the case `content-visibility` was made for.

```css
.row {
  content-visibility: auto;
  contain-intrinsic-size: auto 70px;
}
```

On our laptop, style and layout for a list like this fell from between 19 and 31 milliseconds to between 3 and 5, and a full relayout after a change of width fell from 12 to about 1. Scaled to the target phone, which we take to be about five times slower at this kind of work, the 140 becomes roughly 20, and usable time comes back to about 2,580. These are illustrative figures, like all of Atlas's, and the proportion matters more than the values. The cost of layout now follows the number of rows on the screen, not the number in the list.

Three things are not solved, and the improvement should not be allowed to hide them. Script still creates two thousand rows of elements, and that 160 milliseconds is untouched. The API still sends two thousand incidents in order to show a screenful, which is a question about data, and Chapter 7's. And the list's total height is now an estimate. With titles free to wrap, rows vary between 47 pixels and 160, the 70-pixel placeholder is wrong for most of them, and the scrollbar's thumb creeps as real heights are discovered.

## A Failure Story

Two weeks after the wrapping fix, a responder mentions in the team's channel that Atlas "keeps opening the wrong incident." Twice she has tapped an incident in the list and landed on the one next to it. The second time she did not notice, and set the status of an unrelated incident to *mitigated*. Somebody else caught it twenty minutes later. No system had failed. A healthy-looking status on the wrong incident is nonetheless exactly the kind of error an incident tool exists to prevent.

The first response is the natural one. Rows are close together, it was the middle of the night, and thumbs are imprecise. One of the two engineers opens Atlas on a phone, taps a dozen rows, and arrives at a dozen correct incidents. The report is filed, mentally, under user error.

Stop there, and do what the failure story in Chapter 1 asked for. Write down what has been *observed* and what has been *hypothesized*.

Observed: one user, twice in a week, on a phone, on a mobile network, opened the incident adjacent to the one she meant. Both times she had just opened the application. A developer on the office network could not reproduce it in a dozen attempts.

Hypothesized: that she missed. This explains the observation. It would also explain any other observation, which is the mark of a hypothesis that has not been tested. Two alternatives are available. The list might have *re-sorted* between her seeing it and touching it, if new data arrived. Or the rows might have *moved* without changing order.

The second engineer takes the alternatives seriously because of one detail in the report: "just opened the application." A slip of the thumb has no reason to prefer the first seconds after launch. Something that changes during those seconds does.

Re-sorting is ruled out quickly, and by evidence. Atlas fetches `/api/incidents` once per load, the Network panel shows the one request, and no code path reorders rows after the first render. That leaves movement, and movement can be recorded. The second engineer loads Atlas the way the responder did: on the profile of Decision 5, throttled to its 4G, with the cache cleared. An observer for `layout-shift` entries reports this.

```
   2,580 ms    list appears
   3,290 ms    layout-shift    value 0.08    hadRecentInput: false
               sources: five rows of the list
```

The list appears, and 700 milliseconds later rows move. Three titles on screen have each gained a line, and every row beneath the last of them is 67 pixels lower than it was, which is more than the height of a one-line row. The timing fits: long enough after the list appeared to have found a row and begun the tap, too short to have finished it. Nothing in the application runs at 3,290 milliseconds. Something in the Network panel does. `inter-600.woff2` finishes loading at 3,280.

Decision 4 made fonts non-blocking, with a system fallback, and the shell has preloaded Atlas's one font file ever since. Since then, titles have been set in semibold. A second file, `inter-600.woff2`, joined the first, and nobody added a second preload. The semibold face is used for exactly one thing, which is incident titles. So it is not requested until layout first meets a title, and that happens when the list is first rendered, at 2,580 milliseconds. On that network it takes 700 milliseconds to arrive. Until it does, titles are drawn in the system's bold. When it does, every title is shaped again, and since titles have been free to wrap ever since the last fix, some now wrap in different places. A title that took two lines in the fallback takes three in Inter, and its row is 22 pixels taller. Every row below a changed row moves. A thumb already descending toward where a row was arrives where its neighbour now is.

Why had the developers never seen it? Not because of their network. The font files are immutable and cached for a year, and every developer's browser has held them since the day they were added. On a warm cache the semibold face is available within the first hundred milliseconds of being needed, inside the block period, and the fallback is never drawn. Clearing the cache was the step in the reproduction that mattered. Chapter 1 found that fast hardware and localhost hide dependency structure. A warm cache hides time in the same way.

*Assumption to notice:* we assumed our cache was the user's cache. Every file a developer has already fetched is a dependency the developer cannot see being late.

Look again at the number in that recording. A score of 0.08 is under the 0.1 that the usual guidance treats as good, a threshold Chapter 9 examines. A dashboard would have coloured this page green. The score says that most of the viewport moved a short distance, which is true, and it has no way of saying that the distance was a little more than one row and that the user's thumb was in the air at the time.

There were three causes, and removing any one would have prevented the incident. A font arrived after the content it styles was on the screen. The fallback differed from the font enough to change where lines broke. And the height of a row was a function of where lines broke. The first is a loading problem, the second a metrics problem, the third a layout problem. Each was introduced by a decision that was correct on its own terms: non-blocking fonts repaired a blank page, and wrapping repaired an overflowing row.

The team removes all three, on the principle that a tap landing on the wrong incident deserves more than one line of defence. Both faces are preloaded, so the semibold is in flight before the bundle has finished downloading. (One variable file would remove the ordering problem altogether. For Inter it is larger than the two static files together, on a critical path that is already over its budget, so the team keeps two files and two preloads.) The fallback faces are given Inter's metrics by the arithmetic of Part Six, one adjusted face per weight. And the row is redesigned so that its height does not depend on its title at all, which is the subject of the engineering decision below. Run again, cold and throttled, the list appears and the observer logs nothing.

Observation, hypothesis, evidence, decision. The discipline cost about an hour. The first hypothesis, the one that blamed the user, would have cost nothing, and would have stayed wrong for as long as anyone believed it.

## Measurement: Observations and Theories

Layout has an advantage over the network as a thing to measure: the browser will tell you the answer exactly, and at once. The skill is in knowing which question each tool answers.

For the size and position of a box, `getBoundingClientRect()` gives the border box in fractional CSS pixels, relative to the viewport, after transforms. `offsetWidth` and `clientWidth` give integers, before transforms, and differ from each other by borders and scrollbars. `scrollWidth` reports how far content extends, which is how we found an overflow that no box's width betrayed. `getComputedStyle()` is the one with a trap. For `width`, `height`, margins, and offsets, on a box to which the property applies, it returns the *used* value in pixels. It will not show you the `auto` or the percentage that the cascade produced, and it will force a layout in order to answer. Each of these is an observation of one frame. Used in a loop alongside writes, each is also the cause of the cost you were trying to measure.

For change over time, prefer the observers, which report without forcing anything. `ResizeObserver` tells you when a box's size changes, whatever the reason, and is how you would learn that a font swap resized something. `document.fonts` exposes every face with its `status`, and a `ready` promise; logging the weight and status of each face at the moment your content first renders answers the very question the failure story turned on. A `PerformanceObserver` for `layout-shift` gives the score, the time, whether input preceded the shift, and up to five of the nodes that moved, in Chromium only. All of this is measurement on a machine in front of us. Atlas has no way yet to hear about a shift, or a late font, on a responder's phone, and Chapter 20 builds one. `element.getAnimations()` lists what is animating.

In DevTools, a performance recording shows layout as blocks on the main thread, marks the layouts that script forced, and draws layout shifts on a track of their own with the regions that moved. The Rendering tab can flash every repainted area and every shifted one as it happens. The Layers panel in Chromium lists each layer with its memory and the reason it exists.

This is where the distinction from Chapter 1 earns its keep. "The Layers panel shows 43 layers" is an observation. "That is why scrolling is slow" is a hypothesis, and it predicts something: that removing layers will make scrolling fast. "This shift scored 0.08" is an observation. "So it does not matter" is a theory about users, which the failure story refuted with one tap. And everything we measured in this chapter we measured once, on one machine. One run can show that a mechanism exists. It cannot show how often the mechanism bites your users, or how hard, and Chapter 9 is about that difference.

## An Engineering Decision

A title of unknown length has to go into a row of known width. A row can do four things about that, and Atlas has tried one of them by accident.

- *Truncate to one line*, with `white-space: nowrap`, `overflow: hidden`, and `text-overflow: ellipsis`. Every row is the same height, and the list is dense and perfectly stable. The cost is information. On the 360-pixel phone the monitoring system's title shows as `java.sql.SQLTransientConn…`, and so does every other incident of the same class. The words that tell one from another are at the end.
- *Wrap freely.* All of the information, always. The height of a row becomes a function of content, font, and width. Rows range from 47 pixels to 160, one long title takes a fifth of the screen, the scroll estimate is poor, and every late change to text is a shift. This is the option that produced the failure story.
- *Clamp to a fixed number of lines.* Wrap for up to two lines and then cut, with an ellipsis, in a row that is always two lines tall. It is as stable as truncation and shows two or three times as much of the title. It still loses the tail of the longest titles, and a short title sits above a line of empty space.
- *Measure and truncate in script*, cutting from the middle so that the start and the end both show. This keeps the most distinguishing parts of an identifier. It costs a measurement per row, which is the forced layout of an earlier section unless done with great care; it must be redone on resize and when a font loads; and it replaces the real text in the DOM with a mangled one, which breaks find-in-page and copying unless the full text is kept somewhere a search and a screen reader can reach.

It depends, and these are the variables. *Where in the string the distinguishing information sits*: in prose it is at the beginning, and in machine identifiers it is often at the end. *Whether the height of a row must be predictable*: for stability now, for the scroll estimate, and for any later move to rendering only the visible rows, which is far easier when every row is the same height. *How much the string can grow*, with the user's text size, and with translation, which Chapter 22 will tell us can add a third. *What truncation costs different people*: truncation in CSS leaves the whole title in the DOM, so a screen reader reads all of it and find-in-page finds it, while a sighted person on a touch screen has no way to see the rest short of opening the incident. *Who owns the string*, and whether a shorter one could simply be asked for.

For Atlas, the failure story settles the second variable. Predictable height is a requirement, and it was paid for with an incident. That removes free wrapping. The first variable argues against one line, since the monitoring system's titles differ at their ends. Middle truncation addresses that directly, and we judge its cost, in measurement and in the integrity of the text, too high for two thousand rows on a slow phone. Atlas clamps to two lines.

```css
.title {
  flex: 1;
  min-width: 0;
  min-height: 2lh;
  overflow-wrap: anywhere;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  overflow: hidden;
}
```

The prefixed properties are not a mistake. An unprefixed `line-clamp` is specified, and at the time of writing no engine had shipped it. This combination, a relic of an abandoned layout model, is what every engine implements. `min-height: 2lh` keeps two lines' height even under a short title, so that every row is the same size, and the placeholder given to `contain-intrinsic-size` in the Atlas section is now exact where it used to be an estimate.

This is the best answer available *in CSS*, and the better answer is not in CSS. The title is hard to fit because it is three things: an exception class, a pool name, and a message, joined by a machine into one string, and the list needs the first two and almost never the third. If the API delivered them as fields, the row could show `SQLTransientConnectionException` and `HikariPool-1` in a layout designed for them, and nothing would need cutting. The clamp treats a symptom at the last possible layer, and we record it as that.

## What Would Change Your Mind?

The clamp is a bet, and these observations would show that it lost. Responders telling us they cannot tell incidents apart in the list. Or the same thing visible in behaviour: a large share of visits to a detail page that last a second or two and then return, which is what opening an incident only to read its title looks like. A measurement, once Chapter 20 gives us the means, that a meaningful share of titles are cut by the clamp at phone widths. A locale in which ordinary titles run past two lines. Any of these would say that the list is hiding what it exists to show.

In the other direction, if the API begins to deliver the service and the error as separate fields, the clamp becomes unnecessary for most rows, and we would remove it, along with the row's dependence on a prefixed property. And if the list moves to rendering only its visible rows, a fixed row height changes from a preference to something close to a requirement, and the cost of ever going back to free wrapping rises. A layout decision made for stability today is becoming an assumption that later architecture will stand on. We write it down so that it stays a decision.

## Atlas: Decisions So Far

Decisions 1 to 6 were recorded at the end of Chapter 1. They stand, and one of them is refined below. This chapter adds five.

*Decision 7. Incident titles are clamped to two lines, in rows of fixed height, and may break anywhere.* Chosen because the height of a row must not depend on its content, after an incident in which it did, and because one line hides the part of a machine-written title that distinguishes it. Known weakness: the tail of a long title cannot be seen in the list, and the clamp depends on prefixed properties. Revisit when the API can supply the parts of a title as fields (Chapter 16), or if responders report that they cannot tell incidents apart.

*Decision 8. Every font face Atlas uses is preloaded, and each has a fallback face adjusted to its metrics.* This refines Decision 4, which made fonts non-blocking, and repairs a preload that had come to cover one file of two. Chosen because a face discovered at first render arrives after the content it styles. Known weakness: each preloaded file competes with the bundle on a slow connection, by an amount we have not measured, and the adjusted fallbacks assume local fonts that exist on some platforms and not on others. Revisit when Atlas is used in a script that Inter's Latin files do not cover (Chapter 22).

*Decision 9. Every image carries a width and height supplied by the API.* Chosen because the interface cannot reserve space for something whose size it has not been told. Known weakness: attachments uploaded before the change sit in a guessed 16:9 box until they are backfilled, and the client now depends on a field the server must never omit. Revisit when the API's contract is written down properly (Chapter 16).

*Decision 10. Off-screen rows are skipped with content-visibility, and every row is still created.* Chosen because it made the cost of layout follow the rows on screen, with one declaration, without giving up find-in-page. Known weakness: two thousand incidents are still fetched and two thousand rows still built, at about 160 milliseconds on the target device, and usable time stands near 2,580 milliseconds against a requirement of 2,000. Revisit in Chapter 7 for how much data to fetch, and in Chapters 9 and 10 for how many elements to create.

*Decision 11. Atlas animates only transform and opacity, and replaces movement with a fade when reduced motion is requested.* Chosen because the status panel's animated height cost the target device a layout of the page on every frame. Known weakness: content that expands opens at once, without sliding, and a design that wants more will have to argue with this decision. Revisit when Chapter 9 can measure what an animation costs on the target device.

## The Layer Beneath

How wide is a `<div>`? As wide as its parent, when it is a block in normal flow with nothing declared, and that is the solution of an equation. Otherwise its width is the result of a formula over two measurements of its content, held up by a minimum that the specification sets on your behalf and that you may need to revoke. It is resolved against a containing block that may not be its parent, in units that are not physical pixels, to a fraction of one. The answer holds until the next font, image, or insertion changes one of its inputs.

That answer leaves a good deal unexamined. We have said "before the next frame" and "in the same task" many times without saying what a frame or a task is, or who decides when layout and paint run relative to your code. We said that observers report "after layout" and did not say when their callbacks are called. We treated the main thread as a thing that is either busy or free, and never asked what it is busy with, or in what order. We measured everything once, which Chapter 9 will not let us get away with. We said "screen reader" and "focus" in passing, and left Chapter 5 to say what they require. We decided how to cut a title, and put off to Chapter 16 the better question of why the title is one string. And we assumed throughout that text runs from left to right in a language of short words, which Chapter 22 will take apart.

The nearest of those layers is time. Layout, paint, input, timers, promises, and your own functions share one thread, and everything in this chapter that happened "later," the font that arrived, the shift that followed, the layout that was forced, happened at a moment chosen by a scheduler we have not yet looked at.

The next chapter looks at it, and at the language whose code it schedules, and begins with a question that sounds as innocent as the last two: when does your code run?

## Exercises

As in Chapter 1, write the answer down before you check it.

### Prediction

**2.1** A `<div>` with `width: 50%; padding: 0 10%; border: 5px solid` is the child of a block 400 pixels wide. How wide is its border box? What does `box-sizing: border-box` change, and which rectangle does each percentage refer to in each case?

**2.2** A flex container 500 pixels wide holds three empty items with `flex: 1 1 200px`, `flex: 2 1 100px`, and `flex: 0 0 50px`. What are their widths? Now make the container 300 pixels wide and answer again. Show the arithmetic for both.

**2.3** A page sets `html { overflow-x: hidden }` to "prevent horizontal scrolling," and has a `position: sticky` sidebar inside `<main>`. Does the sidebar stick? Does your answer change if the declaration is moved from `html` to `main`? Explain the difference before you test it.

**2.4** An `<img width="800" height="600">` with `img { width: 100%; height: auto }` sits in a column 320 pixels wide, and its file has not arrived. How tall is its box? The file arrives and is 800 by 400. How tall is the box now, and which word in the mapped `aspect-ratio` value decided that?

**2.5** ◆ A grid 600 pixels wide has `grid-template-columns: repeat(3, 1fr)`. Two of its items contain one letter each, and the third is a `<pre>` holding a single line 1,060 pixels long. Predict the three column widths. Then predict them again with `overflow: auto` on the `<pre>`. The first answer surprises most people twice.

**2.6** ◆ A paragraph is set in a web font with `font-display: optional`, on a connection where the font takes 400 milliseconds. Describe what the reader sees on a first visit and on a second visit a day later. What must be true of the cache for your second answer to hold?

### Explanation

**2.7** Explain, to someone who knows the box model, why `margin: 0 auto` centres a block horizontally, why `margin: auto 0` does not centre it vertically, and why both work on a flex item.

**2.8** `overflow: hidden` on a flex item is widely recommended as the cure for an item that will not shrink. Explain why it works, and name two other things it does that the author probably did not intend.

**2.9** A colleague says that `font-display: swap` "avoids layout shift, because the text is always visible." What is right in that sentence, and what is wrong?

**2.10** Why can a container query ask about a container's width almost anywhere, and about its height almost nowhere? Use the words *definite*, *intrinsic*, and *cycle*.

**2.11** ◆ The Layout Instability API does not count a change of `transform` as a shift, and scroll anchoring is suppressed when `transform` changes on an ancestor of the anchor. Explain each choice from what a transform is and where it enters the pipeline.

### Debugging

**2.12** A modal dialog covers the whole screen on every page but one, where it is confined to a card in the middle of the page. The modal's CSS is the same everywhere. List the properties you would look for on the card and its ancestors, and say how you would confirm the cause in DevTools without reading a stylesheet.

**2.13** A banner is made to span the window from inside a centred column with `width: 100vw; margin-left: calc(50% - 50vw)`. On Windows only, the page gains a horizontal scrollbar. Explain it, say why the team's Macs and phones hid it, and write a full-width banner that uses no viewport units.

**2.14** A header has a strip of the page's background above it that no element's box accounts for. The header has no margin, and its first child is an `<h1>`. Someone gives the header `display: flex` for an unrelated reason. The strip vanishes, and the header grows taller by the same amount. Explain both changes.

**2.15** ◆ A dashboard takes four seconds to respond to any change of filter. The performance recording shows one long task, nearly all of it layout, made of thousands of small layouts. Each chart card has an effect that reads its container's width and then sets the size of its canvas. Explain the recording, and propose a change that keeps the cards independent of one another.

**2.16** ◆ Readers on slow connections report that an article's text is blank for a moment, appears, and then "jumps" about three seconds after the page opened, and never again. The `@font-face` rule says `font-display: block`. Reconstruct the timeline with its periods, say which font is on screen during each, and explain why nobody on the team has seen it.

### Experiment

**2.17** Build the fallback face of Part Six for a web font of your own choosing. Find its metrics, in the font's tables or in a published collection, compute the four descriptors, and compare a paragraph of 300 words in the fallback and in the web font by overlaying two screenshots. Where do the lines break differently, and what is it about those lines?

**2.18** Take Experiment 6 and replace the read inside the loop with a `ResizeObserver` on the list that stores its latest width. Measure again. Then describe a case in which this would give you the wrong number, because the value you needed was one that only exists after your own write.

**2.19** Build a list of 5,000 rows and measure a forced layout of it, with and without `content-visibility: auto`. Then use find-in-page to search for text in row 4,000, and record what the browser does and how long it takes. Repeat in a second engine.

**2.20** ◆ Record Experiment 8 in the Performance panel, with and without `will-change: transform` on the second square. Does the hint rescue the `margin-left` animation? Predict first. Then say what the hint can change and what it cannot.

### Design

**2.21** A table must show a column of file paths of unpredictable length, in a layout that works from 320 to 2,560 pixels wide, with sortable columns and a sticky header. Decide how paths are fitted. Say which of the four options from this chapter's engineering decision you rejected, and why, and what your design does when the user doubles the text size.

**2.22** ◆◆ A product page has a hero image that must appear as early as possible, forty thumbnails below the fold, and a promotional banner that a marketing system injects after load. Design the markup and loading strategy for all three so that nothing the user can see ever moves. State what each party (the page's author, the image service, the marketing system) must supply for your design to hold, and what happens when one of them does not.

**2.23** ◆◆ Your design system offers a `Card` that should switch from stacked to side-by-side when it has room. Some consumers put it in a grid column, some in a shrink-to-fit popover, and some in a carousel that scrolls horizontally. Choose between a media query on the viewport, a container query, and an intrinsic layout that needs no query at all. Say for which consumers each choice fails, and what you would ask of consumers in the documentation.

### Source exploration

**2.24** In CSS 2.2, section 10.3.3, find the rule for a block whose `width` is `auto` and one of whose margins is `auto`. Then find the corresponding rule for absolutely positioned boxes in section 10.3.7. Why does `margin: auto` centre an absolutely positioned box only when `left`, `right`, and `width` are all set?

**2.25** ◆ In CSS Flexible Box Layout, section 9.7, "Resolving Flexible Lengths," find the step that freezes items. Construct three items for which the loop must run more than once, and trace it by hand. Then read the list of suppression triggers in CSS Scroll Anchoring, and for two of them describe the kind of page that would have broken had anchoring not been suppressed.

## Further Exploration

### Read next

*CSS Box Sizing Module Level 3.* Short for a specification, and the place where min-content, max-content, fit-content, and "definite" are defined in a few pages each. Reading its section on intrinsic sizes after this chapter should feel like reading a summary. If any definition surprises you, that is the place to stop and experiment.

*The RenderingNG articles on the Chrome for Developers site*, in particular the overview of the architecture and the deep dive on LayoutNG. They are the engine team's own account of the constraint-space-in, fragment-out design described in *Inside the Platform*, including the exponential behavior of the engine it replaced. Read them as one engine's design, written by its authors, and notice how closely the data structures follow the specification's vocabulary.

*The web.dev guidance on layout shift*, both the page on optimizing it and the page on debugging it. It is the practical companion to Part Seven: a catalogue of causes, with the attribution techniques we used in the failure story. Read the thresholds with this chapter's 0.08 in mind.

### Read deeper

*CSS 2.2, chapters 9 and 10, "Visual formatting model" and its "details."* The width equation, shrink-to-fit, percentage heights, margin collapsing, and the strut are all here, in the original prose. Much has been added to CSS since, and almost none of this has been replaced. Chapter 10 in particular is a sequence of case analyses that you can check your own model against, one case at a time.

*CSS Flexible Box Layout Module Level 1, section 9, "Flex Layout Algorithm."* The teaching simplification in Part Four is a few steps of this. The full algorithm is worth one careful reading, with a pencil, for the loop that freezes items and for the definition of the automatic minimum in section 4.5, which includes the specification's own explanation of why the default is what it is.

*CSS Fonts Module Level 4 on `font-display`, and Level 5 on `size-adjust` and the metric overrides.* The font-display timeline is defined in a page. The Level 5 text is where you will find the sentence that says `size-adjust` scales the overrides, which is the entire reason for the division in our arithmetic.

### Inspect real systems

*The flexbox inspector in Firefox's developer tools.* Select a flex item and it shows, for that item, the base size, the flexibility applied, the minimum that clamped it, and the final size: the steps of Part Four with real numbers in them. It is the fastest way we know to see an automatic minimum at work on a page you did not write.

*Your own product, cold and slow.* Disable the cache, throttle to a slow 4G profile, turn on the Rendering tab's layout-shift regions, and load the page you know best. Then do it once more with web fonts blocked. You are looking for the things your warm cache has been hiding, and most teams find at least one.

*A font file.* Open a font you ship in a tool that displays its tables, and find the ascent, descent, and line gap. There are usually three sets of them, in different tables, that disagree, and browsers on different platforms have not always chosen the same set. That is the source of text that sits a pixel higher on one operating system than on another.

### Optional rabbit holes

*Unicode Standard Annex 14, the line breaking algorithm.* It explains why a line may break after a hyphen and not after a full stop, and why none of it was designed with hostnames in mind. Skim the table of classes, and then look up the characters in a string that has surprised you.

*CSS 2.2, Appendix E, "Elaborate description of stacking contexts."* Two pages that settle every argument about `z-index` you will ever have. The order in which a stacking context paints its contents is listed step by step, and after reading it, "why is this on top of that" becomes a question with a procedure.

*Paul Irish's list of what forces layout.* A long-maintained catalogue of the properties and methods that require up-to-date layout when read. It is a secondary source and specific to one engine in places, but nothing else conveys so quickly how many innocent-looking calls are questions about layout.
