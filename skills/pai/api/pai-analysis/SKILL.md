---
name: pai-analysis
description: |
  This skill enables developers to use the Platform for AI (PAI) Data Science APIs for statistical analysis, time series forecasting, and recommendation systems. It covers synchronous API calls to compute percentiles, perform ARIMA-based time series prediction using x13_auto_arima, and calculate item similarity via collaborative filtering (etrec). All operations run on MaxCompute tables and are invoked via PAI command syntax. Use this for data preprocessing, outlier detection, demand forecasting, and building recall stages in recommendation pipelines.
  Trigger: API, ARIMA, SDK, code, collaborative filtering, data analysis, etrec, item similarity, percentile, programming, recommendation system, time series analysis, x13_auto_arima, 代码, 接口, 编程, 调用
---

# Platform for AI (PAI) 数据科学 (Data Science)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 计算百分位数 (Compute Percentiles) | 同步 | Computes 101 quantile values (0th–100th percentile) for columns in a MaxCompute table to understand data distribution or detect outliers. |
| 时间序列预测 (Time Series Forecasting) | 同步 | Automatically selects optimal ARIMA models using x13_auto_arima for time series forecasting with seasonal adjustment. |
| 物品相似度计算 (Item Similarity Computation) | 同步 | Uses item-based collaborative filtering (etrec) to compute top-N similar items from user-item interaction data. |

## API 调用模式

### 认证方式
The primary authentication method is **implicit through Alibaba Cloud account context** when running in PAI Studio or MaxCompute environments. No explicit API key or header is required for the PAI command-line interface used by these components.

- When invoking via `PAI -name ...` commands in MaxCompute SQL scripts, authentication is handled automatically by the underlying Alibaba Cloud infrastructure.
- For programmatic access outside PAI Studio (e.g., via SDKs), use standard Alibaba Cloud credentials (`ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`) with the appropriate RAM permissions for PAI and MaxCompute.
- Do not include `Authorization` headers in PAI command examples—these are internal orchestration APIs, not RESTful endpoints.

### 服务端点 (Endpoint)
These APIs are **not RESTful HTTP services** but are executed as **PAI commands within MaxCompute SQL scripts**. They run inside the Alibaba Cloud PAI environment and do not expose public HTTP endpoints.

- Base execution pattern: `PAI -name <component_name> -project algo_public [parameters]`
- Supported regions: All Alibaba Cloud regions that support PAI and MaxCompute (e.g., `cn-hangzhou`, `cn-shanghai`, `cn-beijing`)
- The actual computation occurs on MaxCompute clusters; no direct service endpoint URL is used in client code.

### 同步调用模式
All functions in this domain use a **synchronous batch execution model** via PAI commands:

1. Submit a `PAI -name ...` statement as part of a MaxCompute SQL script.
2. The PAI engine schedules the job on a backend cluster.
3. Execution blocks until completion (success or failure).
4. Output tables (e.g., `outputTableName`, `outputPredictTableName`) are written to MaxCompute upon success.
5. No polling or result fetching is needed—the job completes atomically.

Example flow:
```sql
-- Submit job
PAI -name Percentile ... ;

-- Immediately after, output table is ready for SELECT
SELECT * FROM maple_test_percentile_3col_output;
```

## 参数参考

### 计算百分位数 (Compute Percentiles)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| inputTableName | string | 是 | Name of the input table. |
| outputTableName | string | 是 | Name of the output table. |
| colName | string | 否 | Names of the columns to compute. Default: all columns. Separate multiple column names with commas (,). |
| inputPartitions | string | 否 | Partitions in the input formulate. Format: partition_name=value or name1=value1,name2=value2. |
| predictInputTableName | string | 否 | Name of the prediction table. When set, the component generates a prediction result. |
| predictOutputTableName | string | 否 | Name of the output prediction table. Used with predictInputTableName. |
| lifecycle | integer | 否 | Lifecycle of the output table. Must be a positive integer. |
| coreNum | integer | 否 | Number of cores. Valid values: 1–9999. Used with memSizePerCore. |
| memSizePerCore | integer | 否 | Memory per core, in MB. Valid values: 1024–65536. |

### 时间序列预测 (Time Series Forecasting)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| inputTableName | string | 是 | Name of the input table. |
| seqColName | string | 是 | Time series column. Sorts values in the value column. |
| valueColName | string | 是 | Value column. |
| start | string | 否 | Start time of the time series. Format: year.seasonal, such as 1986.1. |
| frequency | integer | 否 | Time series frequency. Positive integer in (0,12]. 12 = monthly. |
| maxOrder | integer | 否 | Maximum values of p and q. Range: [0,4]. |
| maxSeasonalOrder | integer | 否 | Maximum values of seasonal p and q. Range: [0,2]. |
| maxDiff | integer | 否 | Maximum non-seasonal differencing order d. Range: [0,2]. |
| maxSeasonalDiff | integer | 否 | Maximum seasonal differencing order d. Range: [0,1]. |
| diff | integer | 否 | Non-seasonal differencing order d. Overrides maxDiff if set. -1 = unspecified. |
| seasonalDiff | integer | 否 | Seasonal differencing order d. Overrides maxSeasonalDiff if set. -1 = unspecified. |
| predictStep | integer | 否 | Number of prediction entries. Range: (0,365]. |
| confidenceLevel | double | 否 | Confidence level for prediction intervals. Range: (0,1). |
| outputPredictTableName | string | 是 | Output prediction table. |
| outputDetailTableName | string | 是 | Output details table. |

### 物品相似度计算 (Item Similarity Computation)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| userColName | string | 是 | The name of the user column in the input table. |
| itemColName | string | 是 | The name of the item column in the input table. |
| similarityType | string | 否 | Algorithm: wbcosine, asymcosine, or jaccard. |
| topN | integer | 否 | Maximum number of similar items per item in output. |
| minUserBehavior | integer | 否 | Minimum interactions per user to be included. |
| maxUserBehavior | integer | 否 | Maximum interactions per user to be included. |
| alpha | float | 否 | Smoothing factor for asymcosine. Range: (0,1). |
| weight | float | 否 | Weight index for asymcosine. |
| inputTableName | string | 是 | The name of the input table. |
| outputTableName | string | 是 | The name of the output table. |

## 代码示例

### Compute Percentiles - SQL - All Regions

```sql
PAI -name Percentile
     -project algo_public
     -DinputTableName=maple_test_percentile_3col_input
     -DcolName=col0,col1,col2 -DoutputTableName=maple_test_percentile_3col_output;
```

### Time Series Forecasting with x13_auto_arima - SQL - All Regions

```sql
PAI -name x13_auto_arima
    -project algo_public
    -DinputTableName=pai_ft_x13_arima_input
    -DseqColName=id
    -DvalueColName=number
    -Dstart=1949.1
    -Dfrequency=12
    -DmaxOrder=4
    -DmaxSeasonalOrder=2
    -DmaxDiff=2
    -DmaxSeasonalDiff=1
    -DpredictStep=12
    -DoutputPredictTableName=pai_ft_x13_arima_auto_out_predict
    -DoutputDetailTableName=pai_ft_x13_arima_auto_out_detail
```

### Item Similarity via Collaborative Filtering (etrec) - SQL - All Regions

```sql
PAI -name pai_etrec
    -project algo_public
    -DsimilarityType="wbcosine"
    -Dweight="1"
    -DminUserBehavior="2"
    -Dlifecycle="28"
    -DtopN="2000"
    -Dalpha="0.5"
    -DoutputTableName="etrec_test_result"
    -DmaxUserBehavior="500"
    -DinputTableName="etrec_test_input"
    -DuserColName="user"
    -DitemColName="item";
```

### Full Workflow: Percentile + Prediction - SQL - All Regions

```sql
-- Step 1: Compute percentiles for normalization reference
PAI -name Percentile
    -project algo_public
    -DinputTableName=user_features_raw
    -DcolName=click_rate,dwell_time
    -DoutputTableName=feature_percentiles;

-- Step 2: Use percentiles to normalize new data (conceptual; actual prediction requires additional components)
-- Note: predictInputTableName triggers prediction mode in some PAI components
PAI -name Percentile
    -project algo_public
    -DinputTableName=feature_percentiles
    -DpredictInputTableName=new_user_batch
    -DpredictOutputTableName=new_user_normalized
    -DpredictSelectedColNames=click_rate,dwell_time;
```

## 常见问题

Q: Do I need an API key to call these PAI Data Science functions?
A: No. These functions are invoked via PAI commands inside MaxCompute SQL scripts within the Alibaba Cloud PAI environment. Authentication is implicit through your cloud account context. For external orchestration, use standard Alibaba Cloud AccessKey credentials.

Q: Can I call these APIs over HTTP like typical REST services?
A: No. These are not HTTP-based APIs. They are executed as `PAI -name ...` statements in MaxCompute SQL. You must run them in PAI Studio, DataWorks, or via MaxCompute client tools that support PAI commands.

Q: What format should my input data be in?
A: Input data must reside in MaxCompute tables. For time series, you need at least two columns: one for sequence/time (e.g., timestamp or ID) and one for values. For collaborative filtering, you need user and item columns representing interactions.

Q: How do I retrieve the results after running a job?
A: Results are written directly to the MaxCompute output tables you specify (e.g., `outputTableName`). After the PAI command completes, you can query these tables using standard MaxCompute SQL `SELECT` statements.

Q: Are there rate limits or quotas for these functions?
A: Yes. Usage is subject to your MaxCompute and PAI resource quotas, including CPU, memory, and storage limits. Long-running or large-scale jobs may require quota increases via the Alibaba Cloud console. Check your project’s resource usage in the PAI or MaxCompute dashboard.