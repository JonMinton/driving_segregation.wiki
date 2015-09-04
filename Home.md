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

Figure xxx shows the proportion of respondents holding driving licences bye sex. We can see a stark difference in terms of the proportion of males and females of the same ages, and if the same years, who learn to drive and possess a driving licence. In particular, we can see that historically possessing a driving licence was much more typical for males in the UK than for females, much more an established pattern of male than female behaviour. This is evident from looking at the top halves of each of the sub-figures. We can see that, at older ages, females have consistently heard a lower proportion of driving licence holding than males of the same age in the same years, with licence holder proportions around 0.9 to 1.0 for males, and perhaps around 0.5 to 0.7 for females. We can also see, very strongly for both genders, the effect that changing the question wording had on the current proportion of people holding a driving licence, suggesting that this artefactual effect is not strongly mediated by sex. this may be a very selection that large proportions of older cohorts did not learn to drive uh, but still drove, compared with younger cohorts. It may also be a an effect of changing of interpretation come up with.
It appears that the greatest charities between males and females, in terms of portions learning to a who possess driving licences on there are others cohorts who were approximately between the ages of 20 am 35 years olds in 1993, he received the greatest levels of Female 2 portions of respondents who hold driving licences. persons aged between 20 and 30 58 n 1993 would have been Born between Is it been born between the late fifties and the early 1970s. With those that the UK was in many ways a more equal Society over this period than in subsequent decades. It is interesting to reflect on the sets of the other ways that's ur increased opportunity for both genders is early years may have influenced this greater equality in driving between the sexes, which was not observed in earlier or later epochs. 

It appears it could also be argued that there has been greater clarity between the sexes, in terms of this measure, if more recent years and for younger cohorts comma. this is not because of females increasingly learning to drive and processing driving licences, but because of males being less likely to process a driving licence. it appears from this speaker that's the reduction in lip proportions learning to drive by cohort may have begun with females in the early 1990s and then spread increasingly to males. There is, as with the overall figure comma evidence of a catch up in the proportion of males learning to drive staying til their mid twenties, rather than females. This is evidence by the bottom right corner of the female levelplot having more of a triangle repairs, where is the mail has more Mayall bottom right quadrant it's more of a truncated triangular pattern, as if cut off as if the patterns of blue are cut off at this age at the age of 18 20 s.

### Level plot of total proportion holding a driving licence, by gender and also by highest educational qualification

![level plot of total proportion holding a driving licence, tiled by gender and highest educational qualification](https://raw.githubusercontent.com/JonMinton/driving_segregation/master/figures/levelplot_propdrive_sex_qual.png)



Seekers xxx serviced subdivides the results buy highest educational qualification Kama as well as by sex. Because there are fewer observations within each category, the number of cells with no observations comet leading to Blacks. the smaller sample size within each cell also leads to a slightly noisier and more speckled appearance to some of the Seekers. However general patterns and differences between the facetsStill easy to dessert.

Overall, we see e complex but strong interaction between 6 and highest educational qualification, which has ramifications for the attraction between. Which has occasions for the effect that educational qualification has on gender equality of opportunity in this domain. If particular, we see that for those with the highest group of qualifications highest level of qualifications, further non vocational qualifications gonna there is very little evidence of gender inequality in terms of this outcome. However if we look at the two other educational qualification levels, Thursday vacation and no further education, we see much stalker differences between the sexes. We also see a much greater difference from the first two waves to subsequent waves, as a result of changes in how the variables in the system. Looking at the middle row colour further vocational comma we see the cohort effect discussed previously, of females who is in 1993 for approximately between the age ages of 20 and 45, having patterns having levels of driving proportions learning to drive, that one more like those of males of the same age, and in the same year. This cohort is slightly disco Vuitton uh huh emails with high driving proportions is ur because over a wider is a tree than overall in the previous figure. By looking further at this second row, we can also deserve that after the early to mid 1990s, there was a sharp reduction in the proportion of males and femalesPossessing a driving licence, from the ages of 19 or 18, up to the early 20s. For both males and females there is a catch up of the proportions learning to drive at this later age.

If we now turned to the bottom row, those with no further its education, we can see that the gender differences in the proportions possessing a driving licence are greatest. Although there is some evidence that's females with no qualifications uh. I Max those with no further Ed qualifications the proportion of Savills sissy driving licences, from 1993 onwards, has been around 55 to 75% for most age groups from 30 onwards. By contrast, the proportions of males with no further qualifications learning to drive off, or at least driving, is within 92% region. Or at least this was the historical situation.

From the mid 1990s onwards, or perhaps a few years before, there has been a reduction in the proportion of new young adults learning to drive common for both sexes. unlike for middle row, further vocational, there is less evidence of catch up in the proportion of the song of the new cohorts learning to drive, the haps indicating thatResult of lowering links comma and hire driving test costs, the option of learning to drive remains serve reminds Out of Reach for this group, 

## Tenure

 


# Discussion
