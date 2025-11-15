# Mental Health in Tech Industry in years 2014-2019 (w/o 2015)

## Dataset
Dataset was download from https://www.kaggle.com/datasets/anth7310/mental-health-in-the-tech-industry
The original data supplier is Open Sourcing Mental Health (OSMH) non-profit corporation which provide an access to the survey - (Open Source Mental Illness - OSMI) and collect data over the whole year. Later OSMH share the data and basic report.
More about OSMH under: https://osmhhelp.org/research.html

Data was collected by Non-probability Sampling methods in 5 web surveys in years 2014, 2016, 2017, 2018 and 2019.
Each survey measures and attitudes towards mental health and frequency of mental health disorders in the tech workplace. The survey collected answers for 105 questions.

The survey is anonymous and have no restriction regarding number of surveys taken by the users. No specific sampling approaches have been implemented. According to OSMH "This survey is for everyone working in tech, not just those who have a mental health issue.".

In fact, there is no control who is taking part in the survey so the results can not be put on wider population.

## Data cleaning
The raw data was processed beforehand using Python, SQL and Excel for cleaning and manipulation by data supplier.

Steps involved in cleaning were:
- Similar questions were group together
- Values for answers were made consistent (ie 1 == 1.0)
- Fixing spelling errors

## Sociodemographics
Visualizing age and gender distributions and responder's nationality
## Exploratory Data Analysis
Focusing on diagnosed cases and checking whether different factors may have an influence on mental health among Tech workers
Answering on questions:
- What is the percentage of mentally ill tech workers?
- Does company size has an influence on tech workers mental condition?
- Does job position influence on mental condition in tech industry?
- Does working mode (remote, hybrid, on-site) influence on mental condition?
- What are 3 the most common mental disorders among Tech workers (responders) and their prevalence rate (with confidence interval)?
## Comments about sampling method
The survey supplier did not take any specific sampling approach (Non-probability sampling method). Conclusions can not be put on wider population because of sampling bias:
- **Exlusion bias** - only english speaking people may took part in the survey. The survey was spread mainly in USA and other Western countries which was documented on the map plot. Also, online version of the survey, might have influence on age bias among responders (less elder responders).
- **Self-selection bias** -  because of the fact that survey provider is "dedicated to raising awareness, educating, and providing resources to support mental wellness in the tech and open source communities" there is a higher chance that responders with mental health problems will take part in the survey.

Additional proves for sampling bias bring the age distribution among responders which differs significantly from the ideal Bell Curve.
## Suggestions for further improvement
Further EDA might also include:
- Showing changes over time:
    - plotting trends over years
    - providing prevalence of mental illnesses plot with yearly distinctions
    - comparing answers on these questions (32: Have you had a mental health disorder in the past?; 33: Do you currently have a  mental health disorder?) and how it changed after getting a job in tech industry
- Making an argument if responders who had mental illness in their family are more likely to have one. Testing hypothesis using statistical tests
- Comparing features and check correlations eg. is there correlations between gender and mental illness diagnosis. Does males or females have higher risk for mental health problems in the surveyed population?