The code relies on a **global.R** settings file, and the **travel_crosstab.R** that does the number crunching.

## global.R
This is the file you most likely will want to change. [https://github.com/psrc/travel-studies/blob/master/2019/story_maker/global.R](https://github.com/psrc/travel-studies/blob/master/2019/story_maker/global.R)

You can point to different years of data by changing where the code is pointing to the fields and identifying the correct weight names. If you would like to use data that is not yet in Elmer, you can write a function to pull the data from xlsx or csv from file locations on the network.

dbtable.household <- "HHSurvey.v_households_2017_2019"
dbtable.day <- "HHSurvey.v_day_2017_2019"
dbtable.vehicle <- "HHSurvey.v_vehicle_2017_2019"
dbtable.person <- "HHSurvey.v_persons_2017_2019"
dbtable.trip <- "HHSurvey.v_trips_2017_2019"
dbtable.variables <- "HHSurvey.data_explorer_variables"
dbtable.values <- "HHSurvey.v_data_explorer_values_2019" #"HHSurvey.data_explorer_values"

hh_weight_name <- 'hh_wt_combined'
hh_day_weight_name <-'hh_day_wt_combined'
trip_weight_name <- 'trip_wt_combined'

table_names <- list("Household" = list("weight_name" = hh_weight_name, "table_name" = dbtable.household),
                    "Day" = list("weight_name" = hh_day_weight_name , "table_name" = dbtable.day),
                    "Vehicle" = list("weight_name" = hh_weight_name, "table_name" =dbtable.vehicle),
                    "Person" = list("weight_name" = hh_weight_name , "table_name" = dbtable.person), 
                    "Trip" = list("weight_name" = trip_weight_name, "table_name" = dbtable.trip))
