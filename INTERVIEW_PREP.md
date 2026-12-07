# Resume and interview notes

## Resume bullets

- Analyzed a 64,000-customer randomized email experiment in Python, validating assignment and baseline balance before estimating revenue and conversion lift against a no-email holdout.
- Estimated $770 and $424 in incremental two-week revenue per 1,000 assigned customers for two campaigns. Quantified uncertainty with confidence intervals and Holm-adjusted tests, then modeled break-even send costs across three contribution margins.

## Interview prompts

**Why include customers who spent zero?** Assignment is the decision the retailer controls. Mean spend across everyone assigned captures changes in both purchase probability and spend. Restricting to purchasers conditions on a post-assignment outcome.

**Why use Welch for revenue?** Revenue lift is a difference in means, and the arms can have different spend variances. Welch uses arm-specific variance estimates. Spend is heavily zero-inflated, so the large arm sizes help justify the approximation for the sample means.

**Why both an interaction test and segment intervals?** Each interval estimates lift versus control within a band. The interaction tests whether those lifts differ across bands. The omnibus test covered both campaigns, and Holm controlled multiplicity across the two campaign-specific follow-ups.

**What would management do with the result?** Use the overall lift for planning and prioritize a randomized follow-up for the men's campaign if the economics support it. At a 40% margin, its point-estimate break-even is about 31¢ per assigned customer, with a pointwise interval of 19–42¢. A 25¢ cost leaves positive expected contribution in the point estimate and a plausible loss at the lower bound.

**What can you claim about the two campaigns?** Both beat the no-email control on the analyzed outcomes. The men's email had the larger estimated lift. Establishing superiority requires a direct campaign-to-campaign contrast.
