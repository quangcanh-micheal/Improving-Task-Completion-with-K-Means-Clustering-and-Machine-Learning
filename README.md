# Improving-Task-Completion-with-K-Means-Clustering-and-Machine-Learning
Abstract: Improving task completion within a company has always been a major problem to the managements, but they might use the following data to make better decisions. In this study, the author predicted task completion using both behavioural and psychological metrics with data sourced from Kaggle. The author evaluated 3 models of machine learning: OLS, LASSO and Best subset selection. Then, the author applied K means clustering to identify common metrics in groups of employees, which were then be used for decision making. This study shows that OLS regression, combined with backward elimination method, surpassed other models in predicting task completion. these findings provide valuable estimation of how behavioural and psychological metrics affect production within a company.

Keyword: 	Machine Learning ∙ OLS ∙ LASSO ∙ Best subset ∙ K mean

# 1 Introduction
The shift to remote and hybrid setups has completely changed what we think of as the "office." But as working from home becomes the new normal, the line between our jobs and our personal lives has gotten pretty blurry. Many companies are now dealing with a "productivity paradox"—where people are working longer hours and spending more time on screens, but they’re actually getting less done because they’re digitally drained and mentally exhausted.
With burnout on the rise, organizations are hitting two big problems: day-to-day efficiency is dropping, and they’re at risk of losing their best people. If we don’t use a data-driven approach to find that "tipping point" where high performance turns into total exhaustion, the business is going to lose its edge.
This thesis looks at using a Machine Learning (ML) framework to turn raw data—like how much sleep people are getting, how many meetings they’re in, and how often they’re switching between apps—into real, strategic insights. By using predictive modeling, the organization can stop just reacting to HR issues and start being proactive. This approach helps us spot who is at high risk of burnout and figure out how to optimize schedules so we can get more tasks finished without burning everyone out.
 
# 2 Data selection
This dataset is sourced from Kaggle (Aryan Mishra, 2026). The author chose this dataset because it captures the real, day-to-day reality of working from home. Instead of just looking at basic performance numbers, this data connects what employees are actually doing with their final results. It tracks the small details of a typical workday—like how many meetings people are stuck in, how often they are jumping between different apps, and how much time they spend staring at screens—while also factoring in human elements like sleep and feeling lonely.
The author's interest in this topic is personal. During the COVID-19 pandemic, the author experienced the sudden shift to remote work firsthand and struggled with a deep sense of isolation. That period of being stuck at home made the author realize how much loneliness and a lack of social connection can drain your energy and mess with your ability to get things done.

# 3 Structure
## 3.1 Strategic Business Problem Definition
When it comes to digital based companies, the biggest issue isn't just "productivity" - it’s that they are losing their best work because of high intensity work culture. Management usually assumes that the more work hours spent, the more work get done. However, the data shows a complex, non-linear relationship between work intensity and output. According to Sonnentag (Sonnentag, 2018a), “high-intensity" environments without recovery periods lead to a sharp decline in cognitive performance and task completion.
From a corporate standpoint, the "burnout crisis" isn’t just an HR concern—it’s a major drain on the budget. When employees are pushed past their limit, they often resort to "quiet quitting," where they stay on the payroll and collect full benefits while doing the bare minimum because they’re simply too drained to care. Bryant and Allen (Bryant and Allen, 2013) highlight in the Human Resource Management Review that these "withdrawal behaviors" often cost organizations more than direct turnover. This inefficiency eats into profit margins, but the alternative is even more expensive: the cost of recruiting, onboarding, and training a replacement is significantly higher than keeping an existing team member happy. In fact, research by Boushey and Glynn (Boushey and Glynn, 2012) confirms that replacing highly skilled staff can cost over 200% of their annual salary. Ultimately, the companies that thrive will be the ones that treat sustainability as a competitive advantage, saving a fortune on hiring costs by holding onto top talent.
Machine Learning (ML) gives management the tools to get ahead of this problem before it impacts the bottom line. By tracking and turning daily work habits into measurable data points, managers can finally see the hidden patterns that separate top performers from those at high risk of crashing. Instead of relying on gut feeling, ML models can pinpoint exactly which variables - like a spike in meetings or a drop in sleep - are hurting output. It allows leadership to estimate the specific impact these factors have on each person’s performance, transforming "burnout" from a vague worry into a manageable metric. This shift allows for a more personalized management style where workloads can be adjusted in real-time to keep productivity high and turnover low.
## 3.2 Dataset overview
	The dataset used for this research is a solid collection of 2,000 records, tracking 150 employees over a 90-day stretch from the start of January to the end of March 2026. It is completely clean with no missing info, making it ready to go for machine learning right away. The data is built around 14 different features that look at both what people are doing (behavior) and how they are feeling (psychology). The burnout risk distribution is divided at 45% Low, 40% Medium, and 15% High risk.

### 3.2.1 Behavioral Variables
These are objective numbers usually pulled from computer logs or tracking software.
•	user_id: A unique code assigned to each of the 150 employees to track their specific data over time.
•	day_type: Identifies whether the record belongs to a weekday or a weekend.
•	work_hours: The total amount of time an employee spent active and logged into their work systems.
•	screen_time_hours: The actual duration of time the employee spent looking at a digital display.
•	meetings_count: The total number of virtual meetings or video calls attended in a single day.
•	after_hours_work: A binary indicator (0 or 1) showing if work was performed outside of standard business hours.
•	app_switches: A count of how many times an employee moved between different software applications or windows.

### 3.2.2 Psychological Variables
These represent the internal and physical state of the employee, often gathered via self-reporting or wellness tracking.
•	sleep_hours: The total hours of rest an employee received prior to the workday.
•	breaks_taken: The number of times an employee stepped away from their workstation for a rest period.
•	isolation_index: A numerical score, based on the UCLA Loneliness Scale, measuring how socially disconnected an employee feels.
•	fatigue_score: A rating from 0 to 10 that measures an employee's level of mental and physical exhaustion.
•	burnout_score: A numerical value representing the total stress and exhaustion load on an employee.
•	burnout_risk: A categorical label - Low, Medium, or High - used to classify the severity of an employee's burnout level.
