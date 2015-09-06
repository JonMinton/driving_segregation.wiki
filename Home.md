# Suggested manuscript structure


# Introduction
* Driving licence register data shows a smaller proportion of young people have driving licences in the UK than in earlier generations. 
* Explanation for this include ICTs: younger adults using ICTs instead of travelling to meet people face to face, wanting to use ICTs continually, and so finding the opportunity cost of driving greater, because people can't text and drive, and so the desirability of learning to drive lower.
* Related to this could be increasing university education, meaning young adults spend more of their formative years in cities with nearby amenities, using public transport, walking, cycling, and so realise that driving is unnecessary, and don't drive. 
* If true such a trend is broadly positive for society, not least because cars are an expensive and quickly depreciating asset, and in service sector economies such as the UK vehicle emissions tend to be the main cause of air pollution, a major cause of amenible mortality and morbidity. 
* Using records from the BHPS from 1991 to 2009, we show that this fairly optimistic conclusion about reduced driving licence uptake being largely elective, a matter of changing societal preferences, is likely to be false. 
* This is because, although the BHPS shows the same general trend as DVLA driving licence posession, it also allows further disaggregation of these results by socio-economic characteristics. 
* In particular, we focus on highest educational qualification, a strong indicator both of parental household income for younger adults, and earning potential for older adults. By disaggregating the results by highest qualification and gender, we find strong evidence that the overall pattern in driving licence ownership is less likely to be due to the elective factors of changing preference, urbanisation and ICT use described earlier, and instead seems due to driving, and the process of learning to drive and passing a test, becoming increasingly unaffordable for many UK households. 
* We are concerned about the implications that decreased driving license update, and its selective patterning by educational achievement, has for spatial segregation by household income in the UK, as it suggests that the UK will become increasingly segregation by household income and wealth in coming decades. In particular, we identify complex links between these trends in driving licence uptake, and both home ownership and urban density, suggesting that the decreased affordability of both the option to drive and to own a home means that both cities and suburbs are becoming increasingly homogeneous. 

# Existing Research
* Literature on car use trends
  * Descriptive stats on main methods of travel to work
  * Changes in average distances and time spent travelling
* Literature on trends in urbanisation/suburbanisation
  * Main empirical findings UK and elsewhere
  * Economic theoretical perspectives
    * agglomeration and congestion effects
    * technological shocks - cars
    * technological shocks - ICTs and millennials
    * Spatial mismatch hypotheses
    * household budgeting perspectives
      * if driving and car ownership is a large percentage of a household's budget then this constraint may lead only one person in the household to drive 
      * gender inequality implications of this
  * Built environment perspectives e.g. new urbanist movements and cycle/pedestrian/car friendly trade-offs


# Methods 
## Data
* Using BHPS from 1991 to 2009
    * A cross-sectional household panel survey
    * representative sample of UK households in 1991, decreasingly so since due to non-random attrition
    * however it is well suited to looking at cohort effects as individuals uniquely identified across waves and tracked; many questions are asked consistently wave on wave.
    * Also effective at looking at trajectories of different types of household and individual over time, and so understanding these trajectories within each group, as well as the overall and changing composition of these groups over time, means the BHPS data can be reweighted to produce composite estimates for the changing population.
    * All individuals in all households originally selected are tracked through time where possible, even if they move households. This means the cohorts presented are largely true cohorts, rather than the products of selective entry/withdrawal to the BHPS. (However other people that original panel members join in new households are also included so these are not entirely true cohorts.)

## Data vis
* Lexis surface visualisation
  * Shows age period and cohort effects 
  * faceted/tiled by sub-groups

## Modelling
* Exploring household influences
  * does one partner passing a driving test affect probability of other partner driving?
  * does having a child affect probability of non-licence holders learning to drive, and non-car owners getting a car?
* How does household income change over time for different groups?

## Variables 
* Highest educational qualification was derived from the variable ISCED

# Results

## Driving licence holding 

### Level plot of total proportion holding a driving licence by age and year 

![level plot of total proportion holding a driving licence by age and year](https://raw.githubusercontent.com/JonMinton/driving_segregation/master/figures/levelplot_propdrive_overall.png)

Figure xxx shows the proportion of all adult BHPS respondents, from 1991 to 2009, who possess a driving licence, in each year and for each single age in years from 17 to 80 years. The shades of the level plots indicate the proportions, with purples indicating proportions close to 1.0, dark blues indicating proportions closer to 0.8, and cyans indicating proportions around 0.6.

The way the information on driving licence holding was elicited in the BHPS changed after the second wave. In
 the first wave, a question was explicitly asked about whether someone has a driving licence; a further follow-up question was then asked of those with driving licences about whether they had access to a car. From the third wave , a single question asked on whether people had access to a car: the possible responses to this were 'yes', 'no', or 'does not have a licence'. We have coded both 'yes' and 'no' responses as implying that the respondent possess a licence, although we can see from the vertical banding in the level plots that the change had a systematic and substantial effect on the values, leading to substantial increases in the proportion appearing to have a driving licence. There are a number of possible reasons for this: by changing from a staged or two part question to a single question, in which the answer to the first question, on driving licence holding is implicitly assumed, some respondents who did not possess a driving licence may have chosen to say simply that they do not have access to a car, than they were unable to drive, to avoid admitting to a 'failure' to be able to do something that the interviewer appears to assume they should be able to do. Similarly, some respondents may have found it hard to work out that the correct response for a non-licence holder should be 'does not hold a licence' rather than 'does not have access to a car'. A third explanation for the difference from the third wave onwards could be that a substantive proportion of respondents drive a car without a licence, and so would prefer not to state that they did not have a licence if a car is clearly visible on their drive. 
Overall, it is apparent that the changes in the questions used is likely to lead to an over-estimation of driving licence holding amongst BHPS respondents. However, such a bias is at least consistent across BHPS waves, and so at least consistent for all years from 1993 to 2009, and so subsequent changes in proportions are likely to represent genuine changes in the respondents' characteristics rather than artefacts of the survey methodology.

Despite the proportions holding driving licence likely to be over-staged from 1993 onwards, the overall pattern of younger adults not learning to drive has been increasing since the early to mid 1990s. This is broadly the pattern identified through analysis of driving registration, and so the trends in the results, if not the precise proportions, appears to track changes in UK driving licence uptake fairly well. There appears to be something between an age and cohort effect combination in this pattern, with a reduction of teenagers and people in their late teenage years holding driving licences from the early/mid 1990s, but then something of an (age-based) 'catch up' in the proportions when people enter their mid to late twenties. This could reflect an issue of driving licences becoming less affordable, as both the costs of lessons, and the costs and difficulty of tests has increased over this period. Because of this, less wealthy households may have been less able to afford for their young adult children to learn to drive, and it is only once these children form households, and get jobs, of their own that the cost of learning to drive becomes affordable again. An alternative to this 'means' based explanation for the 'catch up' in driving licences for new cohorts from their mid twenties is a 'needs' based explanation, as once new households are formed young children tend to follow, the lives and logistics of adults in the household become more complicated, and there is greater need to be able to travel for work, shopping, and school purposes. Because of the longitudinal panel nature of the BHPS, these competing explanations can be explored further, although that is outside the scope of the present paper. 


### Level plot of total proportion holding a driving licence, by gender

![level plot of total proportion holding a driving licence, separated by gender](https://raw.githubusercontent.com/JonMinton/driving_segregation/master/figures/levelplot_propdrive_sex.png)

Figure xxx shows the proportion of respondents holding driving licences bye sex. We can see a stark difference in terms of the proportion of males and females of the same ages, and of the same years, who learn to drive and possess a driving licence. By looking at and comparing the top halves of the figures, we can see that historically males were much more likely to possess a driving licence than females, with licence holder proportions around 0.9 to 1.0 for males, and perhaps around 0.5 to 0.7 for females. We can also see the effect of how the BHPS question was asked for both sexes, suggesting this artefactual effect is not strongly mediated by sex. 


It appears that the cohorts aged between around 20 and 35 years of age in 1993, implying birth cohorts born from the late 1950s to the early 1970s, were more alike in terms of male and female driving licence possession than earlier generations, likely reflecting greater gender equality in other domains too. For these cohorts, female driving licence holding rates rose closer to male rates, rather than the male rates falling to the earlier female rates.  

For younger cohorts, such as those born from the early 1980s onwards, there is also evidence of high parity between the sexes in terms of driving licence possession, due to driving licence rates falling concurrently for new cohorts from around 1995 onwards. This is evident by the blue/green triangle in the bottom right corners of the figures. However, though driving licence uptake for the cohorts born around and after 1980 is lower than that for previous cohorts, it still appears that the majority of the cohort possesses a licence, except for female teenagers whose licence proportions look to be around 0.4 to 0.5, as indicated by green rather than blue or cyan coloured cells.



### Level plot of total proportion holding a driving licence, by gender and also by highest educational qualification

![level plot of total proportion holding a driving licence, tiled by gender and highest educational qualification](https://raw.githubusercontent.com/JonMinton/driving_segregation/master/figures/levelplot_propdrive_sex_qual.png)

Figure XXX further subdivides the results by highest educational qualification, as well as by sex. Because there are fewer observations within each category, there are a number of cells with no observations to populate them, and as a result these are blank. By subdividing the data more ways, each of the six subfigures is of course based on fewer observations, leading a matrices of cells which have a 'noisier' and more 'speckled' appearance than the previous figures. However, despite more missing and 'noisy' cells, a number of trends are still clear.

Overall, we see a complex but strong interaction between sex and highest educational qualification. We can either think about highest educational qualification moderating the effect of sex on the outcome, or alternatively sex moderating the effect of highest educational qualification on the outcome. For now, we suggest thinking about the highest educational qualification as moderating the effects of sex on driving holding rates rather than the other way around, because the influence that education can have on gender equality in this and other domains is itseomf something of substantive importance. 

Thinking about the data this way, we can see that further non-vocational education has the effect of all but eliminating any gender differences in driving licence uptake. Conversely, we can see the greatest differences by gender in the group with the lowest educational achievements - no further education. 

Looking at the middle row, further vocational, we see the cohort effect discussed previously, of females, aged between 20 and 45 in 1993, possessing driving licences at rates that were similar to males from the same cohorts. By looking further at this second row, we can also see that after the early to mid 1990s, there was a sharp reduction in the proportion of new adults both sexes possessing a driving licence. In particular, we see this for people aged in their late teens to early twenties. For both sexes, we then see a 'catch up' in the driving rate proportions in later years, from around the age of 25 years onwards, although not quite to the levels of people of the same age from earlier cohorts. 

If we now turned to the bottom row, those with no further education, we can see that the gender differences in the proportions possessing a driving licence are greatest. The catch-up in female driving licence holding which led to gender parity for the 1950 to 1970 cohorts with some further vocational qualifications (middle row) was not evident for females compared with males with no further education. 

Historically, the majority of males with no further educational qualifications possessed a driving licence; looking at the colours of the cells, we can see that even in the sex/qualification group with the lowest driving licence update, the proportions have historically been over 50%. For females they have been around 50 to 75%, and for males around or over 90%. However, for both sexes in the lowest further educational group the rates have fallen from the mid 1990s onwards, dropping to around 70%-75% for males, and to slightly less than 50% for females. Unlike for the further vocational row, where for both males and females there is some evidence of 'catch up' in driving rate from the mid twenties onwards, there is no similar clear pattern of catch up for males and females in the no further educational group. 

This perhaps provides evidence that the costs of learning to driving have become increasingly unaffordable for those with no further qualifications compared with those without further qualifications in previous generations. 


## Tenure

 


# Discussion
