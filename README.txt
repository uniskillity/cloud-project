CLOUDTASK: A SERVERLESS TASK MANAGEMENT WEB APPLICATION ON AWS
==============================================================

Course:   Cloud Engineering
Teacher:  Arsalan Sattar
Live app: https://d3eb6jk7b18a03.cloudfront.net

GROUP MEMBERS
  Muhammad Ali (Leader)   SP24-BSSE-0087   Overall integration
  Hanif                   SP24-BSSE-0092   Cognito configuration
  Musawer                 SP24-BSSE-0101   Database and S3
  Majid                   SP24-BSSE-0089   Deployment with S3

WHAT IS IN THIS FOLDER
  1 Source Code
      frontend            The six website files stored in S3
      lambda-functions    Python code for the four task functions
      policies            S3 bucket policy and Lambda execution policy
  2 Report                Full project report
  3 Presentation          Project slides
  4 Screenshots           Architecture diagram, running app and AWS console

AWS SERVICES (region ap-southeast-2, Sydney)
  Amazon S3           cloudtask-spaqoo-2026    Stores the website files
  Amazon CloudFront   TaskApp-Distribution     Delivers the site over HTTPS
  Amazon Cognito      User pool - 62yqnt       Sign up, login and tokens
  Amazon API Gateway  CloudTaskAPI, stage prod REST API
  AWS Lambda          Four Python functions    Task operations
  Amazon DynamoDB     CloudTaskTable           Stores the tasks
                      Keys: userId (partition), taskId (sort)

API METHODS
  Method and path          Lambda function   Source file
  GET    /tasks            GetTask           get_tasks.py
  POST   /tasks            CreateTask        create_task.py
  PUT    /tasks/{taskId}   UpdateTask        update_task.py
  DELETE /tasks/{taskId}   DeleteTask        delete_task.py

HOW TO OPEN THE PROJECT
  Open the live app link, sign up with an email address, enter the code sent
  to that email, then log in. There is nothing to install.

HOW TO DEPLOY IT IN ANOTHER AWS ACCOUNT
  1. Create an S3 bucket, turn on static website hosting, and add the bucket
     policy with the new bucket name.
  2. Create a Cognito user pool with email sign in and an app client that
     allows ALLOW_USER_PASSWORD_AUTH.
  3. Create the DynamoDB table CloudTaskTable with the keys shown above.
  4. Create the four Lambda functions. Give their role the Lambda execution
     policy.
  5. Create the REST API with a Cognito authorizer, Lambda proxy integration
     and CORS. Deploy it to a stage named prod.
  6. Put the new region, user pool ID, app client ID and API address in
     config.js, then upload the frontend files to the bucket.
  7. Create a CloudFront distribution with the S3 website address as origin
     and index.html as the default root object.

CREDIT
  The application code comes from "AWS Cloud Course: Build a Real App with
  6 Cloud Services" by Rayan Slim.
  https://www.youtube.com/watch?v=rO5C4LJ-iNE
  Our work was to create and configure the AWS services in our own account,
  connect them, deploy the application and fix the errors we met.

NOTE
  The AWS account number and personal email address are covered with grey
  boxes in the screenshots.
