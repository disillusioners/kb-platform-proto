# KB Platform - Protobuf Definitions

## Overview
Shared gRPC Protobuf definitions for the Knowledge Base Platform. This is the source of truth for the interface between the Go Gateway and the Python Core Service.

## Structure
- `proto/kbplatform/v1`: Service definitions (.proto files)
- `gen/`: Generated code for Go and Python

## Service
**KBPlatformService**: Handles RAG queries, document management, and conversation history.
