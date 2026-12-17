# AWS & Cloud Questions for Java Developers (consolidated from prep folder)

46 unique questions: the AWS interview post plus AWS-related questions moved out of the Spring file. The number in brackets is how many sources raised it. No answers.

## Compute (EC2, Lambda) (7)

1. What is Amazon EC2?
2. How do you deploy a Spring Boot app on EC2?
3. What is Auto Scaling and how does it work?
4. How do you handle high traffic in AWS?
5. What is AWS Lambda?
6. How does Lambda integrate with Java?
7. When will you use Lambda vs EC2?

## Storage (S3, EBS) (6)

1. What is Amazon S3?
2. How do you upload files to S3 using Java?
3. What is a pre-signed URL?
4. Difference between S3 and EBS?
5. Explain how you built a Spring Boot microservices hospital system with JWT, S3, email and Spring AI (MedSync project).
6. How did Spring Batch jobs authenticate with AWS (S3 / infrastructure), and what security risks did this introduce?

## Networking & Security (VPC, IAM) (12)

1. How do you store AWS credentials securely in a Java application? [2]
2. What is IAM and how do you secure your Java app using IAM roles?
3. Difference between IAM User vs Role?
4. What is Elastic Load Balancing and why is it used?
5. What is API Gateway?
6. What is IAM role?
7. How do you secure APIs in AWS?
8. What is VPC?
9. Difference between public and private subnet?
10. How do you configure an Amazon S3 client in a Spring Boot application, including credential management and environment-specific configuration? [2]
11. Explain secret management (HashiCorp Vault, AWS Secrets Manager) for Spring Boot apps.
12. Why should secrets be kept in Vault or AWS Secrets Manager rather than in Spring Boot properties files?

## Databases & Messaging (RDS, DynamoDB, SQS, SNS) (9)

1. What is Amazon RDS?
2. Difference between RDS and DynamoDB?
3. What is Amazon DynamoDB?
4. When will you choose DynamoDB over RDS?
5. How do you connect Spring Boot with RDS?
6. What is Amazon SQS?
7. What is Amazon SNS?
8. Difference between SQS and SNS?
9. How do you implement async processing in Spring Boot using SQS?

## Deployment & DevOps (10)

1. What is Amazon CloudWatch?
2. How do you monitor a Spring Boot app in production?
3. What logs will you track?
4. How do you deploy a Java app in AWS?
5. What is CodePipeline?
6. What is CodeDeploy?
7. Blue-Green Deployment vs Rolling Deployment?
8. How do Spring Security configuration changes between Spring Boot 2.x and 3.x/4.x look (authorizeRequests vs authorizeHttpRequests, antMatchers vs requestMatchers, ignoringAntMatchers vs ignoringRequestMatchers, Lambda DSL, SecurityFilterChain bean instead of WebSecurityConfigurerAdapter, @EnableGlobalMethodSecurity vs @EnableMethodSecurity)?
9. How do you push metrics to a hosted backend like Datadog or CloudWatch?
10. How do you deploy Spring Boot app on AWS? [2]

## Other (2)

1. How does a Spring Boot application connect to AWS services? [2]
2. What is Amazon Web Services and why is it used?
