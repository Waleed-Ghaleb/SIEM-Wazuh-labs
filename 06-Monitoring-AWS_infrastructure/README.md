# AWS CloudTrail Integration with Wazuh SIEM

This repository documents the configuration steps for ingesting AWS CloudTrail logs into Wazuh via an S3 bucket to monitor IAM and management events..

## Environment Details
* **Cloud Provider:** AWS (`eu-north-1`)
* **Services Used:** CloudTrail, S3, IAM
* **SIEM:** Wazuh Manager on Ubuntu Server

## Architecture
`AWS Account Activity` -> `CloudTrail` -> `S3 Bucket` -> `Wazuh Server (aws-s3 module)` -> `Wazuh Dashboard`

---

## 1. AWS CloudTrail & S3 Setup

1. Open **CloudTrail** in the AWS Console and create a new trail (`aws-events`).
2. Select **Create new S3 bucket** to store the logs (e.g., `aws-cloudtrail-logs-<ACCOUNT_ID>-fd789f35`). Keep **Log file validation** enabled.

   ![CloudTrail Setup](./images/1-step.png)

3. Under log events, select **Management events** and make sure both **Read** and **Write** API activities are checked.

   ![Log Events](./images/2-step.png)

4. Review the settings and click **Create trail**.

   ![Review Trail](./images/3-step.png)

---

## 2. IAM User & Permissions

1. Go to **IAM** -> **Users** -> **Create user**. Name it `wazuh-user` and leave console access unchecked.

   ![Create IAM User](./images/4-step.png)

2. Choose **Attach policies directly** and assign `AmazonS3ReadOnlyAccess`.

   ![Attach Policy](./images/5-step.png)

3. Review the permissions and create the user.

   ![Confirm User](./images/6-step.png)

4. Open the newly created `wazuh-user` profile.

   ![Select User](./images/7-step-go-to-user.png)

5. Navigate to **Security credentials** and click **Create access key**.

   ![Security Credentials](./images/8-creat-Access%20keys.png)

6. Select **Third-party service**, confirm the notice, and proceed.

   ![Use Case](./images/9-step.png)

7. Save the **Access key** and **Secret access key** for the Wazuh server configuration.

   ![Access Keys](./images/10-step.png)

---

## 3. Wazuh Server Configuration

1. SSH into the Wazuh server and create the AWS credentials file:

```bash
sudo mkdir -p /root/.aws
sudo nano /root/.aws/credentials
```

Add the IAM user keys under the `[default]` profile:

```ini
[default]
aws_access_key_id = YOUR_ACCESS_KEY
aws_secret_access_key = YOUR_SECRET_KEY
```

![Wazuh Server Terminal](./images/11-got-to%20wazuh-server.png)

2. Edit `/var/ossec/etc/ossec.conf` and append the `aws-s3` module block before the closing `</ossec_config>` tag:

```xml
<wodle name="aws-s3">
  <disabled>no</disabled>
  <interval>30m</interval>
  <run_on_start>yes</run_on_start>
  <skip_on_error>no</skip_on_error>

  <bucket type="cloudtrail">
    <name>aws-cloudtrail-logs-<ACCOUNT_ID>-fd789f35</name>
    <aws_profile>default</aws_profile>
  </bucket>
</wodle>
```

3. Restart the Wazuh manager to load the module:

```bash
sudo systemctl restart wazuh-manager
```

4. Check `ossec.log` to confirm the bucket connection:

```bash
sudo grep -i "aws-s3" /var/ossec/logs/ossec.log
```

Output:
```text
wazuh-modulesd:aws-s3: INFO: Module AWS started
wazuh-modulesd:aws-s3: INFO: Starting fetching of logs.
wazuh-modulesd:aws-s3: INFO: Executing Bucket Analysis: (Bucket: aws-cloudtrail-logs-<ACCOUNT_ID>-fd789f35, Type: cloudtrail, Profile: default)
wazuh-modulesd:aws-s3: INFO: Fetching logs finished.
```

![Edit ossec.conf](./images/12-open-ossec.conf.png)

---

## 4. Verification & Alerting

1. Trigger test events in AWS (e.g., creating a test IAM user, attaching a policy, and deleting the user).
2. Open the Wazuh Dashboard and navigate to **Cloud Security** -> **Amazon Web Services** to check incoming CloudTrail metrics.

   ![Wazuh AWS Overview](./images/13-go-to%20dashboard-wazuh.png)

3. Switch to the **Events** tab to inspect the parsed logs (`Rule ID: 80202`) such as `CreateUser`, `CreateAccessKey`, and `DeleteUser`.

   ![CloudTrail Events](./images/14-inspect-in-events.png)

---

## Notes
* Used `AmazonS3ReadOnlyAccess` to follow least-privilege access for the log collector.
* Kept the S3 bucket private with default block-all-public-access settings.
