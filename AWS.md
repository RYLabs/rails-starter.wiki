# Overview

This template provide as set of tools that makes it easy to get your app running on Amazon Web Service.

# Deploying to AWS
To deploy to AWS, we use Amazon's Cloud Development Kit (CDK). The CDK project is in the `/infra` directory. The script will do the following:

1. Setup a RDS PostgreSQL database
2. Setup a Rails Application in Elastic Beanstalk
3. Setup a CodePipeline so changes pushed to git will be automatically deployed.

## Setting up CDK Project

### Configure Script
First, edit CDK application script [infra/app.ts](https://github.com/RYLabs/rails-starter/blob/master/infra/bin/app.ts), following the instructions in the script to match the needs of your environment.

### Setup CDK Project
```bash
# Install the AWS CDK CLI
npm install -g aws-cdk

# Change into the directory
cd infra

# Install the CDK project dependencies:
yarn install --cwd $(pwd)
```

### Setup Github Credentials
In order for CodePipeline to pull your latest changes from Github, a Github personal access token must be created and stored in AWS secrets manager. The script expects the token to be stored under the key `<app><Env>GithubOAuthToken`, where the secret value is a JSON document with a field the same name as the secret key. Here an example of how to create a secret using the AWS CLI:

```shell
aws secretsmanager --name myappProdGithubOAuthToken --secret-string '{"myappProdGithubOAuthToken": "mygithubaccesstoken"}'
```

### Setup AWS Credentials
Finally, in order to deploy to your AWS environment, you'll need AWS credentials. You can set them as environment variables `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.

Alternatively, if you're using AWS profiles you can specify the profile in the `cdk` command:

```shell
# unfortunately, the cdk command does not support AWS_PROFILE
cdk <command> --profile <profile name> <options>
```

## Using the CDK project to deploy to AWS

```shell
# list all available stacks
cdk list

# deploy a specific stack
cdk deploy <stack name>

# destroy a specific stack
cdk destroy <stack name>
```

## Setting up Pre-requisites

For the deploy script to successfully run, it needs to be configured with a VPC and RDS database instance. Creating this is outside the scope of the script because:

- **VPC:** Amazon limits accounts to 5 VPC per region, so this resource will likely be shared across applications.
- **RDS:** Resources that stores data like RDS by default has delete protection, making this resource very difficult to rollback in the CDK script.

Having said that, in `app.ts` we do provide an example of how to create an RDS and VPC stack for use with the app in comments. We recommend you use these as one time scripts, and comment out when done.

# Working with AWS

Occasionally, to troubleshoot issues in deployment environments, you'll need access to the server. The CDK script will have setup the servers so you can connect to them using Amazon's Session Manager.

TODO: Add instructions to adding users to session group

## Setup

- Install the [AWS CLI](https://aws.amazon.com/cli/)
- Install the [Session Manager Plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html)
- Setup AWS credentials
- Install [jq](https://stedolan.github.io/jq/)

## Usage

To connect to a server (depending on your Elastic Beanstalk setup, there could be more than one):

```shell
./bin/ec2-session <environment>

# If successful, you'll be dropped into a shell on one of the servers. First you'll need to sudo to root:
sudo -i

# To access the Rails project:
cd /var/app/current
```