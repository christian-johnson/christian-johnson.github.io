---
layout: post
title: A follow up election forecast postmortem
date: 2026-12-05
description: A follow up to the previous postmortem.
---

A month ago, I did a [quick retrospective](https://christianjohnson.xyz/posts/2026-11-04-election-postmortem/) on how my election forecast model performed in the 2026 midterms.
The answer was, directionally at least, "not too bad".

But although the direction was mostly right, it wasn't really that hard to guess the direction of the midterm results.
More interesting is how the model performed compared to other forecast models, and compared to the prediction markets.
Luckily for me, the New York Times published [exactly such an analysis](https://www.nytimes.com/interactive/2026/11/06/business/polymarket-kalshi-prediction-markets-midterm-elections-accuracy.html) a week or so after the election, plotting the Brier scores of several forecast models over time.

So, all I had to do was take some screenshots of the plots that the Times generated, point Claude at it to extract the curves, and overlay my model on top!
Here's the result:

{{< brier-chart >}}

A couple things jump out.
First: the House forecast was pretty terrible, relatively speaking. At no point was it competitive with the other models out there, or the prediction markets.

Second: on the other hand, the Senate and Governorship forecasts were roughly in line with the other models - and even better than them at some points! But in early October, the scores dropped pretty dramatically. In the Senate, I went from having the best model, to one of the worst (it ended up somewhere in the middle).
We can trace that drop in accuracy to [this commit](https://github.com/christian-johnson/election-forecast/commit/85e103d8411d116f9d874ee4f974f714abc99068) - which I confess Claude wrote without my full understanding.

That commit added an extra source of uncertainty that was fit by the MCMC process. The extra uncertainty applied to all races in a given state; the idea was that if the polls were directionally biased in, say, Texas, we should be able to fit that and remove the bias. Effectively that meant leaning harder on the priors in each state, and less on the polls. In a big wave election like 2026, it turns out the model should have been relying more on the polls, not less.

In the widget above, you can see what the model's accuracy would have been without that additional uncertainty. The Senate model would have been best-in-class, the Governorship model would have been very solid, and the House model... well, let's just say there's still work to do on that one.

The takeaway? I need to do some more serious analysis before I build a 2028 model.
