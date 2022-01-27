I wasted a lot of time to checked how we may import pandas or any other library in AWS lambda function. I hope readers issues/queries are resolved after reading this article.

AWS Lambda doesn't come up with all the modules in python. Hence we need to include the those modules which we are using in our Lambda function. I have broken the implementation in steps.

## STEP 1 - create a zip file with the required dependencies. 
In my case, I require Pandas, Numpy module to run my code. My lambda function is build on python 3.8 hence all the dependecies will be adjusted accordingly. Create an EC2 instance(free tier only). Download the dependencies Pandas, Numpy. For Pandas to run on Lambda, an additional support of Pytz library is also required.

### Version
https://pypi.org/project/numpy/#files
https://pypi.org/project/pandas/#files
https://pypi.org/project/pytz/#files
### Download
sudo wget <http url to the version which is to be downloaded>
### create a folder with the name python.
sudo mkdir python
###unzip the downloaded module in new folder python
sudo unzip <filename> -d <path to python folder>
###zip the python folder
sudo zip -r python.zip python

###copy the zip folder to S3 bucket
aws s3 cp python.zip s3://bucketname

##STEP 2 - Create a layer in Lambda function
create layer based on the S3 bucket

##STEP 3 - layer in lambda
use the layer created in the lambda function to import the library





