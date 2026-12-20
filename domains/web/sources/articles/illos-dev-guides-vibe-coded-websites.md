# Why vibe-coded websites look the same, and the fix · Illos.dev

- **Source URL**: https://illos.dev/guides/vibe-coded-websites
- **Domain**: illos.dev

---

## The tells people notice

- Inter, or another plain sans-serif, for everything, headings included.

- A purple or blue gradient on a white page, often across the headline.

- The same rounded cards with soft shadows, three in a row.

- Small icons in tinted squares where a picture of the product should be.

- A hero with a blurred blob, a grid of dots or a stock 3D shape instead of the product.

- Headlines that could sell anything: "Build faster", "Your all-in-one platform".

None of these is wrong on its own. The trouble is that they arrive together, so a visitor has seen your page before reading a word of it. Building an app rather than a site? Vibe coding UI covers the same fixes for its screens.

Anthropic's post on frontend design skills (12 November 2025) names Inter, purple gradients on white and minimal motion as the look a model falls back on. Jason Lemkin at SaaStr adds Lucide icons, rounded corners everywhere and the same card shadows.

## Why agents land on the same look

A model writes the most likely next line. Asked for a landing page with no other direction, the most likely page is close to the average of the pages it learned from. Many builder tools also share the same models and the same Tailwind and shadcn starting points, so the average repeats across thousands of sites.

Anthropic calls this distributional convergence. Banning one default is not enough on its own: in Anthropic's tests, telling Claude to avoid one typeface moved it to the next common one, Space Grotesk. What works is a full set of decisions the agent can follow.

## Six fixes that give a vibe-coded site its own look

- Choose the type yourself: one face for headings and one for text, written into your rules so the agent never picks.

- Use one accent colour, for actions only, and neutrals for everything else. A palette of one is hard to mistake for a default.

- Show the product, not a shape. Swap blobs and stock 3D for screenshots or illustrations of what your product does: the queue , the deploy , the payment .

- Give motion a job. Animate the idea a section explains, when it scrolls into view, instead of fading every block in. More on choosing between an icon, a still and animation .

- Write like a person. Replace "Build faster" with what the product does and for whom, and keep a list of words you never want to read again.

- Put the rules where the agent reads them, in a design file, a CLAUDE.md or a skill, so the tenth page follows the same decisions as the first.

## Illustrations are where most AI-built sites fall short

An agent can lay out a page in seconds, but it cannot invent a matching set of pictures for it. So it reaches for icons in squares, gradients, or nothing at all, and the page reads as generated .

Illustrations that explain your product fix that: a request moving through a queue, a deploy reaching the cloud, a card payment clearing. The hard part is the next one, in the same style, for the section you add next month.

That is what Illos is for: 203 animated illustrations that each explain one idea on a product site, in five styles, and skills that teach your coding agent to make new ones that match. The 87 free illustrations need no account. More on the Illos illustration skill .

```
npx shadcn@latest add https://illos.dev/r/isometric/queue.json
```

## A quick check before you ship

Before changing a font, I would check whether the page says anything specific. Read only the headline and the line below it. Then check what gets your attention and where the main button goes. Those checks catch problems that another colour palette will not fix.

### Read the two lines together

Kestrel is a fictional demo product I made. Its headline is "Ship agent work like production code." The line below it says:

"Kestrel runs your coding agents in sealed sandboxes, keeps what they learn about your repo, and opens a pull request only when the evals pass."

Together, those lines tell me who it is for and what happens to the work. The headline does not have to explain every detail on its own.

For comparison, imagine replacing it with "Build faster. Ship smarter." That is a teaching variant, not an earlier version of the site. It fits the layout, but it could describe a coding tool or a project management app. I would fix those words before adjusting the spacing.

Try the same thing on your own page. Hide everything except the headline and subheading. Can you tell a friend what the product does using just those lines? If you need to invent an explanation, put the missing detail on the page.

### Check where your eye goes

The Kestrel hero has a small pill, a headline, a paragraph and a product preview. I want the headline to lead, then the explanation, then the preview. Giving every part equal weight would make that order harder to follow.

Blur a screenshot and see what still stands out. Repeat it at phone width. A desktop layout can stack into a different reading order on a small screen. This is a rough visual check, not a usability test or proof that visitors read in the order you expect.

### Read the button, then follow it

The real button says "Start a run". It links to "Your first run in two commands" on the same demo page.

"Learn more" would be a vaguer label for that destination. That is another teaching variant, not a fault in the live page. Write the label for the action or destination, then check that the link actually takes you there. On your own site, follow the whole path rather than stopping at the first click.

### Ask your agent for a second read

Give it a desktop screenshot and a phone screenshot. Ask what the product does using only what is visible, what it notices first, and what it expects the main button to do. Compare the answers with what you meant. The agent can misread a page, so keep your own judgment in the loop.

After that, check your fonts, accent colour and illustration style against the rules you chose for the rest of the site. The AI-slop checklist covers that wider consistency review.

Want the whole list? The AI slop design map has 37 defaults like these, each with the fix and a prompt for your coding agent.

## Questions

Anything else? Write to hello@illos.dev .

The look a coding agent produces when nobody gives it direction: the same fonts, purple gradients, rounded cards and general-purpose copy that people now recognise as AI-made at a glance.

No. The tools are fast and the code is often fine. The sameness comes from defaults, and defaults are easy to replace once you decide what your site should look like.

Make a few decisions and write them down for your agent: type, one accent colour, real screenshots or illustrations, and rules for copy. Then check each new page against them.

Yes. A skill is a set of instructions the agent loads when a task needs it, so the same rules apply on every page. Anthropic's frontend design skill covers type, colour, motion and backgrounds; the Illos skills cover illustrations in one style.

No. The headline and subheading can share the work. Make the product clear between them instead of forcing every detail into one line.

It can give you another read. It cannot prove that people understand the page or that the links, forms and next steps work. Check those yourself.
