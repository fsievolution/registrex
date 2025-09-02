# Custom Docker Registry Implementation Guide

This document outlines the Docker Registry V2 HTTP API specification based on the Octopus Deploy blog article.

## Overview

The Docker Registry V2 HTTP API provides the endpoints needed for Docker clients to push and pull images. Our implementation will proxy these requests to S3 storage.

## Required API Endpoints

### 1. Registry Root Endpoint
- **Path**: `/v2/`
- **Method**: GET
- **Purpose**: Docker accesses this path to verify that the server supports version 2 of the Docker HTTP API
- **Response**: HTTP 200 OK
- **Implementation**: Simple health check endpoint

### 2. Blob Existence Check
- **Path**: `/v2/{name}/blobs/{digest}`
- **Method**: HEAD
- **Purpose**: Verify if a specific layer already exists in the registry
- **Response**: 
  - 200 OK with `content-length` header if blob exists
  - 404 NOT FOUND if blob doesn't exist
- **Implementation**: Check S3 for blob existence using HEAD request

### 3. Blob Retrieval
- **Path**: `/v2/{name}/blobs/{digest}`
- **Method**: GET
- **Purpose**: Download image layers (blobs)
- **Response**: Binary blob data with appropriate headers
- **Implementation**: Stream blob from S3 to client

### 4. Blob Upload Initiation
- **Path**: `/v2/{name}/blobs/uploads/`
- **Method**: POST
- **Purpose**: Start a new layer upload session
- **Response**: 202 Accepted with `location` header containing upload UUID
- **Implementation**: Generate upload UUID and create temporary storage

### 5. Chunked Blob Upload
- **Path**: `/v2/{name}/blobs/uploads/{uuid}`
- **Method**: PATCH
- **Purpose**: Upload layer chunks in parts
- **Requirements**: 
  - Support partial uploads
  - Track upload progress
  - Handle range headers
- **Response**: 202 Accepted with range headers
- **Implementation**: Append chunks to temporary S3 multipart upload

### 6. Blob Upload Completion
- **Path**: `/v2/{name}/blobs/uploads/{uuid}`
- **Method**: PUT
- **Purpose**: Finalize layer upload and store with digest
- **Query Parameters**: `digest` (SHA256 hash)
- **Response**: 201 Created
- **Implementation**: Complete S3 multipart upload and move to final location

### 7. Manifest Existence Check
- **Path**: `/v2/{name}/manifests/{reference}`
- **Method**: HEAD
- **Purpose**: Check if manifest exists
- **Reference Types**: Tag name or SHA256 digest
- **Response**: 200 OK or 404 NOT FOUND
- **Implementation**: Check S3 for manifest existence

### 8. Manifest Retrieval
- **Path**: `/v2/{name}/manifests/{reference}`
- **Method**: GET
- **Purpose**: Download image manifest
- **Response**: JSON manifest with appropriate content-type
- **Implementation**: Retrieve manifest from S3

### 9. Manifest Upload
- **Path**: `/v2/{name}/manifests/{reference}`
- **Method**: PUT
- **Purpose**: Create/upload image manifest
- **Requirements**: 
  - Save manifest with both tag and hash references
  - Validate manifest format
- **Response**: 201 Created
- **Implementation**: Store manifest in S3 with tag and digest keys

## Key Implementation Requirements

### Storage Strategy
- Store blobs using their SHA256 digest as the key
- Store manifests using both tag and digest as keys
- Use S3 as the backing storage
- Implement proper error handling and HTTP status codes

### Upload Handling
- Support chunked uploads for large layers
- Generate unique upload UUIDs
- Handle partial upload resume
- Validate checksums on upload completion

### Content Types
- Manifests: `application/vnd.docker.distribution.manifest.v2+json`
- Blobs: `application/octet-stream`

### Error Handling
- Return appropriate HTTP status codes
- Provide meaningful error messages
- Handle S3 errors gracefully

### Security Considerations
- Implement proper authentication (future enhancement)
- Validate input parameters
- Prevent path traversal attacks

## S3 Storage Layout

```
bucket/
├── blobs/
│   └── sha256:{digest}        # Layer blobs
├── manifests/
│   ├── {name}/
│   │   ├── tags/{tag}         # Manifest by tag
│   │   └── sha256:{digest}    # Manifest by digest
└── uploads/
    └── {uuid}/                # Temporary upload data
```

This structure allows for efficient storage and retrieval while supporting both tag-based and digest-based manifest access.