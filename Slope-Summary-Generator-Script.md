The end use data of the water surface scanner is not individual distance measurements. We need the slope in various regions of interest. Additionally, we want to use the two nearest surface scans, one of dry and one of water, to get the water depth.

Throughout the duration of the experiment, there will be multiple groups that need to be processed together. To make this work effectively, there need to be some assumptions. If the assumptions change, we'll likely need to make code changes.

## Initial Assumptions

- A '_dry' tag appended in the filename is necessary to determine if the file is a dry scan or not.
- The entire length of the flume will be categorized (regions of interest) and an use ranges to define them
- The data will be aggregated into the following:
      1. average slope in each region of interest
      2. average slope for the whole flume
      3. one summary file will be created using the valuable statistics as the columns and the rows will be each run
- the data folder will only contain data generated from the scanner