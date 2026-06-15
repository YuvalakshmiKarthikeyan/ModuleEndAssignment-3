# ModuleEndAssignment-3
#1) Data Preparation and Cleaning
* Data Import & Setup
* Csv file read, shape, columns, dtypes, unique, head, tail, decribe, info
* Data Cleaning
* missing null values (isnull), duplicate values, invalid values
# 2) # 1.Does trip distance significantly affect fare amount?
#(Hint: Use Pearson correlation, covariance, and linear algebra interpretation.)
# Covariance: 11.160172520076761
Move Together

Trip distance and Fare amount has Positive covariance which tells if distance increases fare increases and if distance decreases fare decreases. They both move together

# Pearson Correlation
P_value 0.8132001771984607
R_value 0.016813110993310933

No Significant Correlation

Since P value is > 0.05 it shows there is no significant relationship between distance and fare. Also R value is very near to 0 no linear relationship exists.

# linear Algebra

Determinant of Correlation Matrix: 0.9997173192987266

Determinant is very close to 1 trip distance and fare amount has very weak relationship. Ques 1 : CONCLUSION: Trip Distance and Fare amount move together as they have positive covariance. However its p_value,correlation matrix denotes it has very weak linear relation between them and hence proves they are statistically not significant.

# 2. Are premium rides statistically more expensive than economy rides?
# (Hint: Compare groups using t-test / ANOVA and summarize with descriptive statistics.)

# Using Independent T testing
  
T-statistic: -0.4074012822247926

P-value: 0.6843445588292055

No Premium rides are not statistically more expensive than Economy rides

P- value is > 0.05. So, Premium rides are not statistically more expensive than Economy rides

# Descriptive statistics

Ride_Category

Economy    257.748443
Premium    252.455037
Shared     271.411845

Name: Fare_Amount, dtype: float64\

Economy rides have a higher average fare than Premium rides

Ques 2 CONCLUSION: With Mean fares based on the ride category it clearly shows Economy rides have a higher average fare than Premium rides. So Premium rides are not expensive

# 3. Is there a relationship between surge pricing and customer ratings?
# (Hint: Use Spearman correlation and test significance statistically.)
# using Spearman

r value: -0.04709083768799108

P-value: 0.5078698477562072

No statistically significant relationship between surge pricing and customer ratings

QUES 3 CONCLUSION : Since P > 0.05 there is no relationship between surge pricing and customer rating

# 4. Do peak-hour rides differ in revenue compared to non-peak rides?
#  (Hint: Apply A/B testing or z-test / t-test.)

# using independent T testing

T-statistic: -0.598515832956693
P-value: 0.5501798656873053

No significant revenue difference between peak and non-peak rides.

QUES-4- CONCLUSION - As P-value is > 0.05 There is No significant revenue difference between peak and non-peak rides

# 5. Are there unusual fare values that indicate anomalies or pricing errors?
# ( Hint: Detect using IQR, z-score, quartiles, and percentiles.)

# IQR

Q1: 208.5288261048614

Q3: 319.7637824819526

IQR: 111.23495637709121

Lower Bound: 41.67639153922457

Upper Bound: 486.61621704758943

Number of Outliers (IQR): 1

# Z-score 

Number of Outliers (Z-score): 0

QUES - 5 - CONCLUSION - There exists one outlier below the lower bound found using IQR

Trip_Distance Fare_Amount Ride_Category Ride_Time 10 12 37.585916 Economy Non-Peak

So it indicates Unusual fare value present.

 # 6. Can ride demand probabilities be estimated for different ride categories?
# ( Hint: Use basic probability, conditional probability, and Bayes’ theorem.)
# BasicProbablity
For ride demand->Ride_Time
# Conditional Probablity
# #Bayes Theorem
#P(A|B)=P(B|A).P(A)/P(B)
# WE have calculate p(peak,nonpeak |Premium,Economy,Shared)

# 7. Which operational factors are most strongly related to business performance?
#  Hint: Use Pearson/Spearman correlation, covariance, and eigenvalue analysis.\\

#Trip_Distance', 'Fare_Amount', 'Ride_Category', 'Surge_Multiplier','Customer_Rating', 'Ride_Time']
#Considering Fare amount as business performance checking which factors are related to it

Calculated Pearson Correlation where P value for Trip Distance, Surge Multiplier, Caustomer rating with Fare amount. All those P values are > 0.05. Thus having very weak linear relationship with fare amount.

RideCategory and RideTime are categorical so we are first converting them into numbers.Later will calculate Pearson Correlation for both with fare amount.

QUES - 7 - CONCLUSION - Pearson correlation calculated P-value for ride category and ride time. Both P value for ride category and ride time are > 0.05. they all have no significant relationship with fare amount.

Therefore, none of the operational factors show a statistically significant linear relationship with Fare_Amount.

Pearson correlation analysis shows that Customer_Rating (r = 0.0527) and Ride_Time (r = 0.0425),but the relationships are extremely weak.

# 8. Can statistical evidence support pricing or service improvements?
#  Hint: Use confidence intervals, bootstrapping, and hypothesis testing conclusions.
# Confidence interval

95% CI indicates most of the values lie between 249.33 and 271.28

# Bootstrapping

The bootstrap mean (263.9972) is very close to the sample mean (260.31), indicating that the estimated average fare is stable and reliable.

# hypothesis 

Since the p-value (0.5502) is greater than 0.05, we fail to reject the null hypothesis.

QUES 8 - CONCLUSION - Statistical analysis does not provide strong evidence for pricing or service improvements based on ride timing. The confidence interval and bootstrap analysis indicate that the average fare estimate is stable, but the hypothesis test shows no significant difference between Peak and Non-Peak fares (p = 0.5502).

















