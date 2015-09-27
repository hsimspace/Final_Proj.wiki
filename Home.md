Welcome to the Final_Proj wiki!
R code

training_test <- read.table("./data/UCI HAR Dataset/train/X_train.txt")

test_set <- read.table("./data/UCI HAR Dataset/test/X_test.txt")

## Adding another column to identify each data set

training_test$id <- "Training"

test_set$id <- "Testing"

## Set features as the name of merged data
colnames(merged_data) <- new_labels[, 1]

## Change the last column name
colnames(merged_data)[562] <- "id"

## SElect the column that must be extracted 
pat <- c("mean")
mean_pattern <- grep(pat, colnames(merged_data))

pat <- c("std")
std_pattern <- grep(pat, colnames(merged_data))

## Combine the two patterns 
col_selected <- c(mean_pattern, std_pattern)

## Sort col_selected
col_selected <- sort(col_selected)

## Create a new data set with the selected columns 
final_dataset <- merged_data[, c(col_selected, 562)]
str(final_dataset)

## Create step4_dataset from final_dataset
step4_dataset <- final_dataset

## Rename the columns of step4_dataset
step4_labels <- read.csv("./data/proj_tidy_labels.csv")


