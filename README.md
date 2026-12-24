# Quantitative Trade · Research notebooks

**Can a rule that switches between trend and reversal improve performance after costs?** Start with [the hand calculation](notebooks/01_Mean_Reversion.ipynb) or jump to [the historical comparison](notebooks/09_Walk_Forward.ipynb) and [its uncertainty](notebooks/10_Statistical_Risk.ipynb).

Each notebook contains its own data preparation, step-by-step mathematics, Python, saved tables and figures, interpretation, checks, references and an experiment to try. All ten run independently. For the original derivation, see the [illustrated PDF](docs/Mean_Reversion.pdf) and [LaTeX source](docs/Mean_Reversion.tex).

| Study | Research task | Colab |
| --- | --- | --- |
| [01 · Mean reversion and half-life](notebooks/01_Mean_Reversion.ipynb) | Fit the spread regression by hand and measure its failure after a change in equilibrium. | [Run](https://colab.research.google.com/github/unbu-man/Quantitative-Trade/blob/main/notebooks/01_Mean_Reversion.ipynb) |
| [02 · Stationarity, ADF and cointegration](notebooks/02_Stationarity_ADF.ipynb) | Rebuild the ADF statistic, compare KPSS and study an artificial pair with a common trend. | [Run](https://colab.research.google.com/github/unbu-man/Quantitative-Trade/blob/main/notebooks/02_Stationarity_ADF.ipynb) |
| [03 · Kaufman’s efficiency ratio](notebooks/03_Efficiency_Ratio.ipynb) | Distinguish a slow grind from a volatile range and evaluate continuation. | [Run](https://colab.research.google.com/github/unbu-man/Quantitative-Trade/blob/main/notebooks/03_Efficiency_Ratio.ipynb) |
| [04 · Hurst exponent](notebooks/04_Hurst_Exponent.ipynb) | Estimate multiscale persistence against simulated random walks. | [Run](https://colab.research.google.com/github/unbu-man/Quantitative-Trade/blob/main/notebooks/04_Hurst_Exponent.ipynb) |
| [05 · GARCH volatility](notebooks/05_GARCH_Volatility.ipynb) | Estimate a Gaussian GARCH(1,1) model and compare variance forecasts. | [Run](https://colab.research.google.com/github/unbu-man/Quantitative-Trade/blob/main/notebooks/05_GARCH_Volatility.ipynb) |
| [06 · Hidden Markov models](notebooks/06_Hidden_Markov_Model.ipynb) | Train a two-state model with EM and filter regime probabilities in time order. | [Run](https://colab.research.google.com/github/unbu-man/Quantitative-Trade/blob/main/notebooks/06_Hidden_Markov_Model.ipynb) |
| [07 · Kalman filter](notebooks/07_Kalman_Filter.ipynb) | Track a hidden level and measure noise versus adjustment speed. | [Run](https://colab.research.google.com/github/unbu-man/Quantitative-Trade/blob/main/notebooks/07_Kalman_Filter.ipynb) |
| [08 · Wasserstein distance](notebooks/08_Wasserstein_Shifts.ipynb) | Measure changes in distributions and investigate a large shift in 2008. | [Run](https://colab.research.google.com/github/unbu-man/Quantitative-Trade/blob/main/notebooks/08_Wasserstein_Shifts.ipynb) |
| [09 · Walk-forward validation](notebooks/09_Walk_Forward.ipynb) | Compare four policies after costs and break down results by market condition. | [Run](https://colab.research.google.com/github/unbu-man/Quantitative-Trade/blob/main/notebooks/09_Walk_Forward.ipynb) |
| [10 · Statistical significance and risk](notebooks/10_Statistical_Risk.ipynb) | Analyze trades, drawdown, expected shortfall and paired bootstrap tests. | [Run](https://colab.research.google.com/github/unbu-man/Quantitative-Trade/blob/main/notebooks/10_Statistical_Risk.ipynb) |

## Run the notebooks

In Colab, choose **Run** in the table, then **Runtime → Run all**. To preserve edits, save a personal copy. For local JupyterLab, run these commands from the repository root on macOS or Linux with Python 3.12.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab numpy==2.3.5 pandas==2.2.3 scipy==1.17.0 matplotlib==3.10.8 statsmodels==0.15.0 arch==8.0.0
python -m jupyter lab notebooks
```

The saved outputs were produced in separate Python 3.12 IPython processes using the numerical package versions above. The first cell installs arch if absent. Network access is needed for package installation. After installation, the sample data come from the local package. The notebooks require no credentials, broker or GPU. The scripts that create or test notebooks are excluded from the repository. All research code is inside the notebooks.

## What the historical test found

Labs 09 and 10 use the [arch S&P 500 historical sample](https://arch.readthedocs.io/en/latest/univariate/univariate_volatility_modeling.html) with 5,031 daily closes from January 1999 through December 2018. Lab 01 uses constructed five-minute bars. Its pair model is a different experiment from the single-index reversal rule below. Early labs use synthetic controls and earlier historical dates. The last two repeat the same evaluation logic so either can run on its own.

The development period rolls through 2009–14. Each decision uses earlier data with a two-session gap in calibration. For the 2015–18 evaluation, the chosen ER threshold stays at 0.5. Decisions use closing prices, fills are modeled at the following close and costs are 5 basis points per one-way exposure change. Further details and the dated ledger are in Lab 09.

| Policy | Cumulative return | Maximum drawdown | Sessions invested |
| --- | ---: | ---: | ---: |
| Hold the index | 21.64% | 19.78% | 100.0% |
| Trend | 6.61% | 14.93% | 64.0% |
| Reversal | 23.68% | 13.10% | 35.4% |
| Switch using ER | 28.57% | 13.07% | 43.2% |

**How strong is the evidence?** The switching rule finished ahead in this sample, but both paired 95% block-bootstrap intervals for mean daily differences include zero. Each primary Holm-adjusted p-value is about 0.393. At 10 basis points per change, switching trails holding. The study does not establish a repeatable edge.

**What about market grinds?** In the exploratory breakdown, trend averaged +2.39 bp per session versus −0.02 for reversal over 207 sessions classified as upward grinds from earlier observations. The downward-grind bucket had just eight sessions. Avoid broad claims about downtrends from this sample. The classifications describe preceding price action.

This is one historical price index, excluding reinvested dividends and cash interest. The index is a proxy with simplified fills. Real trading would require a tradable instrument and realistic execution data. The limited study does not validate any social media win-rate claim. Once you use the results to change a model, evaluate it on new data.

---

## Original research notes from five posts

**Research question** — When two related prices move apart, does their gap tend to shrink fast enough to be useful after costs?

Start with the third slide of the first post. It shows an observable quantity, the **spread**, and an estimate of how fast it returns toward its usual level. The other posts help us check the evidence, understand simulation and choose a simple comparison strategy.

These notes cover visible slides, on-screen equations and captions. The video timestamps are approximate. The project list in section 05 is a selection. The equations below explain standard models. The creators’ private settings, data and trading records were unavailable. All worked examples are illustrative unless a value is explicitly attributed to a post.

## Source map

| Post | What to look at | What we can investigate |
| --- | --- | --- |
| [01 · Quantis](https://www.tiktok.com/@quantisbot/photo/7721500540806499598) | Slides 2–6 show volatility surfaces, a spread, wavelet power, simulated paths and market activity. | Does an unusually wide spread contract? |
| [02 · stakeof](https://www.tiktok.com/@stakeof/photo/7715178495554407719) | The opening slide claims a 91% win rate. Later charts show colored price zones and changing distributions. | Could the zones have been drawn before price reached them? |
| [03 · Vyx](https://www.tiktok.com/@.vvyyxx/photo/7721498783955078439) | Equity curves, drawdowns, distributions and a stochastic calculus study board. | How much of the result depends on a few exceptional days? |
| [04 · Numeris](https://www.tiktok.com/@numeris421/video/7712496846136003873) | A path average becomes an option value around 00:45–00:58. | Can we reproduce the displayed value of 6.04? |
| [05 · Tradion Quant](https://www.tiktok.com/@tradionquant/video/7710170617248566541) | A sequence of beginner through advanced projects. | Which projects give us a baseline and a fair way to test it? |

## 01 · Build the spread on paper

**What the chart shows.** The Quantis slide labels a cointegrated spread, excursions beyond a two-standard-deviation band, a regression and an autocorrelation curve. Several panels explicitly identify simulated data. The opening slide mentions five years of backtesting. The pictures cannot establish the reported performance.

### Step 1 · Measure the relationship

Let $A_t$ and $B_t$ be synchronized prices at the close of bar $t$. A bar is one observation interval, such as five minutes. For a first study, fit the relationship on an earlier training period and keep the coefficients fixed during evaluation.

$$
A_t=a+bB_t+x_t
\quad\Longrightarrow\quad
x_t=A_t-(a+bB_t).
$$

The slope $b$ measures the fitted change in $A$ for a one-unit change in $B$. The residual $x_t$ is the spread. If $a=5$, $b=1.5$, $B_t=100$ and $A_t=159$, the fitted price is $155$ and the gap is $+4$.

Check whether the spread fluctuates around a stable level. Two rising prices can be highly correlated while their gap keeps drifting. For two series that are each integrated of order one, the [Engle–Granger test](https://www.statsmodels.org/stable/generated/statsmodels.tsa.stattools.coint.html) starts with the null hypothesis of no cointegration. A rejection is evidence for a stable relationship in the sample. Check whether it persists in later periods.

### Step 2 · Measure how unusual the gap is

Estimate the mean $m$ and sample standard deviation $s$ from earlier spreads only. With $s>0$,

$$
z_t=\frac{x_t-m}{s}.
$$

If $m=0$ and $s=2$, the gap of $4$ gives $z_t=2$. The spread is two historical standard deviations above its mean. This number alone gives no probability of a reversal. If $s=0$, the score is undefined.

### Step 3 · Estimate the speed of return

The [Ornstein–Uhlenbeck model](https://journals.bg.agh.edu.pl/MANAGERIAL/2019.20.2/manage.2019.20.2.71.pdf) describes a noisy quantity pulled toward a long-run level $\mu$.

$$
dX_t=\kappa(\mu-X_t)\,dt+\sigma\,dW_t.
$$

Here $\kappa>0$ controls the speed of adjustment, $\sigma$ controls the noise and $W_t$ is Brownian motion. With equally spaced bars, fit the discrete regression

$$
x_{t+1}=c+\phi x_t+\varepsilon_{t+1},
\qquad \mu=\frac{c}{1-\phi}.
$$

If the regression instead uses $\Delta x_{t+1}=c+\lambda x_t+\varepsilon_{t+1}$, convert the slope using $\phi=1+\lambda$. This matters when reading the slide’s regression panel.

For $0<\phi<1$, the expected deviation after $h$ bars is $\phi^h(x_t-\mu)$. To find when it halves, solve

$$
\phi^h=\frac{1}{2}
\quad\Longrightarrow\quad
h_{1/2}=\frac{\ln(0.5)}{\ln(\phi)}.
$$

For $\phi=0.95$, the half-life is **13.51 bars**, about 68 minutes for five-minute bars. With $\mu=0$, a gap of 4 has a model-implied average gap of about 2 after that interval. A particular path can still widen. The half-life is neither a deadline nor a guaranteed exit. If the fitted coefficient is outside $(0,1)$, stop and reconsider this model.

### Step 4 · Test the prediction before designing trades

One proposed study uses the first crossing from $|z_{t-1}|<2$ to $|z_t|\geq2$. Freeze the fitted mean and compare the gap now with the gap 14 bars later, using the rounded example above.

$$
D_t=|x_t-\mu|-|x_{t+14}-\mu|.
$$

A move from $4$ to $1$ gives $D_t=3$. A move from $4$ to $-6$ gives $D_t=-2$. The second path crossed the mean but finished farther away. Record **touching the mean** separately from **ending closer**.

After each event, skip the next 14 bars before accepting another. In an untouched period, report the median $D_t$ and the fraction with $D_t>0$. Compare these with observations of similar spread magnitude and time of day that did not just cross the threshold. Use the same horizon and avoid overlapping outcomes. A smaller gap measures convergence. Estimating trading profit also requires both legs’ fills, quantities and costs.

### How to read the other Quantis panels

| Panel | What it measures | What we would need |
| --- | --- | --- |
| Dupire and SABR | Dupire infers local volatility from an option price surface. SABR models a forward and its changing volatility. | Quotes across strikes and expiries, rates, forwards and calibration checks. |
| [Continuous wavelet transform](https://pywavelets.readthedocs.io/en/stable/ref/cwt.html) | Bright areas show high power at particular times and scales. | Returns at regular intervals. Recompute using only the history available at each decision and check boundary effects. |
| [Heston simulation](https://www.mathworks.com/help/finance/heston.html) | Simulates a price and a variance process that can move together. | Initial variance, its long-run level, adjustment speed, volatility of variance and correlation. |
| Market activity and volatility | Kyle’s lambda links signed order flow to price changes. Hawkes models describe clustering of events. GARCH estimates conditional variance. | Event times and signed trades for order flow. A basic GARCH model can use returns alone. |

A useful volatility comparison is the [GARCH(1,1) forecast](https://arch.readthedocs.io/en/latest/univariate/introduction.html). The next variance combines a baseline, the latest squared surprise and the previous variance.

$$
v_{t+1}=\omega+\alpha\varepsilon_t^2+\beta v_t.
$$

A higher forecast suggests a wider range of possible returns. It leaves the direction open.

## 02 · Audit the 91% claim

The opening slide reports roughly 5,000 trades across about 20 years. A later slide shows a one-minute Micro E-mini Nasdaq-100 futures chart with upper and lower zones. Another labels a 92.4% high-of-day probability. **These percentages measure different events.** A forecast about a daily high becomes a trade only after someone specifies an entry, exit and fill rule.

### Step 1 · Check what 91% would mean

Taking the rounded claim literally gives $5{,}000\times0.91=4{,}550$ wins and $450$ losses. Neither the size of those losses nor the total costs follows from that count.

Let $p$ be the win probability, $G$ the average gross win, $L$ the positive size of the average gross loss and $c$ the average round-trip cost. Assume every gross trade either wins or loses.

$$
E[\text{net result}]=pG-(1-p)L-c.
$$

| Hypothetical case | Win rate | Gross win | Gross loss | Cost | Average net result |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | 91% | 1 | 5 | 0.05 | +0.41 |
| B | 91% | 1 | 10 | 0.05 | −0.04 |

All amounts use the same units. Case B gives $0.91-0.09(10)-0.05=-0.04$, or a loss of 200 units across 5,000 trades at those exact averages. See [CME Group on win frequency and payoff size](https://www.cmegroup.com/education/courses/trade-and-risk-management/misconceptions-of-taking-losses).

### Step 2 · Decode the distribution chart

The Wasserstein panel compares two return distributions. For equal-sized, equally weighted samples, sort each from smallest to largest and pair equal ranks. The [one-dimensional Wasserstein-2 distance](https://pythonot.github.io/gen_modules/ot.lp.html#ot.lp.wasserstein_1d) is

$$
W_2=\sqrt{\frac{1}{n}\sum_{i=1}^n(u_{(i)}-v_{(i)})^2}.
$$

For $u=(-1,0,1)$ and $v=(0,1,2)$, every paired difference is $-1$, so $W_2=1$. Swapping the samples gives the same distance. This explains why a large value alone cannot tell us whether to buy or sell. The intermediate curves can be constructed by interpolating matched quantiles. They describe one mathematical path between distributions.

### Step 3 · Make the forecast auditable

1. Define the session, time zone, contract and rollover rule. Record the upper and lower zone boundaries and their creation times.
2. Save each forecast before observing the rest of the day. A completed session’s high or low can label the outcome afterward. Using it to create an earlier zone would leak future information.
3. Define success precisely. For example, does the final session high fall inside the upper zone? Measure how often this happens for forecasts near 92%. Compare against a simple prior-session range of similar width.
4. Test a trading rule separately. Specify first touch versus closing confirmation, fill timing, protective exit, target, time limit and what happens if a bar touches both exit levels.

The screenshots leave the zone construction, forecast calibration, complete trade ledger and out-of-sample split unresolved. Treat the win rate as an open research question.

## 03 · Read the research dashboard

The third post is a collage of studies. Its visible equity curves, distributions, drawdowns and simulations suggest a useful way to organize an experiment. Small screenshots do not establish the underlying data or parameter choices.

| Question | Calculation | How to read it |
| --- | --- | --- |
| How did capital change? | $E_t=E_{t-1}(1+r_t)$ | Use net portfolio returns with a consistent sampling interval. |
| How far below the peak did it fall? | $d_t=1-E_t/\max_{s\le t}E_s$ | The largest $d_t$ is maximum drawdown as a positive fraction. |
| Did a few days dominate? | Rank daily net profits and sum the largest ten. | Show the full result alongside a sensitivity check without those days. |
| How variable are the outcomes? | Compare the median and the 5th and 95th percentiles. | State whether these are realized observations or simulated paths. |

**Example.** Equity moves from 100 to 110, then to 88, then to 105. The ending gain is 5%, while the largest drawdown is $1-88/110=20\%$. Both numbers belong in the report.

The study board also shows Brownian motion, Itô’s lemma and Monte Carlo simulation. Under a simple geometric Brownian model, the next price over an interval $\Delta t$ follows

$$
S_{t+\Delta t}=S_t\exp\left[(\mu-\tfrac12\sigma^2)\Delta t+\sigma\sqrt{\Delta t}\,Z\right],
\qquad Z\sim N(0,1).
$$

Here $\mu$ is the assumed drift and $\sigma$ is volatility, both consistent with the chosen time unit. The square root appears because Brownian increments have variance $\Delta t$. The $-\sigma^2/2$ term comes from applying Itô’s lemma to the log price. See [MIT’s stochastic calculus notes](https://ocw.mit.edu/courses/18-642-topics-in-mathematics-with-applications-in-finance-fall-2024/mit18_642_f24_lec19_1.pdf).

## 04 · Reproduce the option value of 6.04

Around 00:21 the video illustrates quantum paths. Near 00:45–00:58 it averages simulated outcomes and shows a European call. The [Feynman–Kac connection](https://sites.math.rutgers.edu/~zeilberg/EM15/texts/goodman/week7.pdf) lets us express the solution of a pricing equation as a discounted expectation under suitable assumptions.

**Inputs.** The screen shows a strike $K=110$, volatility $\sigma=0.20$, annual rate $r=0.05$ and maturity $T=1$ year. For this reconstruction assume $S_0=100$, no dividends, a constant continuously compounded rate and constant volatility.

1. **Generate a terminal price.** Use the previous section’s equation with the risk-neutral drift $r$ for this pricing model. Each draw gives $S_T=100\exp(0.03+0.20Z)$.
2. **Calculate the payoff.** A call pays $Y=\max(S_T-110,0)$. Terminal prices of 90, 110 and 125 produce payoffs of 0, 0 and 15.
3. **Average and discount.** For $N$ independent draws, calculate $\widehat C=e^{-rT}\sum_{i=1}^N Y_i/N$. The three example payoffs give $e^{-0.05}(15/3)=4.76$. This tiny example only demonstrates the arithmetic.
4. **Check against the [Black–Scholes formula](https://business.baylor.edu/steve_rich/corp/Ch21C-4360.pdf).** With $\Phi$ denoting the standard normal cumulative distribution,

$$
d_1=\frac{\ln(S_0/K)+(r+\sigma^2/2)T}{\sigma\sqrt{T}}\approx-0.12655,
\qquad d_2=d_1-\sigma\sqrt{T}\approx-0.32655.
$$

$$
C=S_0\Phi(d_1)-Ke^{-rT}\Phi(d_2)
\approx100(0.449648)-110e^{-0.05}(0.372004)
\approx\boxed{6.0401}.
$$

The video displays a simulated estimate near 6.02 for one million paths. To assess the difference, compute the simulation standard error $e^{-rT}s_Y/\sqrt N$, where $s_Y$ is the sample standard deviation of the payoffs. The original random draws and payoff variance are unavailable. The calculation answers a pricing question and supplies no directional stock signal.

## 05 · Choose a first experiment

The last video presents a project list. The table selects cards relevant to these posts and puts them in a suggested study order. Each output below is a proposed exercise.

| Project cards | Exercise | Evidence to keep |
| --- | --- | --- |
| 2 and 3 · Returns, volatility and moving averages | Calculate returns by hand and compare a moving-average signal with holding the asset. | A short table showing when each signal became known. |
| 12 and 21 · Momentum with costs and backtesting | Repeat the same rule with fees, spread and slippage. | A fill log and the difference between gross and net results. |
| 9 and 25 · Market beta and a changing hedge ratio | Compare a fixed regression coefficient with a time-varying estimate. | A chart of the estimated slope and the resulting residual. Keep market exposure distinct from a pair’s hedge ratio. |
| 1, 4 and 15 · Monte Carlo, Black–Scholes and a binomial tree | Price the same call three ways. | A convergence chart against the value in section 04. |
| 23 and 29 · Deflated Sharpe and execution | Record how many variants were tried and examine execution costs. | A full experiment history including rejected settings. |

### A simple baseline to discuss

For a closing price $P_t$, the trailing moving average of $n$ completed observations is

$$
M_n(t)=\frac{1}{n}\sum_{j=0}^{n-1}P_{t-j}.
$$

For a hand calculation use closes $100,99,98,101,104$. On the fourth close the two-bar average is 99.5 and the three-bar average is about 99.33. On the preceding close they were 98.5 and 99. The short average has crossed above the long average. On the fifth close the short average is 102.5 and the long average is 101. The condition remains true, but there is no second crossover.

A possible experiment holds one unit while the fast average is above the slow average and otherwise holds cash. If the signal uses the completed close, model a fill at the next available open, with costs. The five closes alone cannot tell us that fill price. These two windows illustrate arithmetic and carry no performance claim.

## Experiment record for the future notebook

Choose one question first. For the original indicator idea, start with **whether the spread contracts** in section 01. That test needs no invented stop-loss or profit target. For a single asset, the moving-average example is simpler.

| Record | What to include |
| --- | --- |
| Hypothesis | What observable result would support the idea? What result would make you drop it? |
| Data | Symbols, source, interval, dates, time zone, missing bars, adjustments and contract rolls. |
| Rule | Exact inputs and equations, parameter values, fit dates and the earliest time each input was observable. |
| Example | One signal with a timestamp and numbers, one near miss and one failure. |
| Evaluation | Earlier training period, later validation period, untouched final period and a simple comparison. Keep training outcomes from extending into the test period. |
| If simulating trades | Entry and exit fills, sizing, commissions, spreads, slippage, financing, and a policy for ambiguous intrabar events. |
| Results | Number of observations, median change, uncertainty and failure cases. For trades, add net expectancy, win rate, average win and loss, maximum drawdown and turnover. |

Use [rolling time-series evaluation](https://otexts.com/fpptr/tscv.html) so each estimate depends only on data available at that point. Keep a dated record of parameter changes. Once a final period has influenced the design, reserve fresh data for the next independent check.

**Scope** — These original notes describe candidate experiments. The linked notebooks document the specific assumptions and results of the studies actually run.
