# EXPERIMENT 4
## NAME  : DEVI S
## REGNO : 212225100008

## ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS 


## Aim

To identify storage assets in *AWS S3*.


## Software / Cloud Services Required

- AWS Account
- Microsoft Azure Account
- Web Browser
- Internet Connection

### Cloud Services Used

| Cloud Platform | Storage Service |
|---|---|
| AWS | Amazon S3 |


## AWS S3 STORAGE ASSESSMENT

## Step 1: Login to AWS

1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. Search for *S3*.
4. Select *Amazon S3*.


## Step 2: Select the S3 Bucket

1. Click *Buckets*.
2. Select the S3 bucket created in the previous experiment.
3. Record:
   - Bucket name
   - AWS Region
   - Number/type of objects

<img width="1911" height="968" alt="image" src="https://github.com/user-attachments/assets/f4410814-4fb6-42ee-a7e5-8c7423f1bbe3" />


## Step 3: Check Block Public Access

1. Open the S3 bucket.
2. Select *Permissions*.
3. Locate *Block public access (bucket settings)*.
4. Check *Block all public access*.

### Record

- *ON* → Secure configuration
- *OFF* → Potential public-access risk


<img width="1917" height="908" alt="image" src="https://github.com/user-attachments/assets/c26736bc-22cb-421e-8015-13367c20bb6d" />


## Step 4: Check Bucket Versioning

1. Select the *Properties* tab.
2. Locate *Bucket Versioning*.
3. Record whether it is:
   - Enabled
   - Disabled

### Security Purpose

Versioning helps recover previous versions of objects after accidental deletion or modification.

<img width="1917" height="916" alt="image" src="https://github.com/user-attachments/assets/68b31b66-18c2-4e62-9a7f-7871846d1b90" />



## Step 5: Check Default Encryption

1. Stay in the *Properties* tab.
2. Locate *Default encryption*.
3. Record the encryption type.

### Possible Configurations

- SSE-S3
- SSE-KMS
- DSSE-KMS

### Security Purpose

Encryption protects stored data from unauthorized disclosure.

<img width="1917" height="913" alt="image" src="https://github.com/user-attachments/assets/e58d8f2e-e76d-447b-b6cc-81668a6714c7" />


## Step 6: Check Bucket Policy

1. Select *Permissions*.
2. Locate *Bucket policy*.
3. Check whether a bucket policy exists.

### Record

- Policy exists
- No policy

> *Note:* A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

<img width="1917" height="926" alt="image" src="https://github.com/user-attachments/assets/9f633ecf-4670-460e-b4ff-b5b230505c36" />


## Step 7: Check Object Ownership and ACL

1. In *Permissions, locate **Object Ownership*.
2. Record the current configuration.

A common secure configuration is:

*Bucket owner enforced*

This means:

- ACLs are disabled.
- Objects are owned by the bucket owner.
- Access is controlled using policies.

<img width="1917" height="917" alt="image" src="https://github.com/user-attachments/assets/6a75bf04-d17d-498f-977a-788d67c6ccd6" />


## Step 8: Check Server Access Logging

1. Go to *Properties*.
2. Locate *Server access logging*.
3. Record whether it is:
   - Enabled
   - Disabled

### Security Purpose

Logging helps investigate suspicious or unauthorized access to the bucket.


<img width="1913" height="917" alt="image" src="https://github.com/user-attachments/assets/ec8c8d57-d95d-4ad7-98c9-1fd1b806b6c4" />


## Result

AWS S3 security configurations were analyzed and potential risks were identified.
