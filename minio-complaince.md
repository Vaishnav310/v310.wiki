Create a new bucket with locking

Example bucket name imu-compliance:

mc mb --with-lock truenas-minio/imu-compliance
2️⃣ Verify locking is enabled
mc stat truenas-minio/imu-compliance

You should see something like:

Versioning: Enabled
LockConfiguration:
3️⃣ Set default COMPLIANCE retention

Example 30 days:

mc retention set --default COMPLIANCE 30d truenas-minio/imu-compliance

Example 1 day test:

mc retention set --default COMPLIANCE 1d truenas-minio/imu-compliance
4️⃣ Upload a test file
mc cp test.txt truenas-minio/imu-compliance
5️⃣ Check retention
mc retention info truenas-minio/imu-compliance/test.txt

Expected output:

Mode: COMPLIANCE
RetainUntilDate: <date>
6️⃣ Try deleting it
mc rm truenas-minio/imu-compliance/test.txt

Result:

Object is WORM protected and cannot be deleted

❌ Even admin cannot delete it until retention expires.