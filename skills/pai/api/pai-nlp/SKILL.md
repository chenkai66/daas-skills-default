---
name: pai-nlp
description: |
  This skill covers the Platform for AI (PAI) 文本处理 (Text Processing) APIs, including training Chinese word segmentation models using Alibaba Word Segmenter (AliWS) and computing top-N string similarity between tables. It supports synchronous API calls via PAI SQL commands and Java-based online prediction clients. Use this for NLP preprocessing, lexical analysis, entity recognition, and fuzzy matching tasks in batch or real-time scenarios.
  Trigger: API, NLP, SDK, aliws, code, natural language processing, programming, string similarity, word segmentation, 代码, 字符串相似度, 接口, 编程, 调用, 分词, 模型训练, 在线预测, 离线预测, 相似度计算, Top N, PAI, 阿里云, 文本分析, 中文分词, 实体识别
---

# Platform for AI (PAI) 文本处理 (Text Processing)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 训练分词模型 (Train Word Segmentation Model) | aliws 等 1 个 | 同步 | Trains a Chinese word segmentation model using the Alibaba Word Segmenter (AliWS) lexical analysis system |
| 计算字符串相似度Top N (Calculate String Similarity Top N) | — | 同步 | Calculates string similarity between rows in an input table and a mapping table, returning the top N closest matches |

## API 调用模式

### 认证方式
The primary authentication method is **implicit session context** within Alibaba Cloud PAI environments (e.g., PAI-Studio, MaxCompute). No explicit API key or token is required when running jobs inside the PAI platform.

- When using the `pai` command in PAI-Studio or MaxCompute SQL, authentication is handled automatically by the runtime environment.
- For online prediction via Java SDK, credentials are managed through the PAI Predict Client initialization (typically configured via project-level access control).
- Environment variables like `ALIBABA_CLOUD_ACCESS_KEY_ID` are **not used** for these specific text processing components; rely on platform-managed identity instead.

### 服务端点 (Endpoint)
These APIs are invoked through **PAI SQL commands** executed in MaxCompute or PAI-Studio, not via HTTP REST endpoints.

- Base execution pattern: `pai -name <component_name> -project algo_public [parameters]`
- Supported regions: all Alibaba Cloud regions where PAI and MaxCompute are available (e.g., cn-hangzhou, cn-shanghai, cn-beijing)
- Online prediction uses internal PAI service endpoints; no public URL is exposed to users

### 同步调用模式
Both functions use a **synchronous batch execution model**:

1. Submit a PAI SQL job with required parameters
2. The system runs the job to completion in the backend
3. Output is written directly to a specified MaxCompute table (for training or similarity results)
4. For trained models, deploy separately using `create onlinemodel` SQL command
5. Online prediction then uses the deployed model via Java/Python SDKs with synchronous `syncPredict` calls

No polling or streaming is involved—jobs block until completion within the PAI execution framework.

## 参数参考

### 训练分词模型 (Train Word Segmentation Model)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| outputModelName | string | 是 | Name of the output model |
| colName | string | 否 | Column name of the text for prediction |
| tokenizer | string | 否 | Segmentation domain. TAOBAO_CHN for e-commerce and product text; INTERNET_CHN for general web content. |
| enableDfa | boolean | 否 | Detect simple entities |
| enablePersonNameTagger | boolean | 否 | Detect person names |
| enableOrgnizationTagger | boolean | 否 | Detect organization names |
| enablePosTagger | boolean | 否 | Perform part-of-speech tagging |
| enableTelephoneRetrievalUnit | boolean | 否 | Detect phone numbers |
| enableTimeRetrievalUnit | boolean | 否 | Detect time expressions |
| enableDateRetrievalUnit | boolean | 否 | Detect date expressions |
| enableNumberLetterRetrievalUnit | boolean | 否 | Detect numbers and letters |
| enableChnNumMerge | boolean | 否 | Merge Chinese numerals into a single retrieval unit |
| enableNumMerge | boolean | 否 | Merge Arabic numerals into a single retrieval unit |
| enableChnTimeMerge | boolean | 否 | Merge Chinese time expressions into a semantic unit |
| enableChnDateMerge | boolean | 否 | Merge Chinese date expressions into a semantic unit |
| enableSemanticTagger | boolean | 否 | Perform semantic tagging |

### 计算字符串相似度Top N (Calculate String Similarity Top N)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| inputTableName | string | 是 | Name of the input table |
| mapTableName | string | 是 | Name of the mapping table |
| outputTableName | string | 是 | Name of the output table |
| inputSelectedColName | string | 否 | Column from the input table to use for similarity calculation |
| mapSelectedColName | string | 是 | Column from the mapping table to use for similarity calculation |
| method | string | 否 | Similarity method to use |
| k | integer | 否 | Substring length. Required when method is ssk, cosine, or simhash_hamming_sim |
| lambda | float | 否 | Matching string weight. Required when method is ssk or simhash_hamming_sim |
| coreNum | integer | 否 | Number of CPU cores to allocate |
| memSizePerCore | integer | 否 | Memory per CPU core (MB) |

## 代码示例

### Train Word Segmentation Model - SQL - all

```sql
pai -name split_word_model
    -project algo_public
    -DoutputModelName=aliws_model
```

### Deploy Trained Model for Online Prediction - SQL - all

```sql
create onlinemodel ning_test_aliws_model_2 -offlinemodelName ning_test_aliws_model -instanceNum 1 -cpu 100 -memory 4096;
```

### Online Prediction with Java SDK - Java - all

```java
// Online prediction (Java)
KVJsonRequest request = new KVJsonRequest();
Map<String, JsonFeatureValue> row = request.addRow();
row.put(col_name, new JsonFeatureValue("The big data algorithm platform is a new platform"));
KVJsonResponse res = predictClient.syncPredict(new JsonPredictRequest(project_name, model_name, request));
List<ResponseItem> ri = res.getOutputs();
for (ResponseItem item : ri) {
    System.out.println(item.getOutputLabel());
}
```

### Offline Batch Prediction - SQL - all

```sql
-- Offline batch segmentation
pai -name prediction
    -DmodelName=ning_test_aliws_model
    -DinputTableName=ning_test_aliws
    -DoutputTableName=ning_test_aliws_offline_predict;
```

### Compute String Similarity Top N - SQL - all

```sql
PAI -name string_similarity_topn
    -project algo_public
    -DinputTableName="pai_test_string_similarity_topn"
    -DoutputTableName="pai_test_string_similarity_topn_output"
    -DmapTableName="pai_test_string_similarity_map_topn"
    -DinputSelectedColName="col0"
    -DmapSelectedColName="col1"
```

## 常见问题

Q: Do I need an API key to call these PAI text processing APIs?
A: No. These components are executed within Alibaba Cloud PAI or MaxCompute environments where authentication is handled implicitly by the platform. You do not need to provide API keys, tokens, or credentials in your code.

Q: Can I use these APIs outside of PAI Studio or MaxCompute?
A: The training and batch similarity APIs require execution inside MaxCompute via PAI SQL commands. Online prediction requires deployment as a PAI online model and uses the PAI Predict Client SDK, which only works within Alibaba Cloud VPC or authorized environments.

Q: What tokenizer options are available for the AliWS model?
A: The `tokenizer` parameter supports `TAOBAO_CHN` (optimized for e-commerce and product descriptions) and `INTERNET_CHN` (for general web and social media text). Choose based on your input text domain.

Q: How do I retrieve results from the string similarity computation?
A: Results are written directly to the MaxCompute table specified by `outputTableName`. The output includes the original input row, the top N matched entries from the mapping table, and their similarity scores.

Q: Is real-time (streaming) word segmentation supported?
A: Not directly through this API. However, after training and deploying a model as an online service, you can perform low-latency synchronous predictions via the Java or Python PAI Predict Client, which serves as a near real-time solution.