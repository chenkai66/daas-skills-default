---
name: oss-vector
description: |
  This CLI reference covers commands for managing vector indexes and vector data in Object Storage Service 向量存储 (Vector Storage). It includes operations such as creating, listing, retrieving, and deleting vector indexes; writing, querying, listing, and deleting vector data; and performing similarity searches. Supported operations use the `ossutil vectors-api` command with various subcommands and flags.
  Trigger: command,CLI,命令,terminal,命令行,ossutil,vector,embedding,index,search,similarity,ANN,put,get,list,delete,query,write,retrieve,store,dimension,metric,HNSW,IVF,FAISS,Milvus,Pinecone,Weaviate,vector database,AI search
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理向量数据与索引](../../intent/oss-manage-data/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Object Storage Service 向量存储 (Vector Storage) CLI Reference

## 命令概览 (Command Overview)

| 命令 | 用途 | 语法 |
|------|------|------|
| put-vector-index | Create a vector index in a bucket | `ossutil vectors-api put-vector-index [flags]` |
| get-vector-index | Retrieve details of a vector index | `ossutil vectors-api get-vector-index [flags]` |
| list-vector-indexes | List all vector indexes in a bucket | `ossutil vectors-api list-vector-indexes [flags]` |
| delete-vector-index | Delete a vector index from a bucket | `ossutil vectors-api delete-vector-index [flags]` |
| put-vectors | Write vector data to an index | `ossutil vectors-api put-vectors [flags]` |
| get-vectors | Retrieve specific vector data by keys | `ossutil vectors-api get-vectors [flags]` |
| list-vectors | List all vector data in an index | `ossutil vectors-api list-vectors [flags]` |
| delete-vectors | Delete vector data by primary keys | `ossutil vectors-api delete-vectors [flags]` |
| query-vectors | Perform similarity search on vector index | `ossutil vectors-api query-vectors [flags]` |

## 命令详解 (Command Details)

### put-vector-index

**用途 (Purpose)**: Creates a vector index in a vector bucket with specified configuration.

**语法 (Syntax)**:
```bash
ossutil vectors-api put-vector-index --bucket <bucket> --index-name <name> [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --bucket | — | string | Yes | The name of the vector bucket. |
| --index-name | — | string | Yes | The name of the index. You can specify a custom name. |
| --data-type | — | string | No | The data type of the vector. Default: float32. |
| --dimension | — | integer | No | Vector dimensions (1–4096). Default: 512. |
| --distance-metric | — | string | No | Distance measure function: euclidean (default) or cosine. |
| --metadata | — | string | No | Container for non-filterable metadata configuration. |

**示例 (Examples)**:

```bash
# Create a basic vector index
ossutil vectors-api put-vector-index --bucket examplebucket --index-name index --data-type float32 --dimension 512 --distance-metric euclidean

# Create an index with metadata configuration
ossutil vectors-api put-vector-index --bucket examplebucket --index-name index --data-type float32 --dimension 512 --distance-metric euclidean --metadata '{"nonFilterableMetadataKeys":["owner","createdBy"]}'
```

### get-vector-index

**用途 (Purpose)**: Retrieves detailed configuration and status of a specific vector index.

**语法 (Syntax)**:
```bash
ossutil vectors-api get-vector-index --bucket <bucket> --index-name <name>
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --bucket | — | string | Yes | The name of the vector bucket. |
| --index-name | — | string | Yes | The name of the index. |

**示例 (Examples)**:

```bash
# Get details of an index named 'index' in 'examplebucket'
ossutil vectors-api get-vector-index --bucket examplebucket --index-name index
```

### list-vector-indexes

**用途 (Purpose)**: Lists all vector indexes in a given vector bucket, with support for pagination and prefix filtering.

**语法 (Syntax)**:
```bash
ossutil vectors-api list-vector-indexes --bucket <bucket> [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| bucket | — | string | Yes | The name of the vector bucket. |
| max-results | — | integer | No | Max number of indexes to return (0–500). Default: 100. |
| next-token | — | string | No | Pagination token for next page of results. |
| prefix | — | string | No | Prefix to filter index names. |

**示例 (Examples)**:

```bash
# List all indexes in the bucket
ossutil vectors-api list-vector-indexes --bucket examplebucket

# List indexes starting with 'example'
ossutil vectors-api list-vector-indexes --bucket examplebucket --prefix example

# Limit results to 20 indexes
ossutil vectors-api list-vector-indexes --bucket examplebucket --max-results 20

# Fetch next page using token
ossutil vectors-api list-vector-indexes --bucket examplebucket --next-token CAESCG15aC1xxxxx
```

### delete-vector-index

**用途 (Purpose)**: Deletes a vector index and all its associated data from the bucket.

**语法 (Syntax)**:
```bash
ossutil vectors-api delete-vector-index --bucket <bucket> --index-name <name>
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --bucket | — | string | Yes | The name of the vector bucket. |
| --index-name | — | string | Yes | The name of the index to delete. |

**示例 (Examples)**:

```bash
# Delete the index named 'index' from 'examplebucket'
ossutil vectors-api delete-vector-index --bucket examplebucket --index-name index
```

### put-vectors

**用途 (Purpose)**: Writes vector data (with optional metadata) into a specified vector index.

**语法 (Syntax)**:
```bash
ossutil vectors-api put-vectors --bucket <bucket> --index-name <name> --vectors <data>
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --bucket | — | string | Yes | The name of the vector bucket. |
| --index-name | — | string | Yes | The name of the index. |
| --vectors | — | string | Yes | JSON string or file path (prefixed with file://) containing vector data. |

**示例 (Examples)**:

```bash
# Load vectors from a JSON file
ossutil vectors-api put-vectors --bucket examplebucket --index-name index --vectors file://vectors.json

# Inline vector data as JSON string
ossutil vectors-api put-vectors --bucket examplebucket --index-name index --vectors "[{\"data\":{\"float32\":[1]},\"key\":\"vector1\",\"metadata\":{\"Key1\":\"32\"}}]"
```

### get-vectors

**用途 (Purpose)**: Retrieves vector data and/or metadata for specified primary keys.

**语法 (Syntax)**:
```bash
ossutil vectors-api get-vectors --bucket <bucket> --index-name <name> --keys <key1,key2,...> [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --bucket | — | string | Yes | The name of the vector bucket. |
| --index-name | — | string | Yes | The name of the index. |
| --keys | — | strings | Yes | Comma-separated list of primary keys (1–100 unique keys). |
| --return-data | — | / | No | Return vector data if true or omitted. |
| --return-metadata | — | / | No | Return metadata if true or omitted. |

**示例 (Examples)**:

```bash
# Retrieve both data and metadata for keys 'key' and 'key1'
ossutil vectors-api get-vectors --bucket examplebucket --index-name index --keys key,key1

# Explicitly request only vector data
ossutil vectors-api get-vectors --bucket examplebucket --index-name index --keys key,key1 --return-data

# Explicitly request only metadata
ossutil vectors-api get-vectors --bucket examplebucket --index-name index --keys key,key1 --return-metadata
```

### list-vectors

**用途 (Purpose)**: Lists all vector entries in an index, supporting pagination and parallel segment processing.

**语法 (Syntax)**:
```bash
ossutil vectors-api list-vectors --bucket <bucket> --index-name <name> [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --bucket | — | string | Yes | The name of the vector bucket. |
| --index-name | — | string | Yes | The name of the index. |
| --max-results | — | integer | No | Max results per response. Default: 500. |
| --next-token | — | string | No | Query token for pagination. |
| --return-data | — | / | No | Return vector data if true or omitted. |
| --return-metadata | — | / | No | Return metadata if true or omitted. |
| --segment-count | — | integer | No | Degree of parallelism (max 16). Default: serial (1). |
| --segment-index | — | integer | No | Index of segment (must be < segment-count). |

**示例 (Examples)**:

```bash
# List all vectors in the index
ossutil vectors-api list-vectors --bucket examplebucket --index-name index

# Limit to 100 results
ossutil vectors-api list-vectors --bucket examplebucket --index-name index --max-results 100

# Use pagination token
ossutil vectors-api list-vectors --bucket examplebucket --index-name index --next-token example

# Return only vector data
ossutil vectors-api list-vectors --bucket examplebucket --index-name index --return-data

# Return only metadata
ossutil vectors-api list-vectors --bucket examplebucket --index-name index --return-metadata
```

### delete-vectors

**用途 (Purpose)**: Deletes vector entries by their primary keys in batch.

**语法 (Syntax)**:
```bash
ossutil vectors-api delete-vectors --bucket <bucket> --index-name <name> --keys <key1,key2,...>
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --bucket | — | string | Yes | The name of the vector bucket. |
| --index-name | — | string | Yes | The name of the index. |
| --keys | — | strings | Yes | Comma-separated list of primary keys to delete. |

**示例 (Examples)**:

```bash
# Delete vectors with keys 'key' and 'key1'
ossutil vectors-api delete-vectors --bucket examplebucket --index-name index --keys key,key1
```

### query-vectors

**用途 (Purpose)**: Performs approximate nearest neighbor (ANN) similarity search on a vector index.

**语法 (Syntax)**:
```bash
ossutil vectors-api query-vectors --bucket <bucket> --index-name <name> --query-vector <json> --top-k <k> [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| bucket | — | string | Yes | The name of the vector bucket. |
| index-name | — | string | Yes | The name of the index. |
| query-vector | — | string | Yes | Query vector in JSON format (e.g., {"float32":[1,2,3]}). |
| top-k | — | integer | Yes | Number of similar vectors to return (1–30). |
| filter | — | string | No | Metadata-based filter in JSON format. |
| return-distance | — | / | No | Return similarity distance if true or omitted. |
| return-metadata | — | / | No | Return metadata if true or omitted. |

**示例 (Examples)**:

```bash
# Query with metadata filter and return top 10 results
ossutil vectors-api query-vectors --bucket examplebucket --index-name index --filter "{\"$and\":[{\"type\":{\"$in\":[\"comedy\",\"documentary\"]}}]}" --query-vector "{\"float32\":[32]}" --top-k 10
```

## 常用场景 (Common Scenarios)

### Scenario 1: Initialize and Populate a Vector Index
```bash
# Step 1: Create a new vector index with 768 dimensions and cosine distance
ossutil vectors-api put-vector-index --bucket my-ai-bucket --index-name product-embeddings --dimension 768 --distance-metric cosine

# Step 2: Upload vector data from a local JSON file
ossutil vectors-api put-vectors --bucket my-ai-bucket --index-name product-embeddings --vectors file://product_vectors.json

# Step 3: Verify the index was created correctly
ossutil vectors-api get-vector-index --bucket my-ai-bucket --index-name product-embeddings
```

### Scenario 2: Perform Similarity Search with Filtering
```bash
# Step 1: Query for similar items in the 'movies' index, filtering by genre
ossutil vectors-api query-vectors --bucket media-bucket --index-name movies --query-vector "{\"float32\":[0.1,0.9,0.85,...]}" --top-k 5 --filter "{\"genre\":{\"$eq\":\"sci-fi\"}}"

# Step 2: Retrieve full details of the top result using its key
ossutil vectors-api get-vectors --bucket media-bucket --index-name movies --keys movie_12345
```

## 环境配置 (Environment Setup)

### Installation
Install `ossutil` version 2.0 or later from the official Alibaba Cloud CLI tools repository. Ensure your system meets the runtime requirements (Linux/macOS/Windows with bash-compatible shell).

### Configuration
Configure OSS credentials and endpoint using standard `ossutil` configuration:
```bash
ossutil config
```
You will be prompted to enter:
- Access Key ID
- Access Key Secret
- Endpoint (e.g., `oss-cn-hangzhou.aliyuncs.com`)
- Region

Credentials are stored in `~/.ossutilconfig` by default. Vector storage operations require a vector-enabled bucket.

## 常见问题 (FAQ)

Q: How do I configure authentication for vector storage CLI commands?
A: Use `ossutil config` to set up AccessKey credentials and endpoint. The same configuration applies to all `ossutil` commands, including vector operations. Ensure your account has permissions for vector bucket actions.

Q: What is the difference between `--return-data` and `--return-metadata` in get/list/query commands?
A: `--return-data` controls whether the actual vector embeddings are included in the response. `--return-metadata` controls inclusion of associated metadata (e.g., tags, categories). Both are returned by default if the flags are omitted.

Q: How do I handle large-scale vector uploads or listings?
A: For uploads, prepare data in JSON format and use the `file://` prefix to avoid command-line length limits. For listing large indexes, use `--next-token` from previous responses to paginate through results. You can also use `--segment-count` and `--segment-index` for parallel processing.

Q: What should I do if I get an error about dimension mismatch during `query-vectors`?
A: Ensure the `query-vector` has the same dimension as specified when the index was created with `put-vector-index`. Check index details using `get-vector-index` to verify the configured dimension.

Q: Can I update an existing vector index configuration?
A: No. Vector index parameters (dimension, distance metric, data type) are immutable after creation. To change them, you must delete the index with `delete-vector-index` and recreate it with `put-vector-index`, then re-upload your data.