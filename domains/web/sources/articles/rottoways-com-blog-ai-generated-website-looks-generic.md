# Why do all AI websites look the same? 8 tells and the fix · Rottoways

- **Source URL**: https://rottoways.com/blog/ai-generated-website-looks-generic
- **Domain**: rottoways.com

---

# Why do all AI websites look the same? 8 tells and the fix

Sites built with Claude, Lovable, Cursor and v0 share the same 8 design patterns, from the purple gradient to Inter 700. Why it happens, and the fix for each.

## TL;DR

- Paste the Design System Pack into Lovable, Cursor, or Claude Code and the slop patterns disappear in about 30 minutes. Your copy stays verbatim.

- AI-generated websites all look the same because every AI was trained on the same design corpus: shadcn, Tailwind docs, top Vercel templates, 2022–2024 YC marketing pages.

- There are eight patterns that repeat with near-perfect consistency: purple-blue gradient hero, three-card feature grid, Inter weight 700, centered everything, gradient "Most popular" pill, Lucide checks in tinted circles, DiceBear avatar fallbacks, five-star testimonial rows.

- Each pattern has a one-line fix. The fix is at the design-system level, not the prompt level.

## You've seen this exact post before

There's a kind of post that shows up in r/lovable and r/vibecoding every week, and it always sounds the same:

> My finance app logic is solid but it still looks like AI slop. It still has that unmistakable "Claude built this" look. You know the one. Purple gradients, Inter font, predictable card layouts.

My finance app logic is solid but it still looks like AI slop. It still has that unmistakable "Claude built this" look. You know the one. Purple gradients, Inter font, predictable card layouts.

If you searched "AI generated website" or "why do all AI websites look the same" or "ai website purple" and landed here, you already know the look. You probably built one. You shipped a real product, the logic works, users are using it, and the landing page looks like the same landing page you've seen a hundred times this year. You can't put your finger on what's wrong, except that it's wrong.

You're not imagining it. AI-generated websites all look like each other. The convergence is not random — it's the predictable output of a small set of LLM behaviors trained on a small set of design corpora. There are eight patterns that show up with near-perfect consistency, and each has a specific design move that breaks it. The rest of this post walks through all eight.

## Why it happens

LLMs don't have taste. They have training data. When you ask Claude, Lovable, Cursor, v0, or Bolt to build a landing page, the model isn't drawing on a sense of what looks good. It's drawing on the corpus it learned design from, and that corpus is shockingly narrow.

The corpus is roughly: Tailwind documentation examples, shadcn/ui component libraries, the top 200 templates on Vercel, the public landing pages of YC-backed startups from 2022 to 2024, and a long tail of design systems that all reference the same canonical patterns. When you train a model on those examples and ask it to produce a landing page, you don't get variety. You get the average of the input.

A Reddit poster put it as well as anyone has:

> Every AI model seems to converge on the same aggressively-mediocre design when asked.

Every AI model seems to converge on the same aggressively-mediocre design when asked.

"Aggressively-mediocre" is exact. The output isn't bad in the sense of being broken or unusable. It's bad in the sense of being indistinguishable . It's the design equivalent of stock photography. Technically competent, instantly forgettable, and the moment you see it you know what made it.

The pattern is reinforced by the way models get trained. Human evaluators rate "safe" higher than "interesting." A purple gradient hero gets approved. An asymmetric layout with a single accent color gets flagged as confusing or off-brand. After thousands of feedback rounds the model learns to optimize for safety, which is a synonym for "looks like the median landing page." The median landing page in 2024 has a purple gradient, three feature cards, Inter weight 700, and centered everything.

This is why switching tools doesn't help. Lovable, Cursor, Claude Code, v0, and Bolt all produce variations of the same patterns because they all learned design from variations of the same training corpus. You can change the prompt, change the model, change the platform, and you'll get a different shade of the same page.

The fix is not at the prompt level. The fix is at the design-system level. You need to give the model a different corpus, or constraints that force it off the median. Every pattern below has the same fix shape: identify the default behavior, give the LLM an explicit constraint that breaks it, verify the output.

## A quick word about the color

Before we get to the eight patterns: if people can name one symptom of an AI-built site, it's usually the purple . It's the tell that shows up in screenshots and jokes about vibe-coded sites.

Purple is the training-corpus fingerprint. Stripe normalized the violet-to-indigo gradient in 2021. Vercel adopted it. Linear used it for pricing badges. shadcn's default theme ships a violet accent. Tailwind's documentation examples lean on it. The corpus is drenched in it, so the model outputs it.

Purple isn't inherently bad. It's that this exact purple — the one between #7c3aed and #4f46e5 , usually in a gradient — is the uniform of 2024 landing pages. The moment a reader sees it, they know what made the page. Any other color instantly reads as intentional.

## The eight patterns

Listed roughly in order of visibility. Number one is obvious from a screenshot. Number eight is subtle, but once you see it you can't unsee it.

### 1. Purple-blue gradient hero

```
<section class="bg-gradient-to-br from-violet-600 via-purple-600 to-indigo-700">
```

The hero gets a multi-stop gradient that fades violet to indigo via purple. The text on top is white and centered. The button is also gradient. Training corpus is full of it; Stripe normalized it in 2021 and every template repo carries it forward.

Fix: solid bg-zinc-950 with a single radial accent in one corner using radial-gradient(circle at top right, rgba(255,100,80,0.08), transparent 60%) . Atmospheric, not decorative. Or noise texture at 4–6% opacity. Anything except a multi-stop gradient. The hero should feel atmospheric, not decorative.

### 2. Three-card feature grid

```
<div className="grid grid-cols-1 md:grid-cols-3 gap-6"> {features.map(f => <Card icon={f.icon} title={f.title} body={f.body} />)} </div>
```

Three cards, equal width, identical structure: icon, heading, paragraph, sometimes a "Learn more" link. The LLM defaults to this because it's the lowest-risk way to express "we have features."

Fix: asymmetric layout. Primary feature at 60% width with a screenshot, two secondary features at 40% sharing a column. Or vertical stack with alternating image sides. Or one hero feature with a tabbed interface for the rest. Anything except grid-cols-3 gap-6 .

### 3. Inter at weight 700 for display

```
font-family: 'Inter', sans-serif; font-weight: 700; letter-spacing: -0.02em;
```

Display headlines are Inter weight 700 with tight tracking. Every shadcn template ships with it. Every AI-built site adopts it.

Fix: Inter weight 500 (or even 400) at larger sizes. Let the size do the work, not the weight. Or replace Inter entirely with Geist (free, similar geometry, more presence) or pair Inter 500 with a serif accent like Fraunces. Weight 500 at 64px reads "considered." Weight 700 reads "trying."

### 4. Centered everything

```
<p class="text-center max-w-2xl mx-auto">
```

Centered hero text. Centered subhead. Centered button. Centered feature heading. Centered testimonial. The whole page reads top to bottom, dead center, no asymmetry anywhere.

Center alignment is the LLM's safest bet. It works at every screen size. It doesn't require thinking about visual hierarchy.

Fix: left-align almost all body text. Reserve center alignment for true hero moments, and even then consider a left-aligned hero with a generous right margin. Asymmetry is what makes a page feel composed instead of templated.

### 5. Gradient "Most popular" pricing pill

```
<Badge className="bg-gradient-to-r from-purple-500 to-pink-500"> Most popular </Badge>
```

In the pricing section, the middle plan has a small pill above it. The pill has a gradient, usually purple to pink. The card itself has a gradient border. The reader is told twice which plan to pick.

This is the most visible single tell because pricing sections are short and the badge is impossible to miss.

Fix: drop the pill. Bold the recommended plan name. Slight extra vertical padding on the card. The reader gets the signal without the gradient screaming it.

### 6. Lucide check icons in tinted circles

```
<div className="rounded-full bg-emerald-500/10 p-1"> <Check className="text-emerald-500" /> </div>
```

Every feature list, every pricing table, every "what's included" section uses Lucide check icons inside soft tinted circles. shadcn shipped this exact pattern in its Pricing example, and every model learned it.

Fix: swap for a simple monochrome dash or arrow without the circle. Or use the check naked at 14px in the body color. Or skip the icon entirely and rely on alignment. The tinted circle is the tell.

### 7. DiceBear avatar fallbacks

```
<img src={`https://api.dicebear.com/7.x/avataaars/svg?seed=${name}`} />
```

When the AI can't figure out what testimonial photos to use, it falls back to DiceBear avatars. They're geometric, slightly cartoonish, and instantly recognizable as "the AI couldn't find a photo so it generated one."

Fix: if you don't have real photos, use initials in a colored circle:

```
<div className="rounded-full bg-zinc-800 text-zinc-100 w-10 h-10 grid place-items-center font-medium"> JM </div>
```

It looks intentional. DiceBear looks like a placeholder you forgot to replace. If you don't have real users yet, remove the testimonials section entirely — an empty space reads better than a fake one.

### 8. Five-star rating rows on testimonials

```
<div className="flex gap-1"> {[1,2,3,4,5].map(i => ( <Star key={i} className="fill-amber-400 stroke-amber-400 w-4 h-4" /> ))} </div>
```

Every testimonial card has a row of five amber stars above the quote. They're always five out of five. They're always amber. They're never connected to a real review.

Fix: drop the stars. A testimonial is a quote with attribution. The stars add nothing except visual noise and the appearance of having been generated. If you genuinely have ratings, link to where the rating came from (G2, Capterra, App Store, Product Hunt). Otherwise the stars are theater.

## The actual fix in six rules

The patterns above collapse into six constraints you can drop into any AI coding tool's system prompt. This is roughly the shape of what a real design system does. Follow these and you eliminate roughly 60 percent of the convergence problem with no other changes.

- One typeface for display, one for body. Display weight 500 maximum. Body weight 400. Not Inter 700.

- Three accent colors, three appearances each. Nine total accent moments on the page. Anything more turns the page into a slot machine.

- No multi-stop gradients. Solid colors with single radial accents only. Especially no violet-to-indigo.

- No three-card grids. Asymmetric layouts with one primary and two-or-more secondary elements.

- Vertical section padding 160px minimum. Most AI sites use 64–96px. Triple it. Whitespace is what makes a page feel like a real product instead of a template.

- Buttons are white on dark or dark on white. No gradient buttons. No icon-with-arrow buttons. The button is a button, not an event.

The remaining 40 percent is the long tail: spacing rhythm, animation timing, copy hierarchy, image treatment. That's the part where a real design system earns its money.

## Why prompts don't fix this

The mistake people make is trying to fix this at the prompt level alone. "Don't use a purple gradient" works once. The next time you ask for a section, the model defaults again, because the underlying corpus didn't change. Prompt-level fixes are a Ouija board — you spell out one word and the model goes back to averaging.

This applies regardless of which AI tool you use. Lovable, Cursor, Claude Code, v0, Bolt, Replit, Base44 — the pattern is the model's relationship to its training corpus, not the tool's interface. Switch tools, you keep the same patterns. Switch design systems, the patterns disappear in every tool simultaneously.

That's why the fix lives at the design-system level. You give the LLM a constrained vocabulary it can't escape from: a specific font, a specific color budget, specific layout primitives, specific typography rules. The model can still produce variation within those constraints, but the variation sits on top of a foundation that doesn't look like the corpus average.

## Questions people ask

### Why do all Claude websites look the same?

Claude (in Claude Code, Claude.ai artifacts or Claude Design) learned web design from the same narrow corpus as every other model: Tailwind examples, shadcn/ui and popular startup templates. With no design system in context, it falls back to that average: violet accent, Inter, centered hero, three cards. Give it a tokens file and component rules up front and the output changes. There's a Claude Code-specific walkthrough here .

### Why are AI-generated websites always purple?

shadcn/ui's popular themes, Tailwind's documentation and a few years of startup landing pages all lean on violet and indigo. The model reproduces the most common accent it saw. Name your own palette (two or three colors, with hex values) and say that violet and indigo gradients are not allowed.

### Does a better prompt fix it?

For one section, sometimes. Over a whole site, no: the model drifts back to its defaults as the conversation gets longer. Rules that live in a file the tool reads every time (a design system, CLAUDE.md , Cursor rules, Lovable knowledge) hold up far better than a single prompt.

### How can I tell if my site looks AI-generated?

Run the eight patterns above as a checklist. Three or more on one page and most visitors will clock it. There's a scored self-check version here .

## Pack

Or paste a working pack into Lovable, Cursor, or Claude Code and skip the manual work. The Design System Pack ships with a renovate prompt that fixes all eight patterns in about 30 minutes, while preserving every word of your copy. The pack is the design system; the renovate prompt is the constraint set that keeps the model on it.

- If you're starting fresh, the pack includes a new-project prompt.

- If you have an existing site you don't want to lose copy on, see the renovation workflow for Lovable sites — same mechanism, specific to redesign without rewrite.

- Works in Lovable, Bolt, v0, Cursor, and Claude Code. Per-platform variants included.

$19 one-time. Unlimited projects, including paid client work. 14-day refund, no questions.

If you'd rather build your own, the six rules above are a real start — and the 12 vibecoding tips post covers the copy, performance and testimonial side that the pack doesn't touch.
