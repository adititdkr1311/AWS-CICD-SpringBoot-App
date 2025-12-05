# AWS-CICD-SpringBoot-App

# Build automated AWS CodePipeline and deploy microservice to AWS ECS

On AWS

  Steps:

- create new pipeline (AWS CodePipeline)
   - choose build custom pipeline

- source : Use github
   - connect aws account with github account creating a new connection

- select webhooks as trigger point

- build stage (AWS CodeBuild) : call buildspec.yml file

- deploy stage (AWS CodeDeploy) : ECS

===============================
# Build stage

-- buildspec.yml
   - login to ECR 
   - build app using maven
   - package to docker image
   - tag image with both latest + unique build ID
   - push image to ecr
   - create imagedefinitions.json file to tell ECS which new image to use.
