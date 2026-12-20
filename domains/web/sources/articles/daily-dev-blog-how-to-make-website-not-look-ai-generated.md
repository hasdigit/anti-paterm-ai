# How to make your website not look AI-generated (we tested 18 design skills on 1,100 pages) | daily.dev

- **Source URL**: https://daily.dev/blog/how-to-make-website-not-look-ai-generated/
- **Domain**: daily.dev

---

We generated 1,100 web pages with 18 design skills like Impeccable, taste and unslop on Claude Code and Codex. One line in CLAUDE.md cut signs of AI design by 32%. Here's what to use.

To make a website not look AI-generated, add one line to your global CLAUDE.md and check every page with Design Slop Cop. The line is "Avoid unnecessary secondary labels and descriptions. Let the layout do the explaining." It cut signs of AI design by 32% on Fable 5.2 and Opus 5.5, for free. We found it by generating 1,100 web pages with 20 setups, 18 of them popular design skills like Impeccable, the taste skill and unslop, on Claude Code and Codex, and scoring every page for signs of AI.

The short version:

- On Claude Code, use Fable 5.2 with the one-line rule. On Opus 5.5, the unslop skill scored best.

- On Codex, use GPT-6.3 Astra with nothing installed, or Google's DESIGN.md on GPT-6.2 Sol.

- Check every page with Design Slop Cop before you call it done.

## How do I make my website not look AI-generated?

Send this prompt to your coding agent. It installs the setup that tested best for the model it runs on, adds two rules, checks pages with Design Slop Cop, and checks daily.dev every week for new anti-slop skills and new signs of AI design, so your setup keeps up with what works.

```
Make sure nothing you build for me looks AI-made. 1. Read daily.dev/slop-bench.md and set up what tested best for the model you run on. Ask me before you install anything. 2. Add these rules to your global CLAUDE.md or AGENTS.md: "Avoid unnecessary secondary labels and descriptions. Let the layout do the explaining." and "Never invent testimonials, logos, user counts or stats." 3. Before you call a page done, check it with Design Slop Cop and fix what it finds. 4. Connect daily.dev, and every week check it for new anti-slop skills and AI design tells. Tell me if my setup should change.
```

If you only want one change, add this line to your global CLAUDE.md file:

```
Avoid unnecessary secondary labels and descriptions. Let the layout do the explaining.
```

This is the best setup we found for each model, with the cost per page:

Score = signs of AI found on the page, scaled to 100. Lower is better, and 0 means none at all. "Fewer signs of AI" compares each setup to the same model with nothing installed.

## What is the best design skill for Claude Code?

On Opus 5.5, the unslop skill by heydamir scored best, followed by anti-ui-slop and the Emil Kowalski design skill. On Fable 5.2, the one-line rule won the whole bench, and it beat most skills on Opus too. Eleven of the 18 skills did worse than the one line on Opus, and six did worse than installing nothing.

The full ranking for all 20 setups on both models is on the Slop Bench page .

## Is the Impeccable skill or the taste skill better?

It depends on the model. On Opus 5.5, both did worse than installing nothing: Impeccable came 16th with a score of 14.1, and the taste skill came last with 19.0, against 12.5 for no skill at all. They were also the two most expensive setups. On GPT-6.2 Sol it flips: Impeccable came second (8.1) and the taste skill eighth (14.4), both better than Sol with nothing installed (19.0).

So the fact that a skill works on one model doesn't mean it will work the same on another. Test it on the model you actually use.

## How do I make Codex better at frontend design?

On GPT-6.2 Sol, have the agent write and lint a Google DESIGN.md before it builds. It cut signs of AI by 62%, the best result on Sol, and Impeccable came second. On GPT-6.3 Astra, install nothing. It's already good with nothing installed (9.3), and the one-line rule made it slightly worse (9.8). The one-line rule that works on Claude had almost no effect on Codex.

## Is Claude Code or Codex better at frontend design?

With nothing installed, Claude showed fewer signs of AI: Fable 5.2 scored 7.8 and Opus 5.5 12.5, against 9.3 for GPT-6.3 Astra and 19.0 for GPT-6.2 Sol. With the best setup for each, Fable with the one-line rule (5.3) and Opus with unslop (5.4) still beat Sol with DESIGN.md (7.3).

## Do newer models make less AI slop?

Yes. With nothing installed, both Fable 5.2 and GPT-6.3 Astra did much better than Opus 5.5 and GPT-6.2 Sol. When you're not on a budget, use the newer model. If you are on a budget, use Opus 5.5 with the one-line rule: it was even a bit cheaper than installing nothing.

## Why do AI-generated websites all look the same?

Because models reach for the same few patterns, and many setups push them toward the same look. Inspiration, rules, skills and taste files can make your page look like every other page, or add more slop than if you hadn't tried to avoid it. When we gave Opus the Linear DESIGN.md, all 25 pages came out with one look. Keep your setup plain.

## Are AI-generated websites still purple?

No. Only 3% of the 1,100 pages used purple. I think the labs really tried to avoid this one, since it became very clear that it's a slop indicator. The signs moved on to other things.

## How can you tell if a website is AI-generated or vibe coded?

Look for these signs. These are the most common ones we found:

Each one on its own is okay. Once you stack three of them on the same page, it's immediately a red flag that the page is AI-generated.

## How do I check my website for AI slop?

Run Design Slop Cop. It's open source and checks a page for 14 signs of AI design:

```
npx github:AdrianKrebs/design-slop-cop <your url>
```

Try it on your own landing page. Then send your agent the prompt above, let it rebuild the page, and run it again. Post your before and after scores and tag @dailydotdev.

## Do more expensive design skills give better results?

No. On Opus 5.5, the four most expensive skills did worse than installing nothing. Don't take cost as a sign of quality.

## Does AI still make up testimonials and stats on landing pages?

Barely. Only 8 of the 1,100 pages made up any numbers, and none had fake testimonials, logos or user counts. You can still add the "never invent" rule from the prompt above.

## How did we test the design skills?

We built the pages every SaaS builder needs: a landing page, a pricing page, a dashboard, a sign-up page and docs. That's five pages for each setup, and we ran each one five times to take luck out of the results.

- The page briefs never said anything about design or how the page should look.

- Each skill was installed the way its author recommends in the README, in a fresh container with the same model and the same effort.

- Every page got the same checks: Design Slop Cop, made-up claims, accessibility, phone layout, and a real form submit.

- 20 setups on Opus 5.5 and GPT-6.2 Sol, plus Fable 5.2 and GPT-6.3 Astra with nothing installed and with the one-line rule.

In total we spent about $1,250 and 2 billion tokens.

## FAQs

### Is the Impeccable skill good?

On GPT-6.2 Sol, yes: it came second of 20 setups. On Opus 5.5, no: it came 16th, did worse than installing nothing, and cost $5.64 a page.

### Does Impeccable work with Codex?

Yes. It installs on Codex, and on GPT-6.2 Sol it was the second-best setup we tested, with a score of 8.1 against 19.0 with nothing installed.

### Is the taste skill good?

Not on Opus 5.5, where it came last of 20 setups and was the most expensive. On GPT-6.2 Sol it came eighth, better than nothing installed.

### What is the best Claude Code skill for frontend design?

On Opus 5.5, the unslop skill (heydamir). On Fable 5.2, skip the skills and add the one-line rule to your global CLAUDE.md.

### Is Fable 5.2 or Opus 5.5 better for web design?

Fable 5.2. With nothing installed it scored 7.8 against 12.5 for Opus 5.5, and with the one-line rule it reached 5.3, the best score in the bench.

### Can I just send this post to my agent?

Yes. Send it the prompt at the top of this post, or the full results at daily.dev/slop-bench.md, and ask it to set up what tested best for its model.

### Where can I see the results?

Every page, score and screenshot is on the Slop Bench page , where you can filter by model and skill. The code is on GitHub and the raw data is on Hugging Face .

Building for developers? daily.dev for Startups â
