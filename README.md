# KB Platform - Protobuf Definitions

## Overview
Shared gRPC Protobuf definitions for the Knowledge Base Platform. This is the source of truth for the interface between the Go Gateway and the Python Core Service.

## Structure
- `proto/kbplatform/v1`: Service definitions (.proto files)
- `gen/go/`: Generated Go code
- `gen/python/`: Generated Python code

## Regenerating Proto Code

### Prerequisites
- Go 1.21+
- Python 3.9+
- protoc 3.17+
- protoc-gen-go
- protoc-gen-go-grpc
- grpcio-tools (Python)

### Generate Go Code
```bash
cd kb-platform-proto
protoc --proto_path=proto \
  --go_out=gen/go \
  --go_opt=paths=source_relative \
  --go-grpc_out=gen/go \
  --go-grpc_opt=paths=source_relative \
  proto/kbplatform/v1/service.proto
```

### Generate Python Code
```bash
cd kb-platform-proto
python3 -m grpc_tools.protoc \
  --proto_path=proto \
  --python_out=gen/python \
  --grpc_python_out=gen/python \
  proto/kbplatform/v1/service.proto

# Create __init__.py files for Python package
touch gen/python/kbplatform/__init__.py
touch gen/python/kbplatform/v1/__init__.py
```

## Service

**KBPlatformService**: Handles RAG queries, document management, and conversation history.

### RPC Methods
- `QueryStream` - Server-side streaming for RAG response chunks
- `GetDocument` - Get document metadata
- `DeleteDocumentVectors` - Delete vectors from Qdrant
- `GetConversation` - Get conversation metadata
- `GetConversationMessages` - Get conversation message history
- `SaveMessage` - Save a message to conversation

## Usage in Other Repositories

### Go Gateway
```bash
cd kb-platform-gateway
go get github.com/disillusioners/kb-platform-proto@v1.0.0
```

```go
import (
    "github.com/disillusioners/kb-platform-proto/gen/go/kbplatform/v1"
    "google.golang.org/grpc"
)

client, err := grpc.Dial("python-core:8000", grpc.WithInsecure())
if err != nil {
    log.Fatal(err)
}
defer client.Close()

kbClient := v1.NewKBPlatformServiceClient(client)
```

### Python Core Service
```bash
# Add to pyproject.toml or requirements.txt
# (Generated code is committed to this repo, copy as needed)
```

```python
from kbplatform.v1 import service_pb2
from kbplatform.v1 import service_pb2_grpc
```

## Versioning

Each breaking change requires a new semantic version tag:
- v1.0.0 - Initial version
- v1.1.0 - Non-breaking additions
- v2.0.0 - Breaking changes

To create a new version:
```bash
git tag v1.0.0
git push origin v1.0.0
```
