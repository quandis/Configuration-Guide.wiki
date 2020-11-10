[[_TOC_]]

# Overview

The `AmazonS3` repository plugin allows for remotely stored documents via an Amazon S3 bucket.

- Use [Overrides](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Overrides) to set credentials

| Property | Type | Description |
| - | - | - |
| Name | String | **Required** - Unique name for the Amazon S3 bucket. |
| Uri | String | URL used to store documents in the format of https://**bucket**.s3.amazonaws.com or https://**bucket**.s3-accelerate.amazonaws.com. |
| Compression | Boolean | When true, document streams are compressed when calling WriteFile, and decompressed when calling ReadFile. |
| PublicKey | String | Name of a public crypto key to use during encryption and decryption. |
| PrivateKey | String | Name of a private crypto key to use during encryption and decryption. |
