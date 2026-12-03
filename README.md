<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Host a Website on Amazon S3

**Project Link:** [View Project](https://nextwork.ai/projects/70e2d059-31ab-5f67-8c58-f5edbd451140)

**Author:** Dominic Staton

---
## Project Overview

I built and deployed a static website using Amazon S3 for hands-on experience with cloud storage, website hosting, access management, and cloud security. My objective was to understand how AWS can be used to host a website without managing a traditional server.

![Amazon S3 bucket dashboard showing index.html and a folder in nextwork-website-project-dominicstaton, with the Objects table selected and Upload actions visible](screenshots/s3-bucket.png)

## Implementation

I created an S3 bucket, uploaded a HTML file and Unzipped folder, configured access permissions, and enabled static website hosting. I then accessed my website using the endpoint provided by AWS.

## Troubleshooting

Intitally, my site failed to display properly due to me uploading the compressed file instead of the extracted files. I corrected this issue by extracting the folder to my desktop and uploaded the proper files, which allowed my website to load successfully. 

### Website Fail

![Website Deployment Error](screenshots/website-error.png)

### Website Fixed

![Website Deployment Fixed](screenshots/website-fixed.png)

## Custom Policy

I also created a custom bucket policy using JSON to prevent the deletion of my index.html file. I implemented an explicit Deny statement and tested the policy by attempting to delete the file. AWS denied the request, confirming that my policy worked as intended.

### Bucket Policy Configuration

![Custom Bucket Policy](screenshots/bucket-policy.png)

### Security Policy Test

![Access Denied](screenshots/access-denied.png)

### Knowledge I Gained

This project helped me gain practical experience with S3 buckets, resource permissions, and cloud security.


