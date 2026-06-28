# Business Experiment Analysis: Onboarding & Activation Campaign

## Business Context
Our subscription-based digital product company recently launched a new onboarding and activation campaign. The goal is to improve user conversion and early engagement. Users were split into a Control group (existing experience) and a Treatment group (new campaign). 

The Decision: Leadership needs a data-backed recommendation on whether to roll out the treatment to all users. This decision impacts product, marketing, and customer success teams.

## Dataset Description
The dataset (campaign_experiment_data.xlsx) contains user-level data including group assignment, funnel progression, revenue, and customer health metrics.

Data Cleaning Performed: 
- Verified 1,400 valid user rows (Control: 690, Treatment: 710) after checking for duplicate user_ids.
- Checked missing values (minor missing values in device_type, traffic_source, and engagement_score).
- Validated binary columns (0 or 1 only).
- Identified revenue outliers in the Control group (e.g., users with over $6,000 in revenue), which heavily skewed the Control's Average Revenue Per Converted User (ARPCU).

## North Star Metric Selected
North Star Metric: Paid Conversion Rate.
- Why: This metric directly measures the ultimate success of the onboarding experience—demonstrating product value enough to drive a subscription.
- Supporting Metrics: Trial start rate and onboarding completion rate are leading indicators.
- Risks: Blindly optimizing for conversion could lead to high-pressure tactics or confusion, which we track via support tickets and refund rates.

## KPI Tree Summary
The KPI tree breaks down the North Star metric (Paid Conversion Rate) into:
1. Top of Funnel: Landing Page Visit Rate, Trial Start Rate.
2. Activation: Onboarding Completion Rate, Days to Convert.
3. Monetization: Engagement Score, ARPU.
Guardrails: Refund Rate, Support Ticket Rate.

## Experiment Analysis Approach
1. Summary Metrics: Calculated funnel conversion rates, revenue metrics, and customer health metrics for both Control and Treatment groups.
2. Segmentation: Analyzed performance by Device Type, revealing Mobile users had the largest lift.
3. Hypothesis Testing: Conducted a 2-Proportion Z-Test on Paid Conversion Rate to determine statistical significance.

## Guardrail Metrics Considered
- Support Ticket Rate: Crucial to ensure the new campaign isn't confusing users.
- Refund Rate: Ensures the new onboarding isn't resulting in buyer's remorse.
- Days to Convert: Ensures we aren't unnecessarily delaying revenue realization.

## Final Recommendation
Continue Testing / Iterative Rollout. While the paid conversion rate improved significantly, the severe spike in support tickets indicates UX issues in the new onboarding experience that must be resolved before a global rollout. 
(See outputs/recommendation_memo.md for full details).

## Screenshots Included
- summary_metrics.png: Control vs Treatment summary table.
- hypothesis_test_output.png: Evidence of statistical test.
- kpi_tree_preview.png: Preview of the KPI tree structure.