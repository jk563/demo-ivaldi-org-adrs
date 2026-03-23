# ADR-001: File Downloads and Exports via S3 + Presigned URLs

**Status:** Accepted

## Context

Services need to serve file downloads and exports to users. Approaches considered:

- **Direct streaming** through application servers — adds load, requires persistent connections, and couples the download lifetime to the request
- **S3 + presigned URLs** — offloads transfer to S3, stateless, time-limited access

## Decision

Use S3 presigned URLs as the **only** pattern for serving files to users. This applies to all downloads and exports — reports, CSVs, PDFs, generated archives, and any other file a user can retrieve.

**Never stream files directly** from an application server. Always store the file in S3 first, then return a presigned URL.

The flow is:

1. Client requests a download or export from the application
2. Application generates the file (if needed) and writes it to S3
3. Application generates a presigned S3 URL for the stored object
4. Application returns the presigned URL (via redirect or JSON response)
5. Client downloads directly from S3

## Constraints

- **Store first**: All files must be written to S3 before generating the presigned URL — no direct streaming or proxy pass-through
- **Expiry**: Set presigned URL expiry to the minimum viable duration (default 5 minutes)
- **Bucket policy**: Download buckets must block public access; presigned URLs are the only external access path
- **Content-Disposition**: Set `response-content-disposition` on the presigned URL to control the download filename
- **File size**: For files over 5 GB, use multipart presigned URLs
