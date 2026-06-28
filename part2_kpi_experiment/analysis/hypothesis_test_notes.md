# Hypothesis Test Notes

## Test Setup
- Metric Being Tested: Paid Conversion Rate
- Reason for Choosing Metric: This is my North Star metric for the assignment. It tells us if the new campaign actually drives business growth.
- Test Type: 2-Proportion Z-Test. I used this because I am comparing two different percentages from two different groups.
- Tailedness: One-tailed test because I only care if the Treatment is greater than the Control.
- Significance Level: I used 0.05, which is the standard 95% confidence level we learned about.

## Hypotheses
- Null Hypothesis (H0): The Treatment paid conversion rate is equal to or less than the Control paid conversion rate. (The new campaign failed or did nothing).
- Alternate Hypothesis (H1): The Treatment paid conversion rate is greater than the Control paid conversion rate. (The new campaign worked).

## Test Inputs & Results
From my Excel data cleaning, here are the numbers I plugged into the test:
- Control Conversions: 22
- Control Sample Size: 690
- Treatment Conversions: 50
- Treatment Sample Size: 710

After running the math:
- Z-Statistic: 3.264
- P-Value: 0.0005

## Decision Rule & Interpretation
- Decision Rule: If the P-value is less than 0.05, I reject the Null Hypothesis.
- Business Interpretation: The p-value of 0.0005 is way below 0.05. Therefore, I reject the null hypothesis. I have strong statistical evidence that the new campaign increases the paid conversion rate, so the lift we saw is not just a coincidence.