# ☁️ AWS S3 Bucket Creation & File Upload using AWS CLI

This project demonstrates how to **create an Amazon S3 bucket** and **upload (put) files from a local computer** using the **AWS Command Line Interface (CLI)**.  
It’s a simple yet powerful way to understand how developers and DevOps engineers use AWS CLI to manage S3 storage directly from the terminal — no web console required!

---

## 🚀 Features
- 🪣 Create a new S3 bucket using AWS CLI  
- 📤 Upload single or multiple files from your PC  
- 📂 List all S3 buckets and uploaded objects  
- ⚙️ 100% command-line based (no AWS Console)  
- 🎓 Beginner-friendly and practical for cloud learners  

---

## 🧩 Prerequisites

Before running the commands, ensure you have:

- ✅ An **AWS Account**  
- ✅ **AWS CLI** installed → [Download AWS CLI](https://aws.amazon.com/cli/)  
- ✅ AWS credentials configured on your local system:  
  ```bash
  aws configure
(Enter your Access Key ID, Secret Access Key, Region, and Output format)

---
⚙️ Commands Used
🪣 1️⃣ Create a New S3 Bucket
aws s3 mb s3://newadmin123

📤 2️⃣ Upload a File from Local PC
aws s3 cp "C:\path\to\file.txt" s3://newadmin123/

📁 3️⃣ Upload an Entire Folder
aws s3 cp "C:\path\to\folder" s3://newadmin123/ --recursive

📋 4️⃣ List All Buckets
aws s3 ls

🔍 5️⃣ List Files Inside a Specific Bucket
aws s3 ls s3://newadmin123

---
🧠 Explanation

Concept	Description
S3 Bucket	A container in AWS S3 that stores your files (objects).
Object	Any file you upload (e.g., .txt, .jpg, .zip).
AWS CLI	A tool that lets you manage AWS services through terminal commands instead of the web console.

----
🎥 Demo Video

📺 Watch the full tutorial here:
👉 https://youtu.be/eX--jIEU430

Learn step-by-step how to create an S3 bucket and upload files from your local system using AWS CLI commands.

----
📂 Project Structure

📁 AWS-S3-CLI-Project
│
├── README.md
└── screenshots/

🏁 Conclusion

Using AWS CLI to manage S3 is one of the most efficient ways to automate cloud storage tasks.
This project provides a foundation for building more advanced AWS automation scripts and DevOps workflows.
























