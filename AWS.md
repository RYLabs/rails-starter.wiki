# Overview

This template provide a script to simplify deploying a Rails application to AWS. The AWS CDK project is in the `/infra` directory. The script will do the following:

1. Setup a RDS PostgreSQL database
2. Setup a Rails Application in Elastic Beanstalk
3. Setup a CodePipeline so changes pushed to git will be automatically deployed.

# Setup

First, edit CDK application script [infra/app.ts](https://github.com/RYLabs/rails-starter/blob/master/infra/bin/app.ts), following the instructions in the script to match the needs of your environment.

```bash
# Install the AWS CDK CLI
npm install -g aws-cdk

# Change into the directory
cd infra

# Install the CDK project dependencies:
yarn install --cwd $(pwd)
```

# Usage

Deploy the application: `cdk deploy`

