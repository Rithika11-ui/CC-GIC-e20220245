# Cloud Lab 3 Challenge Submission — Secure S3 Bucket

- **Student name:** Phe Rithika
- **Student ID:** e20220245
- **Learner Lab user name:** voclabs/user5623125=PHE_RITHIKA
- **Bucket name:** clab-datastore-e20220245-w5n8c4t6
- **Date completed:** 2026-11-20

---

## 1. Bucket

![Bucket list](images/01-bucket.png)

## 2. Object ownership

![Object Ownership](images/02-object-ownership.png)

## 3. Public access policy

![Bucket policy](images/03a-bucket-policy.png)

![Public object loaded in the browser](images/03b-public-object.png)

![Private object denied](images/03c-private-object.png)

My policy is in [bucket-policy.json](bucket-policy.json). Explain which line limits public access to the `public/` folder:

The line `"Resource": "arn:aws:s3:::clab-datastore-e20220245-w5n8c4t6/public/*"` limits public access. The ARN ends with `/public/*`, so the `Allow` for `s3:GetObject` applies only to objects whose key starts with `public/`. Objects at the root or under any other prefix do not match this resource, so they get no public permission and stay private by default. The policy also grants only `GetObject` (read), so the public cannot list, upload or delete anything.

## 4. Versioning

![Versioning enabled](images/04-versioning.png)

## 5. Lifecycle rule

![Lifecycle rule](images/05-lifecycle.png)

---

## Questions

1. **You turned off parts of Block Public Access for this bucket. Why was that needed, and why is it still safe for the objects outside `public/`?**

   Block Public Access overrides bucket policies, so while it blocks public policies, S3 refuses to save or enforce a policy that grants access to everyone (`Principal: "*"`). I had to turn off the policy-related settings so the `public/*` policy could take effect. It is still safe outside `public/` because access in S3 is denied unless something explicitly allows it. My only public `Allow` covers `public/*`, so the root file and any other prefix return AccessDenied, which I confirmed in my test.
2. **What is a noncurrent version? Give an example from your own test.**

   A noncurrent version is an older version of an object that has been replaced by a newer one in a versioning-enabled bucket. The newest version is the current version, and every earlier one becomes noncurrent. In my test I uploaded `public/index.html` showing "Travel Offers v1", then edited it to "Travel Offers v2" and uploaded it again. The v2 file became the current version, and the v1 file became a noncurrent version that I could see under **List versions**.

3. **Why move noncurrent versions to S3 Standard-IA instead of deleting them?**

   Old versions are rarely read, so Standard-IA stores them at a lower per-GB price while keeping them available. The content team wants old versions kept so they can review or roll back changes, and deleting them would lose that history. Moving them after 30 days cuts storage cost without losing data. (Standard-IA has retrieval fees and a minimum storage duration, which is fine for data that is rarely accessed.)

## AI note (optional)

An AI tool suggested that the bucket policy only needs `s3:GetObject` on `public/*` and that Block Public Access policy settings must be turned off first. I checked this by saving the policy, opening the `public/index.html` object URL (it loaded), and opening the object URL of a file in the bucket root (it returned AccessDenied).

## Clean up

- [x] All object versions deleted and the bucket deleted.
