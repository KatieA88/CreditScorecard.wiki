Using a Kaggle data set - API details here
https://stackoverflow.com/questions/55934733/documentation-for-kaggle-api-within-python

Note that I could only run this locally and not on the Az Compute as couldn't get my creds (kaggle.json) into the right folder

A number of ways to do this

1. Simply use the datasets GUI in ML Studio.  Good = Easy and simple to select var types.  Bad = Slow and one at a time
2. Upload to Blob storage using Azure storage Explorer to batch upload the files and then register the data sets either using the GUI, command line or python scripts.  Easiest way to bulk upload but only part of the step
3. Programmatically done which can be seen from 'import data.ipynb'.  It's a bit buggy with big file uploads but good way to programmatically set up if transferring to different devices