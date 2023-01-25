
<!-- <span style="color:red"> *some emphasized markdown text*</span> -->

# Literature Review

[Bargain et al. (2014a)](#bargain-et-al-2014)

[Bastani and Lundberg (2017)](#bastani-and-lundberg-2017)

[Saez and Stantcheva (2018)](#saez-and-stantcheva-2018)

[Hendren (2020)](#hendren)

## Other readings

Mirrlees, J.A.: An exploration in the theory of optimum income taxation. Rev. Econ. Stud. 38, 175–208
(1971)
* Optimal income tax model 

Atkinson, A.B.: On the measurement of inequality. J. Econ. Theory 2(3), 244–263 (1970)
* "Inverse" optimal income tax

Saez, E. (2002). Optimal income transfer programs: intensive versus extensive labor supply responses. The
Quarterly Journal of Economics, 117(3), 1039–1073.
* Optimal tax model

Bourguignon, F., Spadaro, A.: Tax-benefit revealed social preferences. J. Econ. Inequal. 10(1), 75–108 (2012)
* Inversion of Mirrlees' optimal income tax literature.

Saez, E., Stantcheva, S.: Generalized social welfare weights for optimal tax theory. Am. Econ. Rev. 106(1),
24–25 (2016)
* Welfarist approach

<br>

# Bargain et al. (2014a)

Bargain, O., Dolls, M., Neumann, D. et al. Comparing inequality aversion across countries when labor supply responses differ. Int Tax Public Finance 21, 845–873 (2014). https://doi.org/10.1007/s10797-013-9277-9


## 1. Introduction

* Analyze differences in social inequality aversion across nations controlling for labor supply responses.

* Estimate extensive and intensive margin labor supply elasticities for 17 EU countries and the US.

* Invert Saez optimal tax model.

* Find utilitarian (equal weighted) preferences in Southern Europe and the US, Rawlsian (min-max) views in Nordic and some Continental European countries.

* Find labor supply responses systematically larger at the extensive margin.


## 2. Related literature

* Size of elasticities varies greatly across studies due to different empirical approaches, data selection, and time periods.

* Extensive margin plays major role.

* Standard welfarist approach generalized by Saez and Stantcheva (2012).

## 3. Optimal tax model and inversion

Population has $I + 1$ income groups with increasing income levels $Y_i, i = 1, 2, ..., I$. Non-workers indexed with $i = 0$.

Disposable income $C_i = Y_i - T_i$ where $T_i$ is effective tax. Non-workers consume and receive $C_0 = -T_0$.

Optimal tax rates are
$$\begin{align}
    \frac{T_i - T_{i-1}}{C_i - C_{i-1}}
    =
    \frac{1}{\zeta_i h_i} \sum_{j=i}^I h_j \left[
        1 - g_j - \eta_j \frac{T_j - T_0}{C_j - C_0}
    \right],
    \quad
    i = 1, ..., I
\end{align}$$

where
* $h_i$ is population porportion
* $\zeta_i$ and $\eta_i$ are intensive and extensive margin elasticities,
$$\begin{align}
    \zeta_i &= \frac{C_i - C_{i-1}}{h_i} \frac{\partial h_i}{\partial(C_i - C_{i-1})},
    \\
    \eta_i &= \frac{C_i - C_0}{h_i} \frac{\partial h_i}{\partial(C_i - C_0)},
\end{align}$$
* $g_i$ is governemnt social welfare weight.

Responses occur only between neighboring groups. Assumes no income effects on individual preferences, and gives rise to constraint
$$\begin{align}
    \sum_{i=0}^I h_i g_i = 1.
\end{align}$$

With some simplifications, solving $g_i$'s with (1) and (4) gives
$$\begin{align}
    g_i = \frac{1}{(p \cdot C_i)^\gamma},
    \quad
    i = 0, ..., I,
\end{align}$$
where
* $p$ is marginal value of public funds and
* $\gamma$ is social aversion to equality with $\gamma = 0$ for utilitarian preferences and $\gamma \to +\infty$ for Rawlsian minmax case.

Estimate log-linearized (5) to recover structural parameter $\gamma$.

Elasticities $\eta_i, \zeta_i$ and group sizes $h_i$ are endogenous to tax policy. Thus need to assume optimal equilibrium, i.e. social planner **optimally chooses policies** such that resulting income distribution corresponds to planner's redistributive preferences.


## 4. Empirical implementation

Data requirements:

* Effective tax $T_i = Y_i - C_i$ for $i = 0, ..., I$, where
* $Y_i$ is household gross income from 2006 IPUMS CPS.
* $T_i$ is simulated taxes and social transfers with EUROMOD and TAXSIM.
* Aggregate to calculate $C_i$.

Data considerations:
* Exclude households with >25% capital income
* Single men and women without children (couples households much more difficult)
* Composition of single individuals reflect much of overall redistributions across countries.

## 5. Labor supply estimation

### 5.1. Empirical model

Use structural discrete-choice model. Estimate quadratic utility function, where utility of household $k$ with labor choice $j = 1, ..., J$ is
$$\begin{align}
    U_{kj}
    &=
    V_{kj}(c_{kj}, h_{kj}) + \epsilon_{kj},
    \\
    V_{kj}(c_{kj}, h_{kj})
    &=
    \alpha_{ck} c_{kj}
    +
    \alpha_{cc} c_{kj}^2
    +
    \alpha_{hk} h_{kj}
    +
    \alpha_{hh} h_{kj}^2
    +
    \alpha_{ch} c_{kj} h_{kj}
    -
    f_{kj},
\end{align}$$

where $c_{kj}$ is consumption, $h_{kj}$ is hours worked, and $f_{kj}$ is fixed costs of work with $f_{k1} = 0$ (inactivity) and $f_{kj} > 0$ for $j > 1$, $\epsilon_{ij}$ is i.i.d. error terms.

Tax-benefit models calculate disposible income $c_{kj} = d(w_k h_{kj}, m_k)$ using labor income $w_k h_{kj}$ and non-labor income $m_k$.

### 5.2. Labor supply elasticities

* Use $J = 7$ ranging from 0 to 60 hours/week.
* Extensive margins responses are systematically larger than intensive margins.
* Reponses are larger for lowest income groups.
* Saez elasticities are highly correlated to traditional wage elasticities calculated from a 1 % change increasei in wage rates.
* Genuine differences in preferences across countries.

### 6. Revealed social inequality aversion

### 6.1. Baseline results

<br>

# Bastani and Lundberg (2017)

Bastani, S., Lundberg, J. Political preferences for redistribution in Sweden. J Econ Inequal 15, 345–367 (2017). https://doi.org/10.1007/s10888-017-9368-4

## 1, 2. Introduction and related literature

* Use Swedish **panel** data.

* Uniform intensive margin profiles with "high" and "low" income tax elasticities.

* Pareto distributed income (Atkinson 2011).

* Use policymaker's belief about elasticities (Lockwood and Weinzierl 2016).

* Welfare weights negative in benchmark analysis, and revenue-maximizing post-1990.

## 3. Theoretical framework

Agents index by multidimensional set $\Theta$. For each type $\theta \in \Theta$, let $g(\theta)$ be the marginal social welfare weight. Let $z_0(\theta)$ be the potential income of agent type $\theta$ who maximizes
$$
u(c, z; \theta) = c - \frac{z_0(\theta)}{1+1/k} \left(\frac{z}{z_0(\theta)}\right)^{1+1/k}
\quad s.t. 
\quad
c = (1-\tau) z + y
$$
where $c$ is consumption, $z$ is earned income, $y$ is non-labor income, $\tau$ is the marginal tax rate, and $k > 0$ is the intensity disutility from work. Maximizing income is then $$z = z_0(\theta) (1-\tau)^k.$$

<!-- The FOC is
$$
\begin{align}
    \frac{\partial}{\partial z} \left[  
    (1-\tau)z + y - \frac{z_0(\theta)}{1+1/k} \left(\frac{z}{z_0(\theta)}\right)^{1+1/k}
    \right]
    &= (1-\tau) - \left(\frac{z}{z_0(\theta)}\right)^{1/k} = 0
    \\
    \implies z &= (1-\tau)^k z_0(\theta).
\end{align}
$$ -->

### 3.1. Intensive margin

Optimal marginal tax rate from Saez (2001) is
$$\begin{equation}
    T'(z) = \frac{1 - \bar G(z)}{1 - \bar G(z) + \alpha(z) \epsilon(z)}
\end{equation}$$
where
* $\epsilon(z)$ is the average elasticity of individuals earning $z^\theta = z$,
* $\alpha(z) = z \frac{h(z)}{1-H(z)}$ is the Pareto parameter with PDF $h(z)$ and CDF $H(z)$,
* $\bar G(z) = \frac{\int_{z}^\infty \bar g(s) h(s) ds}{1 - H(z)}$ is the average social weight of people earning more than $z$.

Optimal marginal tax rates dereasing in $\bar G(z)$. Note higher social weight $\implies$ lower $T'(z).$ Equation (1) can be inverted to solve $g(z)$:
$$
\begin{align}
    g(z) = - \frac{1}{h(z)}
    \frac{d}{dz} \left[
        (1-H(z)) \left(
            1 - \frac{T'(z)}{1-T'(z)}\epsilon(z)\alpha(z)
        \right)
    \right].
\end{align}
$$

If $T(z)$ is piece-wise linear then we can simplify (2) to
$$
\begin{align}
    g(z)
    = 1 - \frac{T'(z)}{1-T'(z)}\epsilon(z)
    \bigg[ \alpha(z) - \rho(z) \bigg]
\end{align}
$$
where $\rho(z) = z\frac{\alpha'(z)}{\alpha(z)}$ is the elasticity of local Pareto parameter $\alpha(z)$.

### 3.2. Intensive and extensive margin

Allow workers to not enter labor force. Formula for weights with both intensive and extensive margins is then
$$
\begin{align}
    g(z)
    = 1 - \frac{T'(z)}{1-T'(z)} \epsilon(z)
    \bigg[ \alpha(z) - \rho(z) \bigg]
    -
    \epsilon^P(z)
    \left(
        \frac{T(z) + B^0}{z - T(z)}
    \right)
\end{align}
$$
where
* $\epsilon^P(z) = \frac{d e_z}{d (z-T(z))}\frac{z-T(z)}{e_z}$ is the participation elasticity, 
* $B^0$ is income provided to individuals with $z=0$, and
* $\tau(z) \equiv \frac{T(z) + B^0}{z-T(z)}$ is the participation tax rate.

## 4. Empirical application

Data requirements:
* Actual income distributions,
* Effective marginal tax rates,
* Elasticities measuring distortionary cost of taxation.

### 4.1. Income distribution data

LINDA database fit distribution non-parametrically with kernel density estimation.

Data filters:
* Start in 1971, after Sweden switched from joint to individual taxation for married couples.
* Only single men and women without children used to avoid family tax model.
* Include self-employment income and exclude capital income and transfers e.g. pensions and unemployment benefits.
* Restrict age 25-59 to avoid unemployment benefits, student aid, and pensions.

### 4.2. Marginal tax rates 1971-2012

Compute effective marginal rate as
$$
    \tau = \frac{\tau_\ell + \tau_s + \tau_c(1-\tau_\ell)}{1 + \tau_s}
$$
where $\tau_\ell$ is marginal tax on labor, $\tau_c$ is weighted tax on consumption (VAT, excluding energy, CO<sub>2</sub>, alcohol, and tobacco), and $\tau_s$ is social security contributions (payroll taxes).

Following Mirrlees, Government transfers are negative taxes. Used social assistance because of income based redistribution.

### 4.3. Elasticities

Two approaches: use in elasticities
1) in recent literature;
2) actual employed by policymakers.

#### 4.3.1. Intensive margin

Saez et al. (2012) survey literature conludes most literature estimate elasticities ranging between 0.12 and 0.4, with 0.25 as reasonable midpoint. Chetty (2012) survey suggests 0.33 with optimization frictions.

Literature on Sweden estimates tax elasticities ranging from 0.2 (Sørensen 2010,  Blomquist and Selin 2010), and between 0.23 and 0.41 for married men and 0.7 to 0.47 for married women (Gelber 2014). Does not deviate much from 0.12 to 0.4 in Saez et al. (2012).

Choose basline of 0.2 with sensitivity anaylsis with 0.1 and 0.3.

#### 4.3.2. Extensive margin

Chetty et al. (2012) extensive margin elasticity of 0.25. Selin (2014) finds 0.5 to 1. Bastani et al. (2016) finds 0.13, ranging from 0.24 in bottom quartile to 0.09 in top quartile.

Set extensive margin elasticity to 0.2, 0.15, 0.1, 0.05, and 0 (average 0.1).

#### 4.3.3. Perceived distortionary costs of taxation

Close to baseline.


## 5. Results

### 5.1. Social welfare weights

Social weights by income percentile is hump-shaped.

* Negative social welfare weights suggest  cutting tax rates would raise tax revenue, violating Pareto efficiency.

<br>

# Saez and Stantcheva (2018)

## 1. Introduction

## 2. Model

### 2.1. Model

Time is continuous, and individual $i$ has utility
$$\begin{align}
    u(c, k, z) = c + a_i(k) - h_i(z),
\end{align}$$
linear in consumption $c$ and linearly separable with wealth $k$ and income $z$, where utility from wealth $a_i(k)$ is increasing and concave and disutility from earning income $h_i(z)$ is increasing and convex.

Discounted utility from an allocation of $c_i(t), k_i(t), z_i(t)$ for $t\ge 0$ is
$$
V_i = \delta_i \cdot \int_0^\infty [c_i(t) + a_i(k_i(t)) - h_i(z_i(t))] e^{-\delta_i t} dt
$$

for discount rate $\delta_i$.

For tax schedule $T(z, rk)$ based on labor and capital incomes, the budget constraint of individual $i$ is
$$
\frac{d k_i(t)}{dt} = r k_i(t) + z_i(t) - T(z_i(t), rk_i(t)) - c_i(t).
$$

Let $T_L'(z, rk) \equiv \partial T(z, rk) / \partial z$ denote the marginal tax w.r.t. labor income and $T_K'(z, rk) \equiv \partial T(z, rk) / \partial rk$ denote the marginal tax w.r.t. capital income. The Hamiltonian with co-state $\lambda_i(t)$ is then
$$\begin{align}
H_i(c_i(t), k_i(t), z_i(t), \lambda_i(t))
&=
u(c_i(t), k_i(t), z_i(t))
+ \lambda_i(t) \bigg[\frac{d k_i(t)}{dt}\bigg]
\\
&=
c_i(t) + a_i(k_i(t)) - h_i(z_i(t))
+ \lambda_i(t)\bigg[r k_i(t) + z_i(t) - T(z_i(t), rk_i(t)) - c_i(t)\bigg]
\end{align}$$

The first order conditions are
$$\begin{align}
H_i(c_i(t), k_i(t), z_i(t), \lambda_i(t))
&=
u(c_i(t), k_i(t), z_i(t))
+ \lambda_i(t) \bigg[\frac{d k_i(t)}{dt}\bigg]
\\
&=
c_i(t) + a_i(k_i(t)) - h_i(z_i(t))
+ \lambda_i(t)\bigg[r k_i(t) + z_i(t) - T(z_i(t), rk_i(t)) - c_i(t)\bigg]
\end{align}$$

FOCs at the steady state are then $\lambda_i(t) = 1$ and
$$\begin{align}
h_i'(z_i) &= 1 - T_L'(z_i, rk_i),
\\
a_i'(k_i) &= \delta_i - r[1 - T_K'(z_i, rk_i)],
\\
c_i &= r k_i + z_i - T(z_i, rk_i).
\end{align}$$

Dirac quantum jump in consumption (?) to steady state  at $t=0$ gives
$$
V_i = [c_i + a_i(k_i) - h_i(z_i)] + \delta_i (k_i^\text{init} - k_i)
$$
where the last term is the utility cost of going from wealth $k_i^\text{init}$ to $k_i$.


<br>

# Hendren (2020)

Hendren, Nathaniel. "Measuring economic efficiency using inverse-optimum weights." Journal of public Economics 187 (2020): 104198.

## 1. Introduction

Let $s(y)$ be the surplus and $\chi(y)$ be the social welfare weight of individuals with income level $y$.

* Kaldor (1939) noted that if $E[s(y)] > 0$, there could be an alternative environment where winners compensate losers and everyone is better off.
* Hicks (1940) noted that if $E[s(y)] < 0$, then transfers can make everyone better off.
* Thus $E[s(y)]$ is a measure of economic efficiency, equivalent to $\chi(y)$ for all $y$.

However, these do not account of tax distortions. Can use weighted surplus $E[s(y) g(y)]$ to measure efficiency that accounts for distortionary costs.

## 2. Model

### 2.1. Willingness to pay

Consider an economy with unit mass of agents. Agents indexed by $\theta$ choose consumption $c$ and earnings $y$ to maximize utility $u(c, y; \theta)$ such that  $c \le y - T(y) + m$, where $T(y)$ is taxes and $m$ is non-labor income.

Let $c(\theta; T(\cdot)), y(\theta; T(\cdot))$ be the solution functions and let $v^0(\theta; T(\cdot))$ be the status quo utility level for type $\theta$ facing tax schedule $T(\cdot)$. Let the expenditure $e(v, \theta)$ be the smallest $m$ to obtain utility $v$ for type $\theta$.

Let $u^a(c, y; \theta)$ be the utility function for type $\theta$ in the alternative environment, which is maximized such that $c \le y - T^a(y) + m$ for alternate tax schedule $T^a(\cdot)$. Let $v^a(\theta; T^a(\cdot))$ and $e(v, \theta)$ be the alternate maximal utility and minimal expenditure functions.

Individual $\theta$'s willingness to pay (equivalent variation) for the alternate environment is then
$$\begin{align}
    s(\theta) = e(v^a(\theta ; T^a(\cdot)); \theta) - e(v^0(\theta ; T(\cdot)); \theta)
\end{align}$$
where $m = e(v^0(\theta ; T(\cdot)); \theta)$.

Assume $s(\theta)$ does not vary with $\theta$ conditional on income $y(\theta; T(\cdot))$. Then let $s(y)$ denote the willingness to pay for the alternate environment.

## 2.2. Marginal cost of taxation (inverse-optimum weights)

With a unit mass of agents, government revenue is given by $G = E[T(y(\theta ; T(\cdot)))]$. Assume differentiable in $T(\cdot)$.

For an open neighborhood $X = (y^*-\frac{\epsilon}{2}, y^*+\frac{\epsilon}{2})$ of diameter $\epsilon > 0$ away from income $y^*$, let $\hat T$ be a tax schedule with a tax cut $\eta \ge 0$ for people with income in $X$ where
$$
    \hat T(y; y^*, \epsilon, \eta)
    = \begin{cases}
        T(y), & y \notin X \\
        T(y) - \eta, & y \in X.
    \end{cases}
$$

For small increases in transfers starting at $\eta = 0$, envelope theorem says individuals with $y \in X$ will be willing to pay $\theta$ to have tax schedule $\hat T$ instead of $T$. But the marginal cost to the government is not $\theta$ due to behavioral response to taxation. The marginal cost to the government is
$$
    g(y^*) = \lim_{\epsilon \to 0} \frac{d G / d \eta}{Pr\{y(\theta, T(\cdot)) \in X\}}.
$$

