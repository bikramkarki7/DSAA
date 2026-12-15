# Point Biserial Correlation with Numerical Example

## Introduction

Point Biserial Correlation is a statistical method used to measure the relationship between two variables. One variable must have only two categories, such as Male and Female, Pass and Fail, or Yes and No. The other variable should be numerical, such as marks, age, height, or salary.

In simple words, it helps us understand whether two different groups have different numerical scores.

For example, we can use Point Biserial Correlation to find out whether students who attend extra classes perform better than students who do not attend extra classes.

## Formula

The formula for Point Biserial Correlation is:

**rpb = (M1 - M0) / SD × √(pq)**

Where:

- **M1** = Mean of the first group (coded as 1).
- **M0** = Mean of the second group (coded as 0).
- **SD** = Standard deviation of all observations.
- **p** = Proportion of observations in group 1.
- **q** = Proportion of observations in group 0.

Here, p + q = 1.

## Numerical Example

Suppose a teacher wants to know whether attending extra classes is related to students' exam marks.

The following data is collected from 10 students:

| Student | Extra Class (X) | Marks (Y) |
|---|---|---|
| 1 | 1 | 80 |
| 2 | 1 | 75 |
| 3 | 1 | 85 |
| 4 | 1 | 70 |
| 5 | 1 | 90 |
| 6 | 0 | 60 |
| 7 | 0 | 65 |
| 8 | 0 | 55 |
| 9 | 0 | 50 |
| 10 | 0 | 70 |

Here:
- 1 = Attended extra class.
- 0 = Did not attend extra class.

### Step 1: Calculate the Mean of Both Groups

Mean of group 1:

M1 = (80 + 75 + 85 + 70 + 90) / 5

M1 = 400 / 5 = **80**

Mean of group 0:

M0 = (60 + 65 + 55 + 50 + 70) / 5

M0 = 300 / 5 = **60**

### Step 2: Calculate p and q

Total number of students = 10

p = 5 / 10 = 0.5

q = 5 / 10 = 0.5

### Step 3: Calculate Standard Deviation

Overall mean:

M = (400 + 300) / 10 = 70

Using the population standard deviation formula:

SD = √[Σ(X - M)² / N]

SD = √[1500 / 10]

SD = √150

SD = **12.247**

### Step 4: Apply the Formula

rpb = (M1 - M0) / SD × √(pq)

rpb = (80 - 60) / 12.247 × √(0.5 × 0.5)

rpb = 20 / 12.247 × 0.5

**rpb = 0.8165**

## Result and Interpretation

The calculated Point Biserial Correlation is approximately **0.82**.

This indicates a strong positive relationship between attending extra classes and exam marks. In this example, students who attended extra classes generally obtained higher marks than those who did not attend.

However, correlation does not always mean that one variable causes the other.

## Applications of Point Biserial Correlation

1. In education, it is used to study the relationship between pass/fail results and exam scores.
2. In healthcare, it can help examine the relationship between treatment groups and numerical health measurements.
3. In research, it is used to study relationships between two-category variables and numerical data.
4. In business, it can help compare numerical performance between two different groups.

## Conclusion

Point Biserial Correlation is a useful statistical technique for finding the relationship between a binary variable and a numerical variable. Its value ranges from -1 to +1. A positive value indicates a positive relationship, while a negative value indicates a negative relationship. A value close to zero indicates a weak linear relationship.

It makes it easier to understand how two different groups are related to numerical results.
