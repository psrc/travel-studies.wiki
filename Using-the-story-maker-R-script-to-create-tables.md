_tldr version_

1. Clone or the code here: [https://github.com/psrc/travel-studies/tree/master/2019/story_maker](https://github.com/psrc/travel-studies/tree/master/2019/story_maker)
2. Create a file like this template and fill in the variables you want: [https://github.com/psrc/travel-studies/blob/master/2019/story_maker/telework.R](https://github.com/psrc/travel-studies/blob/master/2019/story_maker/telework.R)

# What is the Story Maker Script?

The story maker script allows you to create one, two, or three dimensional tables using fields from the household travel survey. It is built for people with at least an introductory to intermediate knowledge of both travel survey and R. The code connects to data of your choosing, but currently is set to the 2017/2019 data on Elmer. It takes care of any weighting or joining for you.  You simply feed in where you want the tables to output, where the code is running, and which data items you want to summarize. It uses similar functions from the Shiny App Data Explorer, but you don't need to click through so much to get what you want; you can just type.

## Where is the code?
The code is part of this repository: [https://github.com/psrc/travel-studies](https://github.com/psrc/travel-studies)
To get started, clone or download the repository.
The code for story making specifically is in this directory: [https://github.com/psrc/travel-studies/tree/master/2019/story_maker](https://github.com/psrc/travel-studies/tree/master/2019/story_maker)

## What software do I need to run this script?

You need R installed, and it is recommended to use RStudio to help you navigate the code. The code uses the following libraries: data.table, tidyverse, DT, openxlsx, odbc, DBI.

## How do I use the script?
1. Create an R project in the local directory where you have downloaded the code that originages here: https://github.com/psrc/travel-studies/tree/master/2019/story_maker
2. Make a new .R file to do your work. At the top of the file, source these two .R files:
  
source('global.R')
source('travel_crosstab.R')

3. In this .R file, next set the directories where you are running the code, for example:

#where you are running your R code

**wrkdir**<- "C:/Users/SChildress/Documents/GitHub/travel-studies/2019/story_maker"

#where you want to output tables

**file_loc**<- 'C:/Users/SChildress/Documents/HHSurvey/race_story'

4. Start summarizing!

I've created a simple template here you can use if you'd like.
For your ease of use, I have checked in the codebook here: [https://github.com/psrc/travel-studies/blob/master/2019/story_maker/Combined_Codebook_022020.xlsx](https://github.com/psrc/travel-studies/blob/master/2019/story_maker/Combined_Codebook_022020.xlsx)

There are two functions that you can use: 
**summarize_simple_tables** and **summarize_cross_tables**

## summarize_simple_tables

_function input:_ a list of variable names from the survey

_function output:_ a set of single dimension tables in csv form to your output directory that includes, sample counts, weighted estimates, shares, and margin of error

_example use_: 

race_data <-c('race_category')


summarize_simple_tables(race_data)

_example output (partial because the table is big):_

|    | How often telecommutes | sample_count Region | estimate Region  | share Region       | hhid Region | in Region            | MOE Region         | N_HH Region | total Region    | estMOE Region    | sample_count Seattle | estimate Seattle | share Seattle      | hhid Seattle | in Seattle           | MOE Seattle        | N_HH Seattle | total Seattle    | estMOE Seattle   |
|----|------------------------|---------------------|------------------|--------------------|-------------|----------------------|--------------------|-------------|-----------------|------------------|----------------------|------------------|--------------------|--------------|----------------------|--------------------|--------------|------------------|------------------|
| 1  | 1 day a week           | 520                 | 113374.259314765 | 0.0582333464715612 | 495         | 0.000110792371374312 | 0.0173149336339523 | 495         | 1946895.8283229 | 33710.3720596296 | 292                  | 28606.0886711888 | 0.102371825076877  | 278          | 0.000330546167292468 | 0.0299076276616451 | 278          | 279433.219537766 | 8357.18468623026 |
| 2  | 2 days a week          | 236                 | 67848.6152580758 | 0.0348496382143477 | 228         | 0.000147522547941565 | 0.0199799825523841 | 228         | 1946895.8283229 | 38898.9446812009 | 115                  | 8782.51204210112 | 0.0314297350065572 | 109          | 0.000279283548293347 | 0.0274908760095146 | 109          | 279433.219537766 | 7681.8639912522  |
| 3  | 3 days a week          | 111                 | 28528.3593085256 | 0.0146532541153476 | 109         | 0.000132463635405308 | 0.0189327734100857 | 109         | 1946895.8283229 | 36860.1375706787 | 68                   | 7924.19879756404 | 0.0283581129354345 | 66           | 0.000417483793426904 | 0.0336113311564424 | 66           | 279433.219537766 | 9392.12247799474 |
| 4  | 4 days a week          | 65                  | 22304.1203120341 | 0.0114562474209251 | 65          | 0.000174230797168549 | 0.0217134265584228 | 65          | 1946895.8283229 | 42273.7795851891 | 29                   | 6648.64185701527 | 0.0237933122912635 | 29           | 0.000800937606257721 | 0.0465548835888734 | 29           | 279433.219537766 | 13008.9810064448 |
| 5  | 5 days a week          | 266                 | 93152.9039995621 | 0.0478468866409797 | 234         | 0.000194690436238226 | 0.0229529341854488 | 234         | 1946895.8283229 | 44686.9718134205 | 114                  | 9444.4572308484  | 0.0337986201013296 | 103          | 0.000317051197869666 | 0.0292907573769485 | 103          | 279433.219537766 | 8184.8106365403  |
| 6  | 6-7 days a week        | 70                  | 26982.7025698519 | 0.0138593458249358 | 59          | 0.000231648548444756 | 0.0250369080220626 | 59          | 1946895.8283229 | 48744.2517822578 | 34                   | 5384.97526435472 | 0.0192710633090169 | 30           | 0.00062998964759856  | 0.0412888330683115 | 30           | 279433.219537766 | 11537.4715552357 |
| 7  | A few times per month  | 1037                | 237312.962533719 | 0.121892994520485  | 964         | 0.000111032253534558 | 0.0173336682173986 | 964         | 1946895.8283229 | 33746.8463419865 | 551                  | 39983.3936634056 | 0.143087474458282  | 506          | 0.000242319069390182 | 0.0256070587875017 | 506          | 279433.219537766 | 7155.46287988445 |
| 8  | Less than monthly      | 1331                | 289308.64950506  | 0.148599963745506  | 1194        | 0.00010596148619794  | 0.0169332345016769 | 1194        | 1946895.8283229 | 32967.2436113282 | 704                  | 52982.684407784  | 0.18960767977203   | 629          | 0.000244287134409375 | 0.0257108360986206 | 629          | 279433.219537766 | 7184.46170804536 |
| 9  | Never                  | 2647                | 920634.582270353 | 0.47287305713907   | 2146        | 0.000116152902596002 | 0.0177288651144777 | 2146        | 1946895.8283229 | 34516.2535322761 | 1207                 | 106547.209081957 | 0.381297575349865  | 1011         | 0.000233342961802353 | 0.0251283085027865 | 1011         | 279433.219537766 | 7021.68414647186 |
| 10 | Not applicable         | 423                 | 147448.673250956 | 0.075735265906842  | 347         | 0.000201727479552916 | 0.023364066488032  | 347         | 1946895.8283229 | 45487.4035782084 | 216                  | 13129.0585215476 | 0.0469846016993449 | 178          | 0.00025155645450842  | 0.0260905740605903 | 178          | 279433.219537766 | 7290.57310933928 |

## summarize_cross_tables
_function input:_ two lists of variable names from the survey, and optionally, a third list of variable names, with one variable value (for creating three-dimensional data summaries)

_function output:_ a set of two dimension tables in csv form to your output directory that includes, sample counts, weighted estimates, shares, and margin of error

_example use_: 

**2- dimensional summary**

telecommute_data <-c('telecommute_freq')
age_cat <-c('age_category')
summarize_cross_tables(age_cat, telecommute_data)

**3- dimensional summary**

#Person Race by Trip Mode by Household Income

race_data <-c('race_category')
mode<-c('mode_simple')
inc<-c('hhincome_broad')

incomes<-values.lu[variable=='hhincome_broad'][['value_text']]
for(this_income in incomes){
  summarize_cross_tables(race_data,mode,inc, this_income)
}




