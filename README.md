# azure-assessment-repo
## Overview
This project implements assessment from session 11 

## Linked service
LS_azure_assessment - Created and tested the connection. 
Screenshot attached


## Datasets

 - `ds_source` - Points to raw/hotel.csv
 - `ds_sink` - points to bronze folder
 
 Attached screenshot for only hotel file being copied to bronze folder

## Copy pipeline
`copy_data_pipeline` - Attached screenshot for only hotel file being copied to bronze folder

## metadata pipeline
`ds_raw_folder` - Points to raw folder to get all the files present in it
`get_metadata_pipeline` - attached screenshot of output showing childlike result of all 3 files - bookings.csv, customers.csv, hotels.csv


## Optional stretch activity
Used following dataset -
`ds_raw_folder` - Points to raw folder to get all the files present in it. Used in get metadata
`ds_raw_parametrized` - Points to raw folder and added a parametrized value for files so it can be iterated. Used as a source in copy data 
`ds_stretch_activity_folder` - Points to strech_activity(output) folder to copy all the files present in raw folder. Used as sink in copy data

pipeline follows as -
`get metadata` -> `for each` -> `copy data(inside for each)`

Attached screenshot for all files being copied to strech_activity folder

