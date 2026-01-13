# Install MC

```bash
cd /tmp
wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
sudo mv mc /usr/local/bin/mc
```

# Check Installation

```bash
mc --version
```

# Configure Alias

Set an alias to easily access the MinIO server. This command configures an alias named `truenas-minio` for the server at `http://192.168.158.34:9000` with the specified credentials.

```bash
mc alias set truenas-minio http://192.168.158.34:9000 minioadmin 'abcd1234!@#$'
```

# Add New User

Add a new user to the MinIO server. The following command creates a user named `minioadmin2` with the password `'abc123!@#'` on the `truenas-minio` alias.

```bash
mc admin user add truenas-minio minioadmin2 'abc123!@#'
```

# Create Bucket and Set Quota

## 1. Create the bucket

```bash
mc mb truenas-minio/limited-bucket
```

## 2. Set a 50 MB quota on the bucket

MinIO quotas are set in bytes. 50 MB = 52428800 bytes.

```bash
mc quota set truenas-minio/limited-bucket --size 52428800
```

## 3. Verify quota

```bash
mc quota info truenas-minio/limited-bucket
```

You should see something like:

```text
Quota: 50 MiB
Type : hard
```

> Hard quota means uploads will fail once the limit is reached.

# Immutable Bucket Setup (WORM)

## 1. Create the user `minion`

```bash
mc admin user add truenas-minio minion 'StrongPassword!123'
```

## 2. Create the bucket with Object Lock enabled

> [!WARNING]
> This step is irreversible.

```bash
mc mb --with-lock truenas-minio/imu
```

**Verify:**

```bash
mc stat truenas-minio/imu
```

You should see: `Object Locking: Enabled`

## 3. Enable versioning

Required for Object Lock.

```bash
mc version enable truenas-minio/imu
```

## 4. Set Compliance mode retention

Example: 5 years (1825 days).

```bash
mc retention set --default COMPLIANCE 1825d truenas-minio/imu
```

> [!IMPORTANT]
> **COMPLIANCE Mode means:**
> - Objects cannot be deleted
> - Objects cannot be overwritten
> - Retention cannot be reduced
> - Admin/root cannot bypass
> - This is true **WORM** (Write Once Read Many) compliance.

**Verify:**

```bash
mc retention info truenas-minio/imu
```

## 5. Create a least-privilege immutable policy

Create a file named `imu-immutable-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::imu/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetBucketLocation"
      ],
      "Resource": [
        "arn:aws:s3:::imu"
      ]
    }
  ]
}
```

> [!NOTE]
> This policy explicitly **excludes**:
> - `DeleteObject`
> - `PutObjectRetention`
> - `PutObjectLegalHold`
> - `DeleteObjectVersion`
>
> This prevents any modification.

## 6. Add and attach the policy

```bash
mc admin policy create truenas-minio imu-immutable imu-immutable-policy.json
mc admin policy attach truenas-minio imu-immutable --user minion
```

## 7. (Optional) Set bucket quota

Example: 15 GB hard quota.

```bash
mc quota set truenas-minio/imu --size 16106127360
```

## 8. Test immutability (IMPORTANT)

**Set alias for `minion`:**

```bash
mc alias set minion http://192.168.158.34:9000 minion 'StrongPassword!123'
```

**Upload a file:**

```bash
mc cp test.txt minion/imu/
```

**Try to delete (should FAIL):**

```bash
mc rm minion/imu/test.txt
```

Expected output: `AccessDenied` or `ObjectLocked`.



