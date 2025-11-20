**Executive Summary**

This project attempts to understand if the reduction of medical spending for employees is correlated with the participation of the workplace wellness program.
 Participation was completely voluntary, raising some concerns of potential bias. I would have to use randomization to estimate the true causal impact where I would
 then analyze spending patterns and adjust for prior health costs. Understanding the effect of the wellness program on spending will lead to an understanding for
 future budgetary decisions.
 
**Summary Statistics Among Employers With Workplace Wellness Programs**
 
 The data used for the summary statistics are based on two groups. A treated and an untreated group. This essential means the sample is restricted to those who
 signed up for the program (1), and individuals who did not sign up for hte program (2).
 This set of tables compares different demographics with the medical spending from 2015-2016 of employees who were and were not enrolled in the program. I also
 included the hospital spending, office spending, and total spending from 2016-2017. These tables display the differences between participants and nonparticipants
 where it appears participants are slightly older, more likely to be white, and have a relatively higher baseline medical spending than those who do not enroll.
 For the 2016-2017 spending, the averages show participants have a lower spending the year after the program on average, but the differences are not significantly
 large and the distribution appears to be skewed.
 I illustrated how medical spending varies between those enrolled and those not enrolled by plotting the distribution of total spending in 2016-2017. I used log to
 compress the impact of any outliers, creating an easier to read distribution that better reflects tendencies of spending outcomes. There appears to be overlap
 between the groups where very high spenders may be less common amongst participants. With all of this said, it is still hard to draw conclusions from the spending
 alone

 <img width="633" height="421" alt="image" src="https://github.com/user-attachments/assets/1560604e-d27e-4538-b69c-42b6c92bdafb" />

**Regression Analysis**

 The regression models show that participants appear to spend slightly less on medical care, This difference becomes smaller and statistically insignificant when prior
 spending and demographics are added to the mix. Since participation is voluntary, it is likely estimates are impacted by selection bias. This means that they cannot
 be interpreted as causal. This is why randomization should be used as it removes any selection bias from the analysis and could help in providing evidence
 determining if participation has any affect on spending.

 <img width="386" height="752" alt="image" src="https://github.com/user-attachments/assets/50746a4b-794a-4781-b07a-ca25a1eafead" />

 **Comparison of Treatment and Control Groups**
 
 The tables display the treatment group and the control group. I would say the groups look very similar in terms of gender, age, race, and prior medical spending.The
 t-tests show that the baseline characteristics do not differ significantly, showing randomization worked. Comparing outcomes, the spending levels across the board
 showed no large differences and I am satisfied with the results

 <img width="808" height="746" alt="image" src="https://github.com/user-attachments/assets/4a110368-112a-4060-bae1-20ea71613c43" />

**IV Estimates**

 The first group of results showed that the employees are more likely to participate in the program when the employer was randomly selected to offer it, showing the
 importance of randomization. The IV estimates show that participating in the program did not lead to a significant change in medical spending. This is different from
 the regression model from earlier as it was affected by those who choose to participate, implying healthier or more motivated employees are probably more likely to
 sign up. This approach removed the bias and gave us a clearer understanding that the program more than likely does not significantly reduce costs

 <img width="590" height="742" alt="image" src="https://github.com/user-attachments/assets/071882e0-7b75-4c2d-8160-36cfb989e215" />

  **Conclusion**
  
 After fully analyzing this data, I cannot say that the workplace wellness program reduces spending. While the goal of the program is to promote wellness and save
 money, the differences of spending are likely due to the differences in participants and nonparticipants, not the program. There appeared to be some savings at first
 with the regression model, but controlling for prior spending and demographics proved that there were no causal effects. I would recommend the company should
 not expect savings from the program, but the program does show value in other benefits such as health and employee engagement

 


 

