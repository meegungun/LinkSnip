
# LinkSnip – Serverless URL Shortener

## Project Overview

LinkSnip is a simple URL shortener landing page
developed as part of my Week 1 AWS Internship at SkillMe.

It allows users to enter a long URL and displays
a placeholder shortened URL.

## Technologies Used

- HTML
- CSS
- JavaScript
- Amazon S3
- AWS IAM
- AWS Budgets
- GitHub

## Features

- Clean and simple landing page
- URL input field
- Shorten URL button
- Placeholder shortened URL generation
- No page reload after form submission

## AWS Services Used

### Amazon S3
Used to host the static LinkSnip website.

### AWS IAM
Used to manage user access and permissions.

### AWS Budgets
Used to monitor AWS spending through budget alerts.

## Live Website

http://linksnip-gungun-2026-internship.s3-website.ap-south-1.amazonaws.com

## Future Backend Architecture

The future version of LinkSnip will use a
serverless AWS architecture.

### Planned AWS Services

1. Amazon API Gateway:
   Receives URL shortening requests.

2. AWS Lambda:
   Generates a unique short code.

3. Amazon DynamoDB:
   Stores the original URL and generated short code.

### Architecture Flow

User → S3 Website → API Gateway → Lambda → DynamoDB

## Project Status

### Week 1 Completed

- AWS account security configuration
- IAM user and MFA setup
- AWS Budget alert configuration
- Frontend development using HTML, CSS and JavaScript
- Static website hosting using Amazon S3
- GitHub repository creation

### Future Work

- Backend development
- API integration
- URL storage and redirection

## Developed As

SkillMe – AWS Internship
Week 1 Task
