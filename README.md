# Fish Audio Reviews: Is $11 a Month Worth It? Plan Prices, the Credit-to-Minute Math, Refund Rules and Voice Quality

Fish Audio's Plus plan costs $11 a month on annual billing ($132 up front) or $15 month to month, and the plan card says its 250,000 credits buy up to 200 minutes of speech. That is roughly 5.5 cents a minute for a voice model that ranks 10th of 97 on Artificial Analysis's blind listener poll. The billing around those credits causes more trouble than the price. The credits-per-minute rate has changed without older reviews catching up, the refund promise printed on the Pro card contradicts the help center, and audio you generate outside an active subscription can never be used commercially. What follows is the verified pricing, the per-minute arithmetic nobody publishes, and the complaints that show up repeatedly on Trustpilot and G2.

> **Quick pick:** if you need narration for videos or a podcast, take Plus on annual billing at $11/month ($132/year) and stop reading the tier list. Pro only makes sense when you need three seats or 1.6 million more credits a month. Developers doing plain text-to-speech should price the API separately, and anyone who read that the S2.1 Pro API is free should know that window closed on November 30, 2026.
>
> 👉 [See Fish Audio's current plans and prices](https://fish.audio/plan/?fpr=updths)

## Every Fish Audio plan, including the one that vanished from the page

Four self-serve tiers are listed plus an Enterprise contact option. Prices below are the regular ones. The 50% launch discount on a first month or first year ended on November 12, 2026, so a Plus annual plan is $132 again rather than the $66 that launch posts still advertise.

| Plan | What you get | Price and billing | Who it suits | Purchase |
| --- | --- | --- | --- | --- |
| **Free** | 8,000 credits/month (about 7 minutes), 500 characters per generation, 3 public voice slots, standard speed, personal use only | $0 | Testing voices before you pay | [ Start on the free tier](https://fish.audio/plan/?fpr=updths) |
| **Plus** | 250,000 credits/month (up to 200 minutes), 15,000 characters per generation, 10 private voice slots, 1 professional slot, Voice Design | $11/month billed yearly ($132/year) or $15 monthly | Solo creators, YouTube narration, short audiobooks | [ See Plus pricing](https://fish.audio/plan/?fpr=updths) |
| **Pro** | 2,000,000 credits/month (up to 1,620 minutes), 3 team seats, 5 professional slots, 30,000 characters per generation, 7-day money-back guarantee on the card | $75/month billed yearly ($900/year) or $100 monthly | Small teams rendering daily | [ See Pro pricing](https://fish.audio/plan/?fpr=updths) |
| **Max** | 25,000,000 credits/month (up to 20,000 minutes), 10 seats, 15 professional slots | Listed at $999/month or $749/month billed yearly ($8,988/year); the card stopped appearing in late October 2026, so confirm it is still sold | Studios with large-scale production | [ Check whether Max is available](https://fish.audio/plan/?fpr=updths) |
| **Enterprise** | Zero data retention, on-premise deployment, SOC 2 compliance | Not published | Buyers with compliance requirements | [ Ask about Enterprise terms](https://fish.audio/plan/?fpr=updths) |

Max deserves a note of its own. A pricing-change tracker logged the Max card disappearing from the visible plan page on October 29, 2026, while the page's structured data still carried the $999 monthly and $8,988 yearly figures. The plan exists in the code and may still be purchasable, but you should not build a production budget around a tier the company has stopped advertising.

## What a minute of audio really costs

The plan card says 200 minutes for Plus. The FAQ on the same page now spells out the conversion: speech is billed at one credit per UTF-8 byte of text, and a minute of English speech runs about 1,250 bytes, so about 1,250 credits per minute. That arithmetic holds across the tiers. 250,000 credits divide into 200 minutes. Pro's 2,000,000 credits give 1,600 minutes against a card claim of 1,620. Max's 25,000,000 land on 20,000.

Published reviews still circulate a different number. KeenVerdict's fact box, updated November 16, 2026, lists "credits per minute: about 600 to 625," which would stretch Plus to more than 400 minutes. That rate matches an older version of Fish Audio's own FAQ. Plan your project from those reviews and you will expect twice the audio you actually receive.

Byte-based billing has a second effect that the marketing never mentions. English runs one byte per character, so roughly 1,250 characters buys a minute. Chinese or Japanese text takes three bytes per character in UTF-8, which means the same credits cover a much shorter script. Numbers, punctuation and bracketed direction tags all add to the byte count too.

| Plan | Price | Minutes included | Cost per minute |
| --- | --- | --- | --- |
| Plus, monthly | $15/month | 200 | $0.075 |
| Plus, annual | $11/month ($132/year) | 200/month | $0.055 |
| Pro, monthly | $100/month | 1,620 | $0.062 |
| Pro, annual | $75/month ($900/year) | 1,620/month | $0.046 |
| Max, monthly | $999/month | 20,000 | $0.050 |
| Max, annual | $749/month ($8,988/year) | 20,000/month | $0.037 |

The API is priced on the same byte unit and often works out cheaper per minute. S2.1 Pro and S2 Pro cost $15 per million UTF-8 bytes, and the developer docs equate a million bytes with about 12 hours of speech, which puts the rate near 2 cents a minute. Drama 3 lists at $50 per million bytes, or roughly 7 cents a minute, with a launch promotion at $10 per million running through December 14, 2026 according to the pricing docs. That promotion is worth checking on the day you buy, because it is the only discount currently live; the plan-level launch offer expired in November.

One Trustpilot reviewer measured about 2,000 credits for 30 seconds of audio, roughly three times the card rate. That fits what the help center says about costs varying by model, and it fits Drama 3 costing more than triple S2.1 Pro on the API. Scripts heavy on direction tags and scripts rendered on the newest model are where monthly budgets drift.

## Refunds, renewals and the seven-day promise

The Pro card advertises a 7-day money-back guarantee. Fish Audio's terms say fees already paid are not refunded except where the agreement expressly provides, and the help center calls all purchases non-refundable, accidental ones included, adding that a processing fee of around 15% may apply when support reviews a case. KeenVerdict lists the 7-day guarantee as a Pro strength, which is how the claim keeps travelling. Trustpilot has a reviewer who subscribed to Pro by accident, opened a ticket and had the refund approved in under three minutes. Another reviewer states that the guarantee applies to annual billing only, not monthly. Treat the card as your strongest argument, keep the purchase receipt, and test on the free tier before you commit to a year.

Renewal terms are stricter than most subscription tools. Credits refill on your billing date and do not roll over. Unused credits lapse when a cancelled or downgraded plan ends. Renewals charge at the then-current non-promotional price, with no prorated refunds. If you buy in November expecting the December invoice to match, it will not.

👉 [Check which Fish Audio plan carries the money-back guarantee](https://fish.audio/plan/?fpr=updths)

## Does it sound human? Benchmarks and hands-on reports

On Artificial Analysis's blind-vote leaderboard, captured October 14, 2026, Drama 3 Preview placed 10th of 97 models with an Elo of 1,243, and S2.1 Pro placed 18th at 1,192. ElevenLabs took first and second with Eleven v4 Turbo and Eleven v4, and Cartesia's Sonic 3.6 was fourth. On the same lab's Pronunciation Robustness test, Drama 3 read 93.2% of hard words, names and codes correctly, the best score in the set, ahead of Eleven v4 at 91.7% and S2.1 Pro at 88.1%.

Fish Audio's own blind test from April 2026 had S2 Pro beating ElevenLabs V3 by 60% to 40% across 581 pairs. The company designed, ran and published that test on its own traffic, so weigh it as vendor data rather than an independent result.

Hands-on accounts are more mixed than the leaderboard suggests. Zapier's Miguel Rebelo chose the tool for its library of 2,000,000+ community voices but found the quality uneven and reported that whether an emotion tag lands depends on the voice you picked. Bitdoze, a YouTube creator who moved over from ElevenLabs, praised clean pronunciation on scripts mixing English and Romanian, then listed three weak points: the web app slows down on long audio, emotion tags take practice, and the voice library varies in quality. Feisworld's Fei Wu said voice cloning setup was faster than any tool she had tried.

G2 shows 4.5 out of 5 across 124 reviews as of November 27, 2026, with titles like "Close enough that I stopped recording every line myself" and "Natural, Affordable Voices, But API Bugs and Occasional Voice Glitches." Trustpilot carries the opposite end: quality that shifts inside the first sentence, cracks and distortion, an app that crashed during downloads and cost one user 6,000 to 7,000 credits, and support demanding Task IDs when the generation history only keeps 40 to 50 items.

Drama 3, launched October 13, 2026 and still labelled Preview, is the feature worth trying if you do audio drama. You write directions in square brackets, such as [whispers sweetly] or [barely holding it together, forcing a smile], drop in a shaky breath or a small laugh, and render multi-speaker dialogue in a single request. The model covers 83 languages, with S2 Pro at 80+. The older S1 model retires on December 31, 2026, after which requests naming it are served by s3-pro and billed at that model's rate.

## Free tier limits and the commercial-use rule

The free plan is capped at 500 characters per generation, 8,000 credits a month and 3 public voice slots, and it is licensed for personal, non-commercial use only. Anything you publish has to credit "Fish Audio" or "fish.audio" in the title or description. That rules out monetized videos, client work and anything you would rather not label.

Paid plans clear you for commercial use, with a boundary that catches people out. Audio produced while a subscription is active stays usable commercially. Audio produced before the subscription started or after it ended is never cleared, so a cancelled plan does not retroactively license your back catalogue, and rendering a month of client work in the week after you cancel leaves you with files you cannot invoice for. Professional voice slots, which cover verified clones with optional commercial release and revenue share, run at 1 on Plus, 5 on Pro and 15 on Max.

## Cloning, consent and your data

Ten seconds of audio is enough to build a clone, and the homepage advertises about 15 seconds for what it calls perfect fidelity. Anyone can upload that clip. Zapier's tester found fans had published clones of TV and video game characters without the actors' consent. TechTimes reported in July 2026 that UK voice actors and their union Equity had complained about unauthorised clones, and that Fish Audio's CEO told TechCrunch removal is automated once a creator proves ownership. Drama 3's weights are published on Hugging Face, reported as a 35-billion-parameter mixture-of-experts model with about 3 billion active parameters per token, free for commercial self-hosting below $500,000 in annual revenue. Once weights are public, a takedown cannot reach a clone running on someone else's machine.

The terms, effective August 18, 2024, let Fish Audio use your content and usage data to train its models. The help center says API customer data is not used for training by default, but requests to the free S2.1 Pro API may be used to improve the model, and zero data retention is an Enterprise feature. If you handle confidential scripts, that combination matters more than any voice quality benchmark.

One more risk sits outside the product. An App Store listing called "Fish Audio: AI Voice Clone tts," sold by an individual developer, charges up to $19.99 a month and is not the official app. Start from fish.audio and follow the link from there.

## When Fish Audio is the wrong purchase

Need identical output at scale with a service-level agreement? Consumer tiers with documented glitches and credit disputes are the wrong place to look, which is what the Enterprise tier exists for.

Need dubbing, sound design or a mature voice suite? ElevenLabs is the stronger product, with a free plan of 10,000 credits a month and commercial licensing plus instant cloning reserved for paid tiers. It also leads the listener-preference arena, so if naturalness for European languages is the deciding factor, compare samples before you pay Fish Audio anything.

Rendering an audiobook you will re-record line by line? The web app slows on long files, emotion tags take practice, and support has been slow to resolve credit disputes.

Generating a handful of clips a month? The free tier covers about seven minutes, and the API has no subscription requirement.

## FAQ

**Can I use Fish Audio output commercially?**
Yes, while a paid plan is active. Audio made before the subscription began or after it lapsed is never licensed for commercial use, including work you publish later.

**How much audio do I need to clone a voice?**
Ten seconds is the documented minimum, the homepage advertises about 15 seconds, and Bitdoze's test produced a working clone from roughly 15 seconds in under two minutes. Cloning a real person without permission breaches the community licence and, in several jurisdictions, the law.

**Is the free S2.1 Pro API still available?**
No. The fair-use window ended November 30, 2026. Reviews published in October and November still describe the API as free, which is now wrong. Drama 3's API launch price of $10 per million UTF-8 bytes is listed as running through December 14, 2026 before returning to $50.

**What happens to the S1 model?**
It retires on December 31, 2026. After that, requests specifying s1 are served by s3-pro and billed at s3-pro rates.

**Will my second year cost the same as the first?**
Only if the list price has not moved. Renewals charge at the then-current non-promotional rate, credits reset monthly without rollover, and there are no prorated refunds on cancellation.

## How to decide

If you publish narrated video or audio a few times a month and want the community voice library, Plus on annual billing at $11/month is the right buy, and the $132 outlay is less than three months of the monthly price difference recovers. If three people share an account or you render more than 200 minutes monthly, Pro's $75/month annual price works out to 4.6 cents a minute, the cheapest per-minute rate outside the Max tier.

Before you check out, confirm two things. First, whether this month's work will exceed 200 minutes, because credits do not carry over and topping up mid-cycle is not an option on the plan itself. Second, whether any of the output will be used commercially, because that determines whether you can ever cancel.

👉 [Compare Fish Audio's plans at current prices](https://fish.audio/plan/?fpr=updths)
