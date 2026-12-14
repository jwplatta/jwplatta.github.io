---
layout: post
title: Conditioning 0DTE Trading Strategies
date: 2026-12-13 14:18 -0600
math: true
categories: [quantitative-finance]
tags: [options, volatility]
img_path: /assets/img/posts/
published: true
---
Vilkov (2026) explores zero-days-to-expiration (0DTE) options structures on the SPX. Vilkov finds that these 0DTE option structures do not inherently offer meaningful reward relative to risk after accounting for market frictions. These 0DTE structures provide a relatively small market variance risk premium relative to the possibility of large losses. On the other hand, Vilkov also finds that some structures do offer meaningful edge after conditioning.

The Vilkov study ranges over straddles, strangles, iron butterflies and condors, bull call and bear put spreads, call and put ratio spreads, and risk reversals. The experiments use SPX weekly (root SPXW) options from September 2016 to February 2026 with 30 minute option bars from CBOE including NBBO quotes and sizes, OHLC prices, and trade volume. For underlying prices, one minute bars from ThetaData are used for SPX and VIX data. My dataset is substantially smaller. I use 1 minute option samples from Schwab from January 2026 to November 2026 and one minute bars for SPX and VIX for the same period (only 206 trading days). I reserved the period October to November 2026 as a set of testing samples.

My experiments follow loosely modified versions of the three main steps in Vilkov's experiments. The first step is establishing baseline results for each of the unconditional strategies. I explore a more limited set of strategies than Vilkov focusing on risk defined strategies including put and call spreads, and iron condors and butterflies. Also, unlike Vilkov, I enter each spread choosing strikes based on predefined deltas (see the experiment [README](https://github.com/jwplatta/research/tree/main/experiments/quant/0dte-trading-rules#strategy-definitions) for complete strategy definitions). For the unconditional step, all strategies are entered by 9:30 CT and held until expiration at close 15:00 CT. My entry is 30 minutes later than Vilkov's.

Each strategy's gross profit and loss $PNL_t$ on day $t$ is calculated as a fraction of the spot $S_t$ at entry:

$$
\text{PNL}_t = \frac{1}{S_t} \sum_{l} q_l \cdot (\text{intrinsic}_{l,t} - \text{mid}_l)
$$

I sum over each leg $l$ in the strategy where the sign $q_l$ leg is $+1$ if long and $- 1$ if short. The $\text{intrinsic}_l$ of each leg is the settlement value of leg. Its value at expiry is either $\max(0, S_T - K_l)$ for a call or $\max(0, K_l - S_T)$ for a put where $S_T$ is the SPX at settlement and $K_l$ is the leg strike price:

$$
\text{intrinsic}_{l,t} =
\begin{cases}
\max(0, S_T - K_l) & \text{if call} \\
\max(0, K_l - S_T) & \text{if put}
\end{cases}
$$

The mid price of leg $l$ at entry, $\text{mid}_l$, is the price you paid or received to open the position. So $\text{intrinsic}_l - \text{mid}_l$ is the raw profit on one leg, i.e what it settled for minus what you paid for it. I divide by $S_t$ so that all results scale to a fraction of spot making results comparable across days with different index levels. Reported results multiply this fraction by 100 and deduct commissions of $1.25 per leg. Also, bid-ask execution costs and slippage are excluded.

The second step is to build a model to decide whether and how to trade a strategy. Vilkov considers three different prediction-to-position designs from features ranging over implied variables for volatility and skew, lagged realized SPX moments, and lagged strategy PNL terms:
1. Return regression that regresses the strategy's returns on the features to predict the magnitude and direction of its same-day entry-to-expiration PNL.
2. Logistic regressor that predicts the probability of profit with a hard threshold, $+1$ or $-1$.
3. Logistic regressor that predicts the probability of profit with a soft mapping to scale the position based on its predicted probability.

Vilkov finds that the hard threshold works best. So I chose to train a logistic regressor to predict the probability $\Pr(PNL > 0)$ and then trade when $p_t > 0.5$:

$$
p_t = \frac{1}{1 + e^{-(\alpha + \boldsymbol{\beta}^\top \mathbf{X}_t)}} \ \text{ trade if } p_t > 0.5
$$

where $\mathbf{X}_t$ is a vector of feature values on day $t$, $\boldsymbol{\beta}$ are the fitted coefficients, and $p_t$ is the model's estimated probability that the given strategy makes money that day. See the experiment [README](https://github.com/jwplatta/research/tree/main/experiments/quant/0dte-trading-rules#features) for the complete list of features and their definitions.

Vilkov regresses the daily net PNL, $PNL_t^{net}$, on multiple panels of lagged features $X_{k,t}$ using OLS to find how well each features explains the PNL. I perform one regression per strategy for each panel. The features are first standardized in order compare coefficients across features. Also, to account for serial correlation, I cluster standard errors with monthly clusters, i.e. treating all daily observations within a month as a single cluster when computing standard errors:

$$
PNL_t^{net} = \alpha + \sum_k \beta_k X_{k,t} + \epsilon_t
$$

Here $k$ indexes over the features in the panels, $\beta_k$ is the features' coefficients, $\epsilon_t$ are the residuals, and $\alpha$ is the average PNL not explained by the feature set. The first panel uses only the lagged SPX realized variance $SPX_{lrv}$ and then progressively adds features in order to isolate feature contribution. Also following Vilkov, to account for an inflated false positive rate from running 64 hypothesis tests, I use the Benjamini-Hochberg (BH) correction to control the false discovery rate (FDR) at $q < 0.10$.

Below is a selected summary of t-statistics for the final panel of features. Only features with at least one significant result are shown. Since I have approximately 168 days for the regression, the standard errors of my experiments are much wider and only the strongest effects survive. Significance is indicated by `*` for $p<0.10$, `**` for $p<0.05$, and `***` for $p<0.01$. The BH column indicates whether the result survives FDR correction at $q<0.10$ across all 4 strategies times $1 + 2 + 3 + 10$ coefficients across the four panels to get 64 tests.

| Feature      | put_spread | call_spread | iron_bfly | iron_cond | BH robust                        |
| ------------ | ---------- | ----------- | --------- | --------- | -------------------------------- |
| SPX_lrv      | -2.59***   | +1.25       | +0.78     | +0.15     | put_spread only                  |
| SPX_lrv_skew | -2.62***   | -0.20       | +3.43***  | +2.57**   | put_spread, iron_bfly, iron_cond |
| gex_mkt      | -1.64      | +2.14**     | -1.11     | -2.12**   | none                             |
| liq_T        | -0.59      | -0.25       | +2.04**   | +1.74*    | none                             |
| flow_R       | +1.38      | -2.14**     | -1.19     | -0.29     | none                             |

SPX lagged realized variance skew (SPX_lrv_skew) is the only robust signal that survives BH correction for 3 of 4 strategies with the expected signs. The put spread loads negatively, i.e. when the prior session has positive realized skewness, then put spread tends to lose the next day. One possible explanation for this is bullish momentum. On the other hand, iron condors and butterflies load slightly positively. This makes sense since these structures benefit from smooth upward drift and lower volatility trending conditions enable safe harvest of premium. These results are consistent with Vilkov's finding that realized skewness dominates realized variance. As for the other features, the lagged realized variance (SPX_lrv) survives BH for put spread only. The rest don't survive BH despite showing significance for some of the strategies. These results are interesting, but not robust at 170 days and likely noise at this sample size.

The last step is to use the classifier to condition the strategies. Vilkov uses both a rolling and expanding window (252 days) walk-forward procedure so that each model never sees future data. Over the training period I follow Vilkov's expanding window walk-forward procedure, but, given the smaller data set, only use an expanding window with a minimum of 60 observations. For the test set I don't apply a true walk-forward. The classifier sees only the full training period before being applied to the test period. The put and call spread strategies use the classifier to decide whether to go long or short the spread, and the iron flies and condors use the classifier to decide whether to short or not trade.

Vilkov finds the unconditional strategies are only marginally profitable even before costs and that conditioning generally improves these strategies. My results are somewhat different. I find that all the structures except for the call spread had positive sharpe ratios after costs over the training period. However, the classifier flips the call spread's sharpe positive over the test period. Unconditional call spread has a 40% win rate, but its wins are overpowered by larger losses. The classifier avoids many of these losses by shorting the call spread about 80% of the time. The put spread's results are also interesting. Although sharpe ratio changes modestly between the unconditional and conditional variants over the train period, the win rate and drawdowns characteristics improve. The win rate goes from 44% to 59%, the max drawdown (relative to spot) goes from -1.24 to -0.7, and the duration drops from 30 days to 20 days. The iron butterfly also sees considerable improvements in its drawdown characteristics with the classifier. The drawdown duration drops from 83 days to 21 days. Finally, the iron condor is the most stable strategy across the unconditional and conditional variants. The unconditional variant is already a winner on most days. In fact, the classifier hurts its drawdown characteristics.

| Train (Jan-Sept 2026) | SR    | n   | win rate | max DD | max DD dur | Long % |
| --------------------- | ----- | --- | -------- | ------ | ---------- | ------ |
| **Unconditional**     |       |     |          |        |            |        |
| call_spread           | -1.37 | 108 | 0.40     | -2.03  | 79         | 1.0    |
| put_spread            | +1.62 | 108 | 0.44     | -1.24  | 30         | 1.0    |
| iron_condor           | +1.36 | 108 | 0.69     | -1.17  | 34         | -      |
| iron_butterfly        | +0.45 | 108 | 0.58     | -2.03  | 83         | -      |
| **Conditional**       |       |     |          |        |            |        |
| call_spread           | +0.57 | 108 | 0.55     | -1.68  | 78         | 0.17   |
| put_spread            | +1.55 | 108 | 0.59     | -0.70  | 20         | 0.32   |
| iron_condor           | +1.53 | 96  | 0.69     | -1.37  | 52         | -      |
| iron_butterfly        | +0.86 | 66  | 0.62     | -1.24  | 21         | -      |

The test results are more mixed which is expected given the short period. Again there's a steep improvement for the call spread flipping from a Sharpe of -2.96 to the largest Sharpe of 3.46 when conditioned. It achieves this by turning most long call spreads into shorts. Interestingly, the classifier has no effect on the iron condors and butterflies. Although a few trades are filtered out, the Sharpe ratios of these structures remains unchanged when conditioned.

| Test (Oct-Nov 2026) | SR    | n   | win rate | max DD | max DD dur | Long % |
| ------------------- | ----- | --- | -------- | ------ | ---------- | ------ |
| **Unconditional**   |       |     |          |        |            |        |
| call_spread         | -2.96 | 38  | 0.31     | -2.42  | 30         | 1.0    |
| put_spread          | +2.80 | 38  | 0.39     | -0.81  | 12         | 1.0    |
| iron_condor         | +1.70 | 38  | 0.66     | -0.60  | 11         | -      |
| iron_butterfly      | -1.31 | 38  | 0.41     | -0.90  | 11         | -      |
| **Conditional**     |       |     |          |        |            |        |
| call_spread         | +3.46 | 36  | 0.72     | -1.07  | 4          | 0.14   |
| put_spread          | +2.25 | 36  | 0.56     | -1.02  | 19         | 0.5    |
| iron_condor         | +1.70 | 32  | 0.66     | -0.60  | 11         | -      |
| iron_butterfly      | -1.31 | 17  | 0.41     | -0.90  | 11         | -      |

I also combine all four strategies into an equal-weight basket by averaging their daily spot-normalized PNL where skipped trades contribute zero. The train basket's Sharpe exceeds each individual conditional strategy's and the max drawdown improves considerably over 3 of the strategies. These improved metrics come at the cost of a lower win rate and longer drawdowns. The test basket shows a similar result. Its sharpe also exceeds all the individual strategy's except the call spread. Also, its max drawdown beats all individual strategies. Combining the strategies appears to be having the expected benefit of diversification.

| Equal Weight Baskets | Days | SR    | Win rate | Max DD | Max DD dur |
| -------------------- | ---- | ----- | -------- | ------ | ---------- |
| Train                | 108  | +1.87 | 0.56     | -0.74  | 56         |
| Test                 | 36   | +2.84 | 0.64     | -0.50  | 12         |

This reproduction provides uneven evidence that conditional strategy selection is improving these trades structures. The call spread received the largest improvement from conditioning. However, improvements to put spreads, iron condors and butterflies are less consistent. Moreover, the equal-weight basket improves the Sharpe and max drawdown characteristics of any individual strategy. However, the results need further evidence given the small sample size of the experiments.

This [notebook](https://github.com/jwplatta/research/blob/main/notebooks/shared/0dte-trading-rules.ipynb) contains the experiments on the unconditional and conditional strategies on training set as well as the feature regressions. The datasets used are not included because Schwab's data licensing terms restrict redistribution.

## Works Cited

- Vilkov, G. (2026). 0DTE trading rules Working [paper](https://doi.org/10.2139/ssrn.4641356).