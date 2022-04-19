**Questions for Sofia** April 22nd Meeting

1. Why is recall so low for white defendants for the baseline model? Is it because there aren't as many white defendants in the dataset? 

> Elizabeth figure it out! Definition of recall is number of true positives out of number of true positives + false negatives.

2. Did we implement prejudice remover (in-processing method) correctly?

***

**Questions for Sofia** March 11th Meeting

6. Does the data we're using have the actual COMPAS scores for all the defendants? (Are we able to reproduce ProPublica's results? -Ben's suggestion)

Extra notes from meeting with Ben on March 10th:

* Compare our own results with ProPublica's (ex: our baseline model's accuracy score versus their baseline model's accuracy score)

***

1. Is there any data dictionary for compas dataset that gives us an idea of what each variable means and what possible values are? (For example, in the c_charge_degree variable, what do F and M represent?)
2. Also why does the data we bring in with the fetch_compas not have any scores? What is the outcome variable that’s being used for the confusion matrix?
> From Sofia: 

> About the question on the compas dataset compared the aif360 fetch_compas:

> The fetch_compas (code) already does some pre-processing and it's the same preprocessing as the original analysis from propublica.

3. What is "Start implementing models to experiment on how to de-bias" (from Sprint 2 section of Sofia's Google Doc? How do we do that?

**Questions from after reading [ProPublica's methodology](https://www.propublica.org/article/how-we-analyzed-the-compas-recidivism-algorithm)**

4. How do we interpret the thickness of the lines on these graphs? We understand that the survival rate is whether or not a defendant recidivates. (1 = does not recidivate, 0 = does recidivate)

![](https://static.propublica.org/projects/algorithmic-bias/assets/img/generated/methodology-km-survival-plot-by-gender-900*363-afe773.png)

5. What does Northpointe mean by taking "differences in base rates of recidivism" into account? Aren't these rates inherently flawed already?


