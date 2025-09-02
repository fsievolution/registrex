# Docker Registry V2 Implementation Plan

This document outlines the complete implementation plan for building a Docker Registry V2 API that proxies requests to S3 storage.

## Architecture Overview

We will implement a Phoenix-based Docker Registry following these patterns:
- Routes → Controllers → Services → S3
- Each logical group gets its own Controller + Service pair
- S3Service provides the base S3 operations
- All modules follow the `App` namespace convention

## Implementation Phases

### Phase 1: Core Infrastructure
**Goal**: Set up the foundation for S3 operations, authentication, and basic routing

#### Tasks:
1. **Create S3Service module** (`App.Registry.S3Service`)
   - Base S3 operations (head, get, put, delete)
   - Configuration management
   - Stream handling for large files
   - Error handling and response formatting

2. **Create AuthService module** (`App.Registry.AuthService`)
   - Read auth config from S3 file (`auth/registry-users.txt`)
   - Parse format: `username:password - /path1,/path2,/path3`
   - Cache auth data with periodic refresh
   - Validate basic auth credentials
   - Check path permissions for container names

3. **Update router** (`AppWeb.Router`)
   - Add registry-specific pipeline with basic auth
   - Define all Docker Registry V2 routes
   - Handle route parameter extraction
   - Add authentication plug

### Phase 2: Registry Root & Health Check
**Goal**: Implement the basic registry verification endpoint

#### Tasks:
1. **Create RootController** (`AppWeb.Registry.RootController`)
   - Handle `GET /v2/` endpoint
   - Return 200 OK with proper headers
   - Basic registry information

2. **Create RootService** (`App.Registry.RootService`)
   - Registry health checks
   - Version information
   - Configuration validation

### Phase 3: Blob Management
**Goal**: Handle Docker image layer storage and retrieval

#### Tasks:
1. **Create BlobController** (`AppWeb.Registry.BlobController`)
   - `HEAD /v2/{name}/blobs/{digest}` - Check blob existence
   - `GET /v2/{name}/blobs/{digest}` - Download blob
   - Parameter validation and error handling
   - Proper HTTP headers and status codes

2. **Create BlobService** (`App.Registry.BlobService`)
   - Check blob existence in S3
   - Stream blobs from S3 to client
   - Generate proper S3 keys for blobs
   - Handle content-type and content-length headers

### Phase 4: Blob Upload Management
**Goal**: Handle chunked blob uploads with proper lifecycle management

#### Tasks:
1. **Create UploadController** (`AppWeb.Registry.UploadController`)
   - `POST /v2/{name}/blobs/uploads/` - Initiate upload
   - `PATCH /v2/{name}/blobs/uploads/{uuid}` - Upload chunks
   - `PUT /v2/{name}/blobs/uploads/{uuid}` - Complete upload
   - `DELETE /v2/{name}/blobs/uploads/{uuid}` - Cancel upload

2. **Create UploadService** (`App.Registry.UploadService`)
   - Generate unique upload UUIDs
   - Manage S3 multipart uploads
   - Handle chunk appending and validation
   - Complete uploads with digest verification
   - Clean up failed/cancelled uploads

### Phase 5: Manifest Management
**Goal**: Handle Docker image manifests with tag and digest support

#### Tasks:
1. **Create ManifestController** (`AppWeb.Registry.ManifestController`)
   - `HEAD /v2/{name}/manifests/{reference}` - Check manifest existence
   - `GET /v2/{name}/manifests/{reference}` - Download manifest
   - `PUT /v2/{name}/manifests/{reference}` - Upload manifest
   - Support both tag and digest references

2. **Create ManifestService** (`App.Registry.ManifestService`)
   - Store manifests with dual keys (tag + digest)
   - Validate manifest format and structure
   - Handle manifest media types
   - Generate digest from manifest content
   - Link tags to digests

## Detailed Module Specifications

### S3Service (`App.Registry.S3Service`)
```elixir
defmodule App.Registry.S3Service do
  # Core S3 operations
  def object_head(path)
  def object_get(path) 
  def object_stream(path)
  def object_upload(path, binary, content_type)
  def object_delete(path)
  
  # Multipart upload operations
  def multipart_upload_init(path, content_type)
  def multipart_upload_part(upload_id, path, part_number, binary)
  def multipart_upload_complete(upload_id, path, parts)
  def multipart_upload_abort(upload_id, path)
  
  # Configuration and utilities
  defp config()
  defp build_key(components)
end
```

### AuthService (`App.Registry.AuthService`)
```elixir
defmodule App.Registry.AuthService do
  # Authentication operations
  def authenticate(username, password)
  def authorize(username, container_path)
  def refresh_auth_data()
  
  # Auth data management
  def start_periodic_refresh()
  defp load_auth_from_s3()
  defp parse_auth_line(line)
  defp cache_auth_data(auth_data)
  
  # Utilities
  defp decode_basic_auth(auth_header)
  defp path_matches?(allowed_paths, container_path)
end
```

### BlobService (`App.Registry.BlobService`)
```elixir
defmodule App.Registry.BlobService do
  # Blob operations
  def blob_exists?(name, digest)
  def get_blob_stream(name, digest)
  def get_blob_info(name, digest)
  
  # S3 key generation
  defp blob_key(name, digest)
end
```

### UploadService (`App.Registry.UploadService`)
```elixir
defmodule App.Registry.UploadService do
  # Upload lifecycle
  def initiate_upload(name)
  def upload_chunk(name, uuid, chunk, range_header)
  def complete_upload(name, uuid, digest)
  def cancel_upload(name, uuid)
  
  # Upload state management
  def get_upload_status(name, uuid)
  defp generate_upload_uuid()
  defp validate_digest(binary, expected_digest)
end
```

### ManifestService (`App.Registry.ManifestService`)
```elixir
defmodule App.Registry.ManifestService do
  # Manifest operations
  def manifest_exists?(name, reference)
  def get_manifest(name, reference)
  def put_manifest(name, reference, manifest_data, content_type)
  
  # Manifest utilities
  defp calculate_manifest_digest(manifest_data)
  defp validate_manifest_format(manifest_data, content_type)
  defp manifest_key_by_tag(name, tag)
  defp manifest_key_by_digest(name, digest)
end
```

## Router Configuration

### Routes Structure
```elixir
pipeline :registry_auth do
  plug :accepts, ["json", "*/*"]
  plug AppWeb.Registry.AuthPlug
end

scope "/v2", AppWeb.Registry do
  pipe_through :registry_auth
  
  # Root endpoint (no auth required)
  get "/", RootController, :index
  
  # Blob endpoints (read operations require auth + path access)
  head "/:name/blobs/:digest", BlobController, :head
  get "/:name/blobs/:digest", BlobController, :show
  
  # Upload endpoints (write operations require auth + path access)
  post "/:name/blobs/uploads", UploadController, :create
  patch "/:name/blobs/uploads/:uuid", UploadController, :patch
  put "/:name/blobs/uploads/:uuid", UploadController, :complete
  delete "/:name/blobs/uploads/:uuid", UploadController, :cancel
  
  # Manifest endpoints (read/write operations require auth + path access)
  head "/:name/manifests/:reference", ManifestController, :head  
  get "/:name/manifests/:reference", ManifestController, :show
  put "/:name/manifests/:reference", ManifestController, :create
end
```

### AuthPlug (`AppWeb.Registry.AuthPlug`)
```elixir
defmodule AppWeb.Registry.AuthPlug do
  import Plug.Conn
  import Phoenix.Controller
  
  def init(opts), do: opts
  
  def call(conn, _opts) do
    # Skip auth for root endpoint
    if conn.path_info == ["v2"] do
      conn
    else
      authenticate_and_authorize(conn)
    end
  end
  
  defp authenticate_and_authorize(conn)
  defp extract_container_name(conn)
  defp send_auth_required(conn)
  defp send_forbidden(conn)
end
```

## S3 Storage Schema

### Key Patterns
- **Blobs**: `blobs/sha256:{digest}`
- **Manifests by tag**: `manifests/{name}/tags/{tag}`
- **Manifests by digest**: `manifests/{name}/sha256:{digest}`
- **Upload temp**: `uploads/{uuid}/{part_number}`
- **Auth config**: `auth/registry-users.txt`

### Content Types
- **Manifests**: `application/vnd.docker.distribution.manifest.v2+json`
- **Blobs**: `application/octet-stream`

## Error Handling Strategy

### HTTP Status Codes
- **200 OK**: Successful GET/HEAD requests
- **201 Created**: Successful PUT requests
- **202 Accepted**: Upload initiated/in progress
- **401 Unauthorized**: Missing or invalid authentication
- **403 Forbidden**: Valid auth but insufficient permissions
- **404 Not Found**: Resource doesn't exist
- **409 Conflict**: Upload conflict/invalid state
- **416 Range Not Satisfiable**: Invalid range header
- **500 Internal Server Error**: Server/S3 errors

### Error Response Format
```json
{
  "errors": [
    {
      "code": "BLOB_UNKNOWN",
      "message": "blob unknown to registry",
      "detail": "sha256:abc123..."
    }
  ]
}
```

## Implementation Notes

### Performance Considerations
- Use streaming for large blob transfers
- Implement proper connection pooling for S3
- Cache manifest metadata for faster lookups
- Use S3 multipart uploads for large blobs

### Security Considerations  
- Validate all input parameters
- Prevent path traversal attacks
- Implement digest verification
- Add request size limits

### Testing Strategy
- Unit tests for each service module
- Integration tests for complete upload/download flows
- Docker client compatibility testing
- S3 error scenario testing

## Authentication System

### Auth File Format (`auth/registry-users.txt`)
The authentication file stored in S3 follows this format:
```
username:password - /container1,/container2,/container3
admin:secretpass - /myapp,/myapi,/tools
developer:devpass - /myapp
readonly:readpass - /public
```

Each line contains:
- **username:password**: Basic auth credentials
- **- /path1,/path2**: Comma-separated list of container paths the user can access
- Lines starting with `#` are treated as comments
- Empty lines are ignored

### Auth Caching Strategy
- Load auth data on application startup
- Refresh every 5 minutes via background task
- Cache in memory for fast lookups
- Graceful fallback if S3 is temporarily unavailable

### Permission Model
- Users can only access containers matching their allowed paths
- Path matching is exact (no wildcards initially)
- `/myapp` allows access to container named `myapp`
- Root endpoint (`/v2/`) is always accessible without auth

This plan provides a comprehensive roadmap for implementing a production-ready Docker Registry V2 API with Phoenix, S3 backing storage, and basic authentication.