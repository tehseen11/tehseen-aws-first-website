🌐 Tehseen AWS First Website 🚀

([https://my-static-site-tehseen.s3.us-east-1.amazonaws.com/index.html])



🧩 Overview

This project marks my first static website, a foundational exercise in cloud-native web hosting. It was built using basic HTML and CSS and is hosted entirely on Amazon S3 (Simple Storage Service).

It serves as a simple two-page site (index.html and about.html) designed specifically to learn and master the fundamentals of deploying web content on the AWS cloud platform.

🖥️ Website Preview

"This is Tehseen’s first website, hosted on Amazon S3. Cloud journey begins here ☁️."

🗂️ Project Structure

The project follows a minimal and clean structure:

📁 Tehseen-AWS-First-Website/
 ├── index.html      # The homepage, landing content
 ├── about.html      # A secondary information page
 └── style.css       # Global stylesheet for layout and design


🚀 Deployment Details

The website is configured for static website hosting within an S3 bucket.

Service

Purpose

🪣 Amazon S3

Primary host for all static files (.html, .css).

☁️ AWS Console

Used for bucket creation, permission configuration, and setting up the static hosting property.

Live Website URL:https://my-static-site-tehseen.s3.us-east-1.amazonaws.com/index.html

⚙️ Steps Followed to Deploy

Creation: Designed the simple HTML pages and companion style.css file.

S3 Bucket Setup: Created a new S3 bucket in the AWS Management Console.

Hosting Activation: Enabled the Static Website Hosting feature on the bucket properties.

Upload: Uploaded all three website files (index.html, about.html, style.css) to the bucket root.

Permissions: Configured the Bucket Policy to grant s3:GetObject permission to all principals (*), enabling public read access.

Validation: Tested the website using the S3 Website Endpoint URL.

🧠 What I Learned

How to configure and host a static website using AWS S3.

The critical role of Bucket Policies and ACLs (Access Control Lists) in managing public permissions.

Basic file management and deployment workflows in the AWS environment.

Foundational HTML structure and CSS integration.

💡 Future Enhancements

Add responsive design for optimal viewing on mobile devices 📱.

Connect the S3 bucket with a custom domain using Route 53 🌐.

Introduce JavaScript for form validation and interactivity ⚙️.

👨‍💻 Author

Tehseen Nayeem Khan

Cloud & DevOps Enthusiast | Exploring AWS, Docker, and Kubernetes

[]([https://www.linkedin.com/in/tehseen-nayeem-khan-4b586b217])
[]([https://x.com/TehseenKha85285])
