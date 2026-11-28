# Cloud Lab 5 Submission — AWS Database Lab

- **Student name:** Phe Rithika
- **Student ID:** e20220245
- **Learner Lab user name:** user5623125=PHE_RITHIKA
- **Date completed:** 2026-11-28

---

## 1. Security Group Rules

`aws-database-options-security-group` with its inbound rules (SSH port 22, Custom TCP ports 8000 and 5173) and its outbound rule.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` in the **Running** state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

My `clab-imagestore-rithika5623` bucket with Block all public access turned off and the public `GetObject` bucket policy.

![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance

`aws-dbo-sql` with the status **Available** and its endpoint visible.

![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status

The `aws-dbo-aurora` cluster with the status **Available** and its writer and reader endpoints visible.

![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

The `posts` table with the status **Active** and its partition key `post_id` visible.

![DynamoDB table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing

The EC2 instance terminal after `npm start`, showing that Vite (port 5173) and FastAPI (port 8000) started.

![Application started in the terminal](images/07-app-start.png)

The application running in my browser at `http://44.202.122.131:5173`, with the address bar visible.

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure

One collage of the resources I created: the EC2 instance with its security group, the S3 bucket, the RDS and Aurora databases, and the DynamoDB table.

![Final infrastructure](images/09-final-infrastructure.png)

## 9. Signup and Sample Post

The sign-in page and a sample post I published through the application.

![Signup and sample post](images/10-signup-post.png)

## Errors and troubleshooting

These are the problems I met and how I solved them.

- **S3 bucket policy would not save.** The first message was "Policy has invalid resource" because the `<ARN>` placeholder was still in the policy. After I put the real bucket ARN (`arn:aws:s3:::clab-imagestore-rithika5623/*`) the next error said the policy conflicted with Block Public Access. I turned off Block all public access first, refreshed the page, and then saved the policy. The `access-analyzer:ValidatePolicy` message is a Learner Lab permission limit and can be ignored.
- **`mysql -h {endpoint}` failed with "Unknown MySQL server host".** I had typed the `{endpoint}` placeholder literally. I replaced it, including the braces, with the real RDS hostname.
- **The starter `backend.py` had no session token.** It only had access key and secret key placeholders, but Learner Lab credentials are temporary and need `aws_session_token`. I added a `SESSION_TOKEN` value and passed it to `boto3.Session` and the S3 client.
- **`EACCES: permission denied` when starting Vite.** The user data script ran as root, so `/DatabaseOptions` belonged to root. I fixed it with `sudo chown -R ubuntu:ubuntu /DatabaseOptions` and started the app again.
- **"Login failed" on the first try.** I tried to sign in before an account existed in the Aurora `users` table. After signing up, login worked.

---

## Questions

**1. Signup writes to the Aurora writer endpoint and login reads from the reader endpoint. Your cluster has no Aurora Replica. Which instance answers the reader endpoint, and why does the application still work?**

The Aurora reader endpoint normally spreads read connections across the replicas in the cluster. My cluster has only one instance, the writer `aws-dbo-aurora-instance-1`, so the reader endpoint sends the connection to that single instance. The application still works because the writer instance can serve reads as well as writes, and both endpoints reach the same `educative_db` data. A user that signs up through the writer can immediately log in through the reader.

**2. A post is split between the `user_post` table in RDS and the `posts` table in DynamoDB. What does each one store, and how does `/get_posts` join them?**

The `user_post` table in RDS MySQL stores only the post `id` (the username followed by the time) and the `username` of the author. The `posts` table in DynamoDB stores the details of the post under the partition key `post_id`: the title, the content and the optional `media` URL of the image in S3. `/get_posts` first reads every `id` and `username` from `user_post`. For each `id` it calls `get_item` in DynamoDB with the same value as `post_id`, then adds the `username` from RDS to that item. The shared ID is the join key, because DynamoDB cannot join tables itself.

**3. The post ID is the username followed by the time (`%H:%M:%S`). What happens if the same user publishes two posts in the same second, or on two different days at the same time?**

In both cases the two posts get the same ID, because the ID has no date and a resolution of one second. `id` is the primary key of `user_post`, so the second insert is rejected with a duplicate key error and `/create_post` returns "Error creating Post". The second post is therefore lost and the user would have to try again. In DynamoDB the situation would be worse, because `put_item` with an existing `post_id` overwrites the old item silently, and the RDS and DynamoDB data could stop matching. A better ID would use a UUID or a timestamp with the date and milliseconds.

**4. Why does the post content go into DynamoDB instead of a SQL table, according to the lab's database design?**

The lab says the data of a post can differ from post to post: some posts have a media file and others do not, and fields can vary. DynamoDB is a NoSQL database with a flexible schema, so each item only needs the attributes it actually has and the key `post_id`. SQL tables suit structured data where every row has the same fields, like `users` and `user_post`. DynamoDB also reads one item by key very quickly at any scale.

**5. The `users` table stores the password exactly as the user typed it, and the S3 bucket allows anyone to read its objects. Name one risk of each choice.**

- **Plain-text passwords:** anyone who can read the database, a backup or a log (for example an attacker, or an administrator) sees every real password. Many people reuse passwords, so one leak can compromise their other accounts. Passwords should be stored as salted hashes.
- **Public bucket:** anyone on the internet who knows or guesses an object URL can download the uploaded images without signing in, so private user content could leak, and the owner pays for the traffic. It would be safer to keep the bucket private and use pre-signed URLs.

---

## Clean up

- [ ] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [ ] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [ ] S3 bucket emptied and deleted.
- [ ] DynamoDB table `posts` deleted.
