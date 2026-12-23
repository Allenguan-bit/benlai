+++
date = '2026-07-13T21:17:25-04:00'
draft = false
title = "The Same Formula: From Boltzmann to the Ālaya"
images = ["/images/the-same-formula-cover.jpg"]
+++

# The Same Formula: From Boltzmann to the Ālaya

![](/images/the-same-formula-cover.jpg)

**Why prediction markets, large language models, and a 1,400-year-old Buddhist psychology all run on one equation**

![](/images/the-same-formula-fig1-strata.jpg)

## 0 · 6:40 in the morning

At 6:40 a.m., my phone buzzed.

It was a push from an observer agent I'd written. Its job is dull: every day it scrapes the probabilities off a dozen prediction-market contracts, archives them, compares, and pings me when something moves. That morning it reported three contracts on the Fed's July meeting:

Hold rates steady: 90%. Hike 25bps: 10%. Cut 25bps: 1%.

The three add up to 101% — that extra 1% is the market-maker's spread, a bit of mechanical body heat, nothing unusual. What stopped me was a tag I'd added days earlier: from now on, every probability move came with a number measured in bits.

Bits. The unit of information. My agent no longer said "the price moved a few points." It said: the market's collective belief just updated by this many bits.

I stared at it, and a chain of increasingly absurd questions surfaced —

Who computed this 90%? No analyst, no committee vote — a few thousand strangers, betting against each other, somehow aggregate a number that routinely beats professional forecasters. Why is the unit that measures a shift in market belief the same unit that measures a hard drive? And why does the math under this market look so familiar — familiar like an old acquaintance from another life?

This piece chases those questions. The route surprised me: it runs through a market-maker that lives on-chain, through the gate where a language model emits each word, then straight into an Austrian physicist's 1877 gas equation — and stops, finally, in front of a Buddhist treatise translated into Chinese fourteen centuries ago.

Four stops across physics, finance, AI, and Buddhist philosophy. And the trip holds together because of one thing I still find hard to believe: all four run on the same formula.

Not "spiritually similar" in the loose literary sense. Identical — symbol for symbol, structure for structure.

We start with the easiest stop: understanding the formula itself. You need almost no math — just the ability to split apples.

## 1 · One formula, two faces

Put two scenes side by side.

Scene one. An on-chain prediction market: "Will the Fed hold rates in July?" Current price: 90 cents. That price means the market puts the event at 90% probability. Anyone, anywhere, any second, can trade — and the maker instantly quotes a new price. No one sets it by hand.

Scene two. You type half a sentence into an AI assistant: "The weather today is really…" The next word might be "nice," "cold," or "humid." A split second before it speaks, the model has assigned every candidate word a probability — "nice" 55%, "cold" 20%, "humid" 8%, the rest spread over thousands of others. Then it rolls the dice.

One is pricing world events; the other is choosing the next word. Nothing to do with each other.

And yet, in their final step, they run the same formula. Not similar, not analogous — the identical mathematical expression, symbol for symbol.

### Start by splitting apples

Say you have three candidates, each with a raw "score" — any number at all, including negatives:

A: 3. B: 1. C: −1.

You need to turn these into a legitimate probability: three numbers between 0 and 100%, summing to exactly 100%.

The naïve fix — split by proportion — breaks immediately, because C is negative. You need a sturdier converter, one that (a) handles negatives, (b) gives the top score the lion's share, and (c) sums to one.

The standard answer is two steps.

Step one: raise e to the power of each score. This moves everything into positive territory — e³ ≈ 20, e¹ ≈ 2.7, e⁻¹ ≈ 0.37 — and it amplifies gaps: A and B were 2 apart; after exponentiating, it's 20 vs. 2.7, a sevenfold spread.

Step two: divide by the total. 20 + 2.7 + 0.37 ≈ 23, so A gets 20/23 ≈ 87%, B gets 12%, C gets 1.6%. Naturally positive, naturally summing to one.

![](/images/the-same-formula-fig2-softmax.png)

That two-step converter is Softmax. The name means "soft maximum": like the max function, it hands most of the weight to the top score — but softly, never crushing the rest to zero. The world is uncertain; systems that speak in absolutes are brittle. Softmax leaves room by design.

### Face one: how a prediction market prices

Back to scene one. That "Fed holds" contract has, on the maker's ledger, one number per outcome: the cumulative shares — how much has been bought, in total, on "yes" versus "no," since the market opened. Every real-money trade adds to that number.

The pricing rule (called LMSR — Logarithmic Market Scoring Rule) says: take those cumulative shares as the raw scores, feed them to Softmax, and out comes the price.

More shares → higher price, intuitively enough. But the mechanism is exponential, not proportional — so when belief tilts clearly, the price separates decisively (90 vs. 10) rather than lounging near the middle. And it never pins any side to a hard 0 or 100 — the market keeps a sliver of humility toward every outcome, even the wildest black swan.

The formula has one parameter, b, the liquidity parameter, acting as a divisor: divide all shares by b before Softmax. Large b → a "thick" market where a fresh trade barely moves the price; small b → a "thin" one a single order can shove.

### Face two: how a language model picks a word

Back to scene two. Having read "The weather today is really…," the model's network runs a long computation and outputs one raw score per candidate word — the logit. "Nice" might get 3.2, "cold" 2.1, "banana" −7. Unitless, signed, unbounded — just like the shares on the market ledger.

Final step: feed all logits to Softmax, get the probability distribution over the next word. Then roll the dice.

Same kind of divisor here, called temperature T: divide logits by T first. Low T → gaps amplified, nearly all probability floods to the top score — the model turns decisive, conservative, repetitive. High T → gaps flattened, long-shot words get a seat — the model turns loose, creativity and nonsense both.

Now line the two faces up:

Market pricing: p_i = e^(q_i / b) / Σ e^(q_j / b)

Model choosing: p_i = e^(z_i / T) / Σ e^(z_j / T)

They match term for term: share q is logit z, liquidity b is temperature T. Market depth and sampling temperature are the same knob in the same slot — one governs how hard the market is to convince, the other how readily the model surprises you.

### So what does this mean

It means a sentence you can take literally: every time a prediction market quotes a price, it is "saying the next word." Its "context" is the entire history traders have written with money; its "next word" is a probability verdict on the world. And in reverse, every time a language model emits a token, it runs a miniature market settlement — millions of candidate words bidding, Softmax banging the gavel.

The careful reader should now raise a hand: same formula — couldn't it be coincidence? There are only so many mathematical tools; maybe two fields just wore the same shirt.

Fair challenge. Answering it means digging one layer deeper — to where this formula was born. It's older than prediction markets by a century, older than AI, and it came from a place with no traders and no GPUs: a box of invisible gas molecules, and a man named Boltzmann.

## 2 · Dig deeper: their common ancestor is thermodynamics

The task of this section is to rule out coincidence — by digging into the shared bedrock beneath both formulas.

### A career-changer's déjà vu

A personal note first. My earlier career was in earth science — strata and rocks. My research leaned on thermodynamics: several minerals coexisting in a rock form a recorded equilibrium, and one of my jobs was to run that equilibrium backward — to compute how many kilometers deep, at how many hundred degrees, the rock had formed. The trade calls it geothermobarometry. Plainly: see the result, infer the invisible hands that made it. Partition functions, Boltzmann distributions, free energy — daily tools, like today's keyboard and coffee.

Then I moved into finance, and figured that language was shelved for good.

Until, trying to understand market-making, I read Hanson's 2003 paper and saw the LMSR cost function (the maker's ledger function — whose partial derivative with respect to shares is the pricing formula from the last section):

C(q) = b · ln( Σ e^(q_i / b) )

I stared at it a long time. Not because it was hard — because it was too familiar. This is the logarithm of a partition function. In statistical physics, that quantity has a name: free energy.

A market-maker's ledger and the molecules in a hot cup of coffee, kept in the same book. It felt like hearing someone on a Toronto street call your childhood nickname in your hometown dialect.

And the echo had a second layer. What I do now — read the price the market quotes, infer the beliefs behind it — is the same act as inferring formation temperature from a mineral assemblage: observe the equilibrium, invert for the hidden parameters. Rocks won't tell you where they were born; markets won't tell you what they think. But if you trust that there's law behind the equilibrium, both can be interrogated. The object changed; the direction of inference did not.

### What Boltzmann said in 1877

Rewind 150 years. Boltzmann faced this: a box of gas, billions of molecules, none individually trackable — how do you talk about the system?

His move: stop tracking individuals, ask for the distribution. What's the probability a molecule sits in an energy state E? The law, in modern notation:

p_i ∝ e^(−E_i / kT)

Lower energy → higher probability; temperature T sets how "dictatorial" that tendency is. Low T, the system collapses almost entirely into the ground state — order. High T, the states flatten out — chaos. Sum the exponentials to normalize, and that denominator, Σ e^(−E_i/kT), is the partition function — the master ledger from which every macroscopic property follows.

Notice the shape: a list of unbounded raw quantities (energies), passed through exponentiation and normalization, collapses into a legitimate probability distribution; one parameter (temperature) tunes its sharpness.

Look familiar? It's Softmax. Or, historically: Softmax is the Boltzmann distribution — machine learning just renamed it, and not even fully (an early class of deep models was literally called Boltzmann machines).

### Three timelines, one shape

1877 — Boltzmann, for gas molecules. Raw quantity: energy. Parameter: temperature. Output: probability of each state.

2003 — Robin Hanson designs the LMSR. A problem with nothing to do with gas: build an automated maker that always quotes and can't lose unboundedly. His cost function is b · ln Σ e^(q_i/b) — free energy; differentiate for the price — the Boltzmann distribution. Raw quantity: cumulative shares. Parameter: liquidity. Output: market probability.

2010s — Softmax becomes the standard output layer of deep learning. Raw quantity: logits. Parameter: sampling temperature. Output: probability of the next word.

Three eras, three motives, three kinds of object — molecules, bets, words. One shape.

Not coincidence — because at depth the three problems are one: you have competitors you can't adjudicate one by one (states, outcomes, candidate words), each carrying an unbounded score, and you need to turn those scores into a distribution that sums to one and stays sensitive to differences. It's provable that once you add a few reasonable requirements — e.g. adding a constant to all scores shouldn't change the result — essentially only this family qualifies. Three roads converge not because anyone copied anyone, but because there's only one summit.

### The knob, across four worlds

One parameter, four names:

| Domain | Name of the knob | Turn it down | Turn it up |
|---|---|---|---|
| Statistical mechanics | Temperature T | Frozen in the ground state, order | States flatten, chaos |
| Prediction markets | Liquidity b | Thin market, one order moves price | Thick market, whales make no splash |
| Language models | Sampling temperature T | Decisive, repetitive | Loose, creativity and nonsense alike |
| Yogācāra Buddhism | Depth of *vāsanā* (habit-energy) | Easily turned | Deeply sedimented, karmic inertia |

That fourth row is a teaser — the name from fourteen centuries ago takes the stage in Section 5.

### Free energy: why the maker can't be bankrupted

One more piece, which happens to solve a practical problem. Because the cost function is free energy, it inherits free energy's job in physics: keep the master account of the system's "cost." It's provable that no matter how the market moves or which outcome settles, the maker's total loss is strictly capped at b · ln(n) (n = number of outcomes). A two-outcome market with b = 100 loses at most 100·ln2 ≈ $69, not a cent more.

In physics, free energy caps the work a system can do at constant temperature; in the market, it caps what the maker can lose. Same quantity, same job in both worlds: drawing the boundary of uncertainty.

I did earth science for years, then earned a living in finance, and few moments have made it as clear as this one: the walls between disciplines are built by people. Math doesn't recognize them.

But so far we've only shown the two machines have the same mouth. The deeper question: what about their heart?

## 3 · Not just the output layer — the currency of learning is the same too

Does the process of getting better — a market growing more accurate, a model growing smarter — also share one mechanism? It does, unsettlingly so. What the two machines pay to get more accurate is the same currency.

### First, a ruler: how do you score a prediction?

A forecaster says "70% chance of rain," and it rains. Right or wrong? You can't say — a single outcome can never judge a probability. Judging probabilities needs a scoring rule, and it must make honesty optimal: if the forecaster believes 70%, reporting 70% must yield strictly higher expected score than lying 80% or 60%. Rules with this property are called proper.

Among all proper scoring rules, one sits on the throne: the log score. One line — when an event happens, your score is log(the probability you assigned it). Say 70% and it rains: log(0.7). Say 99% and it doesn't: log(0.01) — an enormous negative, a ruinous penalty.

The depth is in the units: the log score measures information. In base 2, its unit is bits. The higher the probability you gave the truth, the less the truth surprises you — and the log score penalizes exactly that surprise. A perfect predictor is one the world can never startle.

### Machine one: in the market, profit is the score

Hanson buried an exquisite property in the mechanism: a trader's expected profit in an LMSR market equals exactly the improvement in log score from pushing the market's probability toward the true one.

Plainly: the market shows 40%; your research convinces you it's 72%. You buy, pushing the price to 72%. When the event resolves, your expected gain is, mathematically, log-score(72%) − log-score(40%) — how much less "surprised" your prediction is than the market's old one, that's what you earn.

That difference has a formal name in information theory: KL divergence — the "informational distance" between two distributions. So the LMSR profit formula compresses to one line:

Your profit = the ignorance you removed from the market, priced in bits, converted to dollars at the going rate.

And it runs in reverse: push the price from a more-accurate spot to a more-biased one, and your loss equals exactly the misinformation you injected. The market is a machine that bills strictly by information — contributors get paid, noise-makers pay. Which yields a cold, precise definition: a sucker is someone who persistently pays the market a negative information fee.

### Machine two: in the model, loss is the score

Model training: show the model text, hide the next word, have it report a probability for each candidate, then score it against the word that actually appeared. The loss function is cross-entropy — which, unfolded, is just the negative log score. The higher the probability the model gave the true word, the lower the cross-entropy; the more the real world surprises it, the harder the gradient's whip. Training is: step the weights in the direction that raises the log score fastest.

So the two learning loops are perfectly parallel:

Market: traders spot the gap between price and truth → bet to correct it → settle the log-score improvement in dollars.

Model: training spots the gap between output and corpus → gradient corrects it → settles the log-score improvement in parameter updates.

One pays down log loss with dollars, the other with gradients. Different currency, same ledger. The market hires a few thousand wallet-bearing human brains as its optimizer; the model hires backpropagation — but the objective they optimize, written on paper, is the same line.

### Why my agent dropped percentage points

This has an immediately usable corollary — one that rewrote a piece of the code behind that morning push.

My agent's original alert rule was naïve: ping me if a probability moves more than 8 points in 24 hours. The math above showed me it was blind, because the same number of points carries wildly different information at different points on the probability axis:

50% → 54%: 4 points, 0.005 bits. Daily noise; the market is yawning.

95% → 99%: also 4 points, 0.036 bits — eight times the information. It means the market erased four-fifths of the remaining uncertainty: "likely" became "fully priced." Usually a hard fact just landed.

And KL is asymmetric: 99% → 95% is 0.060 bits — larger than the forward move. The collapse of confidence costs more than its construction — perfectly Bayesian: overturning a near-certain belief demands heavier evidence. So I gave the agent a second alert: trigger on bits, not just points. Every move it pushes now carries a bit-count. Same machine, upgraded from recording displacement to measuring cognition.

![](/images/the-same-formula-fig3-kl-asymmetry.jpg)

## 4 · Empirical: an EKG of market belief

Theory done. Here's one real seizure. To see a full one — silence, avalanche, settling — the best specimen is in the public record: a textbook case in prediction-market history.

### A single report moves a market

September 2024, a week before the FOMC. The suspense wasn't whether the Fed would cut — consensus — but by how much: a routine 25bps, or an aggressive 50.

Around Sep 11, "50bps" sat at roughly 15% in prediction markets and rate futures. The mainstream story was calm: the Fed is cautious; the first cut will be 25.

On Sep 12, WSJ reporter Nick Timiraos — widely regarded as the "Fed whisperer" for his track record of front-running Fed moves — wrote that 50 was still seriously on the table. The next day, former NY Fed president Dudley publicly backed a large cut.

Within 48 hours, "50bps" leapt from ~15% to ~50%, then climbed through 55–65% until Sep 18, when the Fed delivered: 50. The market had it right — or rather, had priced the right answer in advance.

### Wiring up the EKG

Measuring the belief updates in bits (figures are approximate reconstructions from public record):

Sep 11→13, 15% → 50%: 0.486 bits.Sep 13→16, 50% → 60%: 0.029 bits. Sep 16→17, 60% → 65%: 0.008 bits. For contrast, a calm-period wobble like 14%→15%: 0.0006 bits.

![](/images/the-same-formula-fig4-fomc-2024.jpg)

Plotted, it's a textbook EKG: a long baseline crawling near zero, then a spike shooting to the sky at Sep 12 — a single day carrying nearly a thousand times the quiet-period information — followed by fast-decaying aftershocks. The shape itself teaches three things.

One: information isn't poured into a market, it's slammed in. The textbook picture is gradual "digestion"; the EKG shows long silence punctuated by avalanche. That 0.486-bit day rewrote nearly half the remaining uncertainty — triggered by one article. It also demonstrates source weight: the same claim, from an anonymous forum, moves nothing; from that reporter's keyboard, half a bit. The market's credit rating of a source is hidden entirely in the KL reading.

Two: points lie, bits don't. 15%→50% is 35 points, 0.486 bits; the same 35 points at 50%→85% carries less KL. Displacement on the scale and displacement in belief are two different rulers — the whole reason for that second alert.

Three: the fast hush after the spike is itself a sign of market health. The 0.486-bit shock decays back to the 0.01 range within days — information priced in, market back to waiting. If the aftershocks didn't fade — probability thrashing back and forth — that would signal a split in how the market reads the news, a different thing worth watching.

### Honest terms

Bounds, as usual. The probability nodes are reconstructed from public reporting and market records, accurate to magnitude and shape, not to the decimal — they demonstrate a method, not archive history. My agent is read-only and trades nothing; prediction-market platforms are restricted in some jurisdictions, including my own (Ontario), and everything here is data research and method discussion. A single case can demonstrate a mechanism, never prove a law — the EKG's real value accrues day by day, and my agent is banking that data every morning. When the next seizure comes, it will be on the scene.

## 5 · The Ālaya: a 1,400-year-old isomorph

By now we hold the full blueprint of one machine: a ledger that never resets, a single collapse of that ledger into a probability, a loop where each new event rewrites the ledger, and a parameter setting how stubborn the whole thing is. Physics calls it the partition function; the market calls it the maker; the model calls it the output layer.

Now something that may make you frown: this machine's structure was described, fourteen centuries ago, in a body of Buddhist thought — Yogācāra, "consciousness-only."

To be clear, I am not arguing "the sutras predicted AI." That genre is everywhere online and mostly stuffs words into ancient mouths, disrespecting both the ancients and the math. My task is stricter, and therefore more interesting: lay Yogācāra's core model beside the math we just derived, match them piece by piece, and mark both where they lock and where they don't. The locks are the discovery; the gaps are the boundary. Both matter.

Seeds — a ledger that never resets. Yogācāra describes eight consciousnesses. The first six are ordinary (seeing, hearing, thinking). The seventh, manas, is the grip that clings to "I." The eighth, ālaya, is the substrate: the "all-seeds consciousness," where every experienced thing settles as a seed — dormant, but never erased. — Now the LMSR ledger: one cumulative-share number per outcome, into which every real-money trade the market has ever seen is permanently added. The share vector is the market's entire history, compressed. It never resets, never forgets; every stale old order still occupies a place in today's price. A model's weights are the same thing wearing another face: every text it trained on sediments as a tiny adjustment. No single weight "stores" a sentence, just as no single seed equals one past event — but the whole store is the sediment of all experience. The treatise calls the ālaya "ever-flowing like a torrent": continuous yet momentarily changing, a river you can call neither still nor interrupted. A continuously-quoted ledger, a continuously-trained weight store — both are that river.

Manifestation — the instant of collapse. Seeds don't ordinarily appear. They need a condition to "manifest," to surface from latency into present experience. The precise counterpart in our machine is the Softmax step: cumulative shares lie inert until someone asks a price — a query arrives, a quote is requested — and in an instant that list is ignited by exponentiation, collapsed by normalization, and surfaces as a present probability field: 90%, 10%, 1%. Seeds are potential; the price is manifestation; a normalization sits between. The model is exactly parallel: weights inert on disk until a prompt (the "condition") calls them up, the output layer collapsing into a distribution. Every answer is a manifestation.

Perfuming — manifestation rewrites the seeds. Yogācāra's subtlest move: this is no one-way street. Manifestation doesn't just result from seeds; it "perfumes" them back — every surfaced experience leaves fresh sediment. Seeds beget manifestation; manifestation perfumes seeds; round and round. The market's counterpart is exact: price (manifestation) draws new traders, whose trades (perfuming) rewrite the shares (seeds), which produce new prices. In the model, output is scored, error becomes gradient, gradient rewrites weights — the training loop is the perfuming loop. Three systems, one closed topology.

![](/images/the-same-formula-fig5-seed-cycle.jpg)

Collective karma — the market knows, but no one knows. The four correspondences above are all about a single mind. Here's the one that made me sit up in the dark. Yogācāra must answer: if all is consciousness-only, each with their own ālaya, why do we see the same world — the same mountain, river, moon? The classical answer is collective karma (共業): beings' similar karma, accumulated beginninglessly, calls forth a shared result; the mountains and rivers are the shared world that collective karma manifests. Each mind projects its own, and the projections overlap and corroborate — hence the "objective" we share.

Now look at any hot on-chain market. Thousands of traders, each a textbook manas: clinging to their own judgment, trusting their own sources, betting their own wallet. No central pricer, no referee. And yet these thousands of clashing private views, aggregated by the maker, emerge as a public probability field — one that, on long-run calibration, routinely outperforms any single professional shop.

The probability of "hold" is 90%. Who knows this 90%?

Not any one trader — each holds a number other than 90%, or they wouldn't trade. Not the maker — it just runs the normalization. Not the platform — it just keeps the books. The market knows, but no single person knows. Cognition hovers above all participants, held up by everyone's clinging, belonging to none of them.

That is the structure of collective-karmic manifestation — except this time it isn't a treatise's speculation but a live system, running on-chain, repricing every second, queryable by API. Private views (individual karma) sediment into a shared share-vector (collective seeds), surfacing as a public price (the shared appearance). And the language model shows the same structure from the other extreme: the market is many minds manifesting one world; the model is one mind manifesting many — one weight store answering millions of prompts, each conversation the same ālaya meeting a different condition. Two machines at the two ends of one structure.

The boundary — where it doesn't fit. The analogy's pull is strong now, strong enough that I have to hit the brake. Three ways it doesn't fit:

First, the equivalence holds at two layers — the normalization (Softmax) and the learning objective (log score) — not across the whole system. The share vector is driven by human belief and money; logits are computed layer by layer by a network. The source of the accumulated quantity differs completely; only the way it collapses into probability and gets corrected is shared.

Second, a Yogācāra seed is not a counter. Seeds are momentary, functional, neither eternal nor annihilated — the treatises spend enormous effort preventing you from reifying them. Shares and weights, by contrast, are concrete, readable numbers. Mistaking a seed for a float is the first error a Yogācārin would correct.

Third, and most fundamental: the ālaya model serves a goal — explaining how clinging arises and how it might be transformed, the soteriology of turning consciousness into wisdom. Markets and models have no such dimension. A maker doesn't lay anything down by seeing through its own mechanism; there is no seat for awakening in this machine. Yogācāra is a map pointing to an exit; our formula merely draws one contour line the same way.

So the conclusion stays modest. Not "the ancients foresaw AI," but: when humans, in utterly different eras and for utterly different purposes, tried to model how experience sediments and how sediment manifests, they arrived at the same structure. Vasubandhu used contemplation and argument; Boltzmann, gas molecules; Hanson, a maker's loss bound; deep learning, gradients. Four roads, one shape.

The shape itself may be worth more than any single road.

## 6 · Three mirrors

Journey's end. Tally what we saw.

One formula, four faces: molecular energy into state-probability (Boltzmann); the sediment of bets into event-price (Hanson); millions of word-scores into the next token (the model); and, in Vasubandhu's treatise, a name written without math — seed meets condition, manifests as world.

One ledger, two currencies. The market pays log-score improvement in dollars; the model pays the same bill in gradients. Learning, in both machines, is one verb.

And the question hanging at the center all along: who knows the 90%? Three fields, three mirrors, each catching one face of it.

Thermodynamics says: probability is the shadow of ignorance. Boltzmann's distribution was never the molecules' "opinion" — molecules have none, they merely move. Probability enters the equation because we can't track billions of them. Hotter means we're more ignorant, the distribution flatter. In this mirror, 90% isn't a property of the world; it's the precise gauge of an observer's limits.

The market says: probability is the trace of cost. On the LMSR ledger, every point was pushed there with real money. Saying "90%" is light; buying the price up to 90% is heavy — it demands you pledge your judgment to the future. This is why market probabilities so often beat expert opinion: not because the crowd is smarter, but because here, every statement has posted a deposit. Free opinions and deposited ones are two different epistemic species.

Yogācāra says: the appearance of a probability field is never apart from the consciousness that holds it. There is no 90% suspended outside all observers. There's a shared appearance projected and overlapped by thousands of betting minds; there's a distribution a weight store manifests in answering. Appearance is not apart from consciousness — and this oldest mirror shows the most radical thing: the "we" the first two mirrors quietly placed outside the system is itself inside it.

The three mirrors don't replace one another. Physics won't speak of "consciousness"; Yogācāra won't hand you an equation; the market only honors settlement. But set them together and the question's outline appears: when we say "the market thinks," "the model thinks," the subject that "thinks" is in no single trader, in no single weight, and nowhere outside the system either. It is the manifesting itself.

Cognition can exist without a cognizer. Or, in older words: there is action, but no actor.

I'm not certain this conclusion is true. I'm certain it deserves more than an essay to pursue — which I've done: I recently finished a novel about a former geologist and a dreaming AI, walking a round trip between the eight consciousnesses and the four wisdoms. It contains not one formula, but what it tries to answer is exactly where this essay stops.

At 6:40 a.m., that push still sits on my phone. 90%, 10%, 1%. A few thousand strangers, with real money, holding those three numbers up together — no one presiding, no one deciding, not one of them aware they took part.

And my agent, one machine, in the unit of information, keeps the books on this unpresided collective act of knowing.

It'll be back tomorrow morning.

This piece is method discussion and philosophical reflection, not investment advice. The prediction-market platforms mentioned are restricted in some jurisdictions, including Ontario; the author's systems are read-only data research and trade nothing.
