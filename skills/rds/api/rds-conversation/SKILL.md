---
name: rds-conversation
description: |
  This skill enables developers to use ApsaraDB RDS AI and Vector APIs for conversational AI, vector embedding generation, long-term memory management, and analytical query acceleration. It covers sending chat messages, managing conversation history, modifying feedback, generating embeddings via rds_embedding or rds_ai, creating persistent AI memory with graph support, and enabling DuckDB-based AP query acceleration. Use this skill to build intelligent RDS-powered applications with integrated AI capabilities.
  Trigger: AI, AP acceleration, API, HTAP, SDK, chat, code, conversation, embedding, feedback, get, history, message, modify, programming, qwen, rating, rds_ai, rds_duckdb, review, send, stop, text-embedding, vector, 代码, 分析加速, 反馈, 向量, 对话, 嵌入, 接口, 混合负载, 生成, 编程, 调用
---

# ApsaraDB RDS AI与向量 (AI and Vector)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 发送聊天消息 (Send Chat Message) | — | 同步 | Sends chat messages using the ApsaraDB RDS AI service. |
| 管理对话 (Manage Conversation) | — | 同步 | Get conversation history, messages, and stop conversation tasks. |
| 修改消息反馈 (Modify Message Feedback) | — | 同步 | Modify feedback for AI conversation messages. |
| 生成向量嵌入 (Generate Vector Embedding) | text-embedding-v3, qwen-plus, qwen-max 等 7 个 | 同步 | 使用 rds_embedding 或 rds_ai 扩展 API 生成文本的向量嵌入。 |
| 创建长期记忆 (Create Long-term Memory) | — | 同步 | 使用 API 创建用于 AI 应用的长期记忆。 |
| 启用 AP 查询加速 (Enable AP Query Acceleration) | — | 同步 | 通过 API 启用基于 rds_duckdb 的分析处理查询加速引擎。 |

## 模型选择指南

### 生成向量嵌入 (Generate Vector Embedding)

| 模型 ID | 调用模式 |
|---------|----------|
| text-embedding-v3 | 同步 |
| qwen-plus | 同步 |
| qwen-max | 同步 |
| qwen-turbo | 同步 |
| gte-rerank | 同步 |
| deepseek-r1 | 同步 |
| text-embedding-v2 | 同步 |

## API 调用模式

### 认证方式
Use **Bearer Token** authentication as the primary method for most APIs in this domain.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `DASHSCOPE_API_KEY` (for embedding models) or `MEM0_API_KEY` (for long-term memory)
- For RDS PostgreSQL extensions (`rds_ai`, `rds_embedding`, `rds_duckdb`), authentication is handled via SQL-level API key injection; no HTTP auth is needed.

### 服务端点 (Endpoint)
APIs use multiple base URLs depending on the function:

- **RDS AI Conversation APIs**: `https://api.alibabacloud.com/api/RdsAi/2025-05-07`
- **Text Embedding Models**: 
  - China regions: `https://dashscope.aliyuncs.com/api/v1/services/embeddings/text-embedding/text-embedding`
  - International regions: `https://dashscope-intl.aliyuncs.com/api/v1/services/embeddings/text-embedding/text-embedding`
- **Long-term Memory Service**: `http://<your-host>:80/memory` (self-hosted endpoint)
- **RDS PostgreSQL Extensions**: Executed directly in SQL within your RDS instance (no external endpoint)

Common regions: `cn-hangzhou`, `cn-shanghai`, `ap-southeast-1`

### 同步 (Synchronous)
All APIs in this domain follow a synchronous request-response pattern:
1. Send a POST (or GET for memory retrieval) request with required parameters
2. Receive an immediate JSON response with results or status
3. Handle errors using standard HTTP status codes and `RequestId` for tracing

No polling or streaming is used—responses are returned directly.

## 参数参考

### 发送聊天消息 (Send Chat Message)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Query | string | 是 | The operation that you want to perform. Set the value to ChatMessages. |
| ConversationId | string | 否 | The ID of the conversation. |
| ParentMessageId | string | 否 | The ID of the parent message. |
| Inputs | object | 否 | Additional input context for the model. |

### 管理对话 (Manage Conversation)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| TaskId | string | 是 | The task ID to stop (for ChatMessagesTaskStop). |
| LastId | string | 否 | The ID of the last conversation (for pagination). |
| Limit | string | 否 | Number of entries per page (1–100). |
| Pinned | string | 否 | Specifies whether to pin the application. |
| SortBy | string | 否 | Sorting criteria for conversations. |
| ConversationId | string | 否 | The ID of the conversation (for GetMessages). |
| FirstId | string | 否 | The ID of the first message. |

### 修改消息反馈 (Modify Message Feedback)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| MessageId | string | 否 | The message ID. |
| Rating | string | 否 | The rating of the message. Valid values: like, dislike. |
| Content | string | 否 | Additional feedback content. |

### 生成向量嵌入 (Generate Vector Embedding)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| mname | text | 是 | The model name (e.g., 'text-embedding-v3'). |
| murl | text | 是 | The HTTP endpoint of the model. |
| mauth_header_template | text | 是 | Authorization header template (e.g., 'Authorization: Bearer %s'). |
| mbody_template | text | 是 | POST body template with %s placeholder for input text. |
| membedding_path | text | 是 | JSON path to extract embedding from response (e.g., '->''output''->''embeddings''->0->>''embedding'''). |
| api-key | text | 是 | The API key for the model. |
| texts | text | 是 | The input text to embed. |
| model_name | text | 否 | Model to call (for rds_ai). |
| content | text | 否 | Prompt text (for rds_ai). |

### 创建长期记忆 (Create Long-term Memory)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| messages | array | 是 | List of message objects with role and content. |
| user_id | string | 是 | Unique identifier for the user. |
| agent_id | string | 否 | Identifier for the agent. |
| enable_graph | boolean | 否 | Enable graph-based relationship analysis. |
| query | string | 是 | Text query for memory search. |
| limit | integer | 否 | Maximum number of results to return. |
| memory_id | string | 是 | Unique identifier of the memory. |

### 启用 AP 查询加速 (Enable AP Query Acceleration)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| rds_duckdb.execution | string | 否 | Controls acceleration: 'on' or 'off'. |
| rds_duckdb.worker_threads | integer | 否 | Worker threads (1–255, default: 1). |
| rds_duckdb.memory_limit | integer | 否 | Memory limit in MB (default: 100). |

## 代码示例

### Send Chat Message - curl - all

```bash
POST /v1/chat-messages HTTP/1.1
Host: rdsai.aliyuncs.com
Content-Type: application/json
Authorization: Bearer <your-access-token>

{
  "Query": "ChatMessages"
}
```

### Generate Embedding via HTTP - bash - intl

```bash
curl --location 'https://dashscope-intl.aliyuncs.com/api/v1/services/embeddings/text-embedding/text-embedding' \
--header 'Authorization: Bearer <API-KEY>' \
--header 'Content-Type: application/json' \
--data '{
    "model": "text-embedding-v3",
    "input": {
        "texts": [
            "Windy high sky, apes cry sadly",
            "Clear islet, white sand, birds fly back",
            "Boundless falling leaves rustle down",
            "Endless Yangtze River rolls on"
        ]
    },
    "parameters": {
        "text_type": "query"
    }
}'
```

### Create Long-term Memory - python - all

```python
#!/usr/bin/env python3
'''
Mem0 SDK basic functionality test script.
Performs CRUD operations using MemoryClient.

Usage:
    python test_mem0_sdk_basic.py
'''
import os
import json
import time
from mem0 import MemoryClient

# ============================================

def main():
    # Get configuration from environment variables
    api_key = os.environ.get("MEM0_API_KEY")
    host = os.environ.get("MEM0_HOST")

    print("=" * 60)
    print("Mem0 SDK Basic Functionality Test")
    print("=" * 60)
    print(f"Service endpoint: {host}")

    # Initialize the client
    client = MemoryClient(host=host, api_key=api_key)

    # Test user
    user_id = f"sdk_test_user_{int(time.time())}"
    print(f"Test user: {user_id}")
    print("=" * 60)

    memory_id = None

    try:
        # =================== 1. Add a memory (Add) ===================
        print("\n[1] Add a memory (Add)")
        print("-" * 40)

        messages = [
            {"role": "user", "content": "My name is Zhang San. I work in Beijing and I like playing basketball."},
            {"role": "assistant", "content": "Hi Zhang San! Beijing is a great city, and basketball is a great sport."},
        ]

        result = client.add(messages, user_id=user_id)
        print(f"Add result: {json.dumps(result, ensure_ascii=False, indent=2)}")

        # Wait for processing to complete
        time.sleep(2)

        # =================== 2. Get all memories (Get All) ===================
        print("\n[2] Get all memories (Get All)")
        print("-" * 40)

        all_memories = client.get_all(user_id=user_id)
        print(f"Memory list: {json.dumps(all_memories, ensure_ascii=False, indent=2)}")

        memories = all_memories.get("results", [])
        print(f"Total memories: {len(memories)}")

        if memories:
            memory_id = memories[0]["id"]
            print(f"First memory ID: {memory_id}")

        # =================== 3. Search memories (Search) ===================
        print("\n[3] Search memories (Search)")
        print("-" * 40)

        search_result = client.search("Where does Zhang San work?", user_id=user_id)
        print(f"Search result: {json.dumps(search_result, ensure_ascii=False, indent=2)}")

        # =================== 4. Get a single memory (Get) ===================
        print("\n[4] Get a single memory (Get)")
        print("-" * 40)

        if memory_id:
            single_memory = client.get(memory_id)
            print(f"Memory details: {json.dumps(single_memory, ensure_ascii=False, indent=2)}")
        else:
            print("No available memory ID")

        # =================== 5. Update a memory (Update) ===================
        print("\n[5] Update a memory (Update)")
        print("-" * 40)

        if memory_id:
            new_content = "Zhang San now works in Shanghai and still likes to play basketball"
            update_result = client.update(memory_id, new_content)
            print(f"Update result: {json.dumps(update_result, ensure_ascii=False, indent=2)}")
        else:
            print("No available memory ID")

        # =================== 6. Get memory history (History) ===================
        print("\n[6] Get memory history (History)")
        print("-" * 40)

        if memory_id:
            history = client.history(memory_id)
            print(f"History: {json.dumps(history, ensure_ascii=False, indent=2)}")
        else:
            print("No available memory ID")

        # =================== 7. Delete a single memory (Delete) ===================
        print("\n[7] Delete a single memory (Delete)")
        print("-" * 40)

        if memory_id:
            delete_result = client.delete(memory_id)
            print(f"Delete result: {json.dumps(delete_result, ensure_ascii=False, indent=2)}")
        else:
            print("No available memory ID")

    except Exception as e:
        print(f"\nError: {e}")
        import traceback
        traceback.print_exc()
        return 1

    return 0

if __name__ == "__main__":
    exit(main())
```

### Enable AP Query Acceleration - sql - all

```sql
CREATE EXTENSION rds_duckdb;

SELECT rds_duckdb.create_duckdb_table('local_table_name');

SET rds_duckdb.execution = on;
SET rds_duckdb.worker_threads = 32;
SET rds_duckdb.memory_limit = 16384;

-- Run accelerated analytical queries
SELECT COUNT(*), AVG(salary) FROM local_table_name WHERE department = 'Engineering';
```

### Use rds_ai for Embedding - sql - all

```sql
CREATE EXTENSION IF NOT EXISTS rds_ai CASCADE;

SELECT rds_ai.embed('A strong wind blows from a high sky, and monkeys cry sadly.');

SELECT * FROM rds_ai.retrieve(
  'Why is PostgreSQL considered the most advanced open-source database?',
  'public', 'test_rag', 'chunk', 'embedding'
);

SELECT rds_ai.update_model('qwen-plus', 'token', 'sk-****');
```

### Register Embedding Model - sql - china

```sql
CREATE EXTENSION vector;
CREATE EXTENSION rds_embedding;

SELECT rds_embedding.add_model(
    'text-embedding-v3',
    'https://dashscope.aliyuncs.com/api/v1/services/embeddings/text-embedding/text-embedding',
    'Authorization: Bearer sk-****',
    '{"input":{"texts":["%s"]},"model":"text-embedding-v3","parameters":{"text_type":"query"}}',
    '->''output''->''embeddings''->0->>''embedding'''
);
```

### Stop Conversation Task - json - all

```json
{
  "RequestId": "FE9C65D7-930F-57A5-A207-8C396329****",
  "Result": "success"
}
```

## 常见问题

Q: How do I authenticate when calling the text embedding API?
A: Use a Bearer Token in the `Authorization` header: `Authorization: Bearer <your-api-key>`. Obtain your API key from Alibaba Cloud DashScope console and store it securely (e.g., in `DASHSCOPE_API_KEY` environment variable).

Q: Can I use custom models with rds_embedding or rds_ai?
A: Yes. Both extensions support registering external models by providing the model URL, auth header template, request body template, and JSON path to extract embeddings or responses. This allows integration with any HTTP-compatible embedding or LLM service.

Q: What regions are supported for the embedding APIs?
A: Use `https://dashscope.aliyuncs.com` for China regions (e.g., cn-hangzhou, cn-shanghai) and `https://dashscope-intl.aliyuncs.com` for international regions (e.g., ap-southeast-1, cn-shanghai).

Q: How do I enable graph-based relationships in long-term memory?
A: Set `enable_graph=true` in your memory creation or search requests. The system will automatically extract entities and relationships from messages and build a knowledge graph for enhanced retrieval.

Q: Do I need to modify my SQL queries to use rds_duckdb acceleration?
A: No. Once you enable `rds_duckdb.execution = on` and create DuckDB tables, existing analytical SQL queries automatically benefit from columnar storage and vectorized execution without code changes.