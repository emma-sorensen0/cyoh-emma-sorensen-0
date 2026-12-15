# GPS Tracking Children and Parental Worry
### Emma Jeanette Sorensen | Fall 2026 | SEIS 631 

## 1. Research Question

I will be investigating the relationship between American parents of 18-34 year olds GPS tracking of their children and their worry freqency. 

 Is there a relationship between Parents gps tracking THEIR children and parents being more often worried?

## 2. Hypothesis

Null Hypothesis:There is no difference in the “often worried” mean of parents who GPS track their children and those who never GPS track their children.

Alternate Hypothesis: There is a difference in the “often worried” mean of parents who GPS track their children and those who never GPS track their children.

## 3. Data Description

I will use the trends panel wave 137 dataset from the PEW Research Center, https://www.pewresearch.org/dataset/american-trends-panel-wave-137/. This was a survey given to parents with children 18-34 years old or 18-34 year olds with at least one living parent between October-November 2023.

Each observation represents a respondent. I filter this dataset to have each row only representing a parent with at least one child between 18-34 years old. There are 3,005 parental responses/observations that will be used after filtering to only the complete parental responses. We will then use their response on gps tracking and worry freqency. To get here there was some other cleaning done by renaming fields/records to be readible, and creating flag indicators for tracking (Y/N) and being often worried.

## 4. Methods

To analyze the data I used a two-sided p-value with my permutation test alongside a t-test. For my permutation tests I did 10,000 simulations where I shuffled the gps tracking (y/n) indicator field. For each simulation I then took the mean worry (1/0) between the yes and no groups and calculated the difference (mean yes - mean no). 

For my bootstrap confidence intervals I calculated the CI for: 

1. Proportion often worried by GPS tracking levels and 
2. Difference in mean often worried by gps track yes-no

## 5. Results
Our observed difference in the mean between gps tracking no and yes was 0.075, under the null distribution we found a p-value of 0.001. We will reject the null.

For the confidence intervals:

1. Proportion often worried by GPS tracking levels:
Yes, frequently:  [29.9%, 43.3%]  
Yes, sometimes:   [22.0%, 31.2%]  
Yes, rarely:      [13.8%, 23.4%]  
No, never:        [17.1%, 20.4%]


2. Difference in mean often worried by gps track yes/no:
95% CI with 10,000 simulations [0.0399, 0.1103]. Our confidence interval does not contain 0, further evidence to reject the null.

## 6. Uncertainty Estimation

For each of the confidence intervals and the permutation test I did 10,000 resamples with the bootstrap and permutation test distributions all being fairly normal. For the permutations the bell centered around 0 while the bootstrap interval for the difference in mean centered around the population difference in mean.

## 7. Limitations

One large limitation is the population results can be generalize to; American parents with children 18-34. While my assumption is most parents that use tracking devices are tracking children younger than 18. Additionally, this survey was taken in 2023 and the changes in cultural perception of tracking/survalience is rapid where use of GPS tracking could be much different in 2026 than 2023.

## 8. References

* "The Parents Who Never Stop Tracking their Kids" by Sarah Zhang; https://www.theatlantic.com/magazine/2026/12/location-tracking-apps-parental-surveillance/689031/?gift=FhywyblkmRQbUlFy_y_lxp29dFvBke48vDgzBMcYmn0&utm_source=copy-link&utm_medium=social&utm_campaign=share. 

* Trends Panel Wave 137 dataset from the PEW Research Center; https://www.pewresearch.org/dataset/american-trends-panel-wave-137/.

---

