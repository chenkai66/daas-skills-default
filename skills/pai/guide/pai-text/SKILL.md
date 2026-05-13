---
name: pai-text
description: |
  This guide covers step-by-step console operations for Platform for AI (PAI) 文本处理 (Text Processing) tasks, including sentence splitting, word segmentation, stop word filtering, N-gram counting, document similarity, keyword extraction, PMI calculation, text summarization, PLDA topic modeling, Word2Vec training, and prediction workflows for text summarization and machine reading comprehension. It provides navigation paths, UI element names, form field details, and prerequisites for each operation in the PAI Designer or Machine Learning Designer console.
  Trigger: MRC, PLDA, PMI, Word2Vec, console, dashboard, document similarity, keyword extraction, machine reading comprehension, ngram, predict, sentence splitting, split word, stop word, text analysis, text generation, text mining, text processing, text summarization, topic model, training, 控制台, 操作, 文本分析, 文本处理, 文本挖掘, 文本生成, 机器阅读理解, 界面, 管理台, 页面
---

# Platform for AI (PAI) 文本处理 (Text Processing) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 句子分割 (Sentence Splitting) | Machine Learning Designer > Pipeline Editor > Component Configuration | Access to Machine Learning Designer platform, Input table with document content | Splits document text into individual sentences using punctuation marks |
| 分词 (Split Word) | PAI Designer > Workflow Canvas > Split Word Component | A table with text data to tokenize, Understanding of PAI Designer workflow | Tokenizes text using Alibaba Word Segmenter with optional POS/semantic tagging |
| 过滤停用词 (Stop Word Filter) | Designer > Workflow > Configure Component | A tokenized text table, A stop word table | Removes stop words from tokenized text columns |
| N元语法计数 (Ngram Count) | PAI > Machine Learning Designer > Pipeline Editor | Access to Platform for AI (PAI), Input table with sentences, Optional bag-of-words table | Generates and counts n-gram frequencies across a corpus |
| 计算文档相似度 (Calculate Document Similarity) | Machine Learning Designer > Pipeline > Configure Component | Access to Machine Learning Designer, Understanding of text data processing, Familiarity with MaxCompute | Calculates similarity between two text columns using multiple algorithms |
| 关键词提取 (Keyword Extraction) | Console > PAI > Designer > Workflow Page > Add Component | A table with document IDs and tokenized content, Understanding of TextRank algorithm | Extracts top keywords using the TextRank algorithm |
| 计算PMI (Calculate PMI) | Console > Machine Learning Designer > Pipelines > Configure Component | Access to Machine Learning Designer, A dataset with text documents | Computes pointwise mutual information for word co-occurrence |
| 文本摘要 (Text Summarization) | PAI Designer > Workflow Page | Add the Sentence Splitting component upstream, Prepared input table with document IDs and sentences | Performs extractive summarization using TextRank |
| 配置PLDA (Configure PLDA) | Console > PAI > Machine Learning Designer > PLDA Component | PAI workspace access, Input data in sparse matrix format, Optional Convert Row/Column/Value to KV Pair component | Configures Latent Dirichlet Allocation for topic modeling |
| 训练Word2Vec模型 (Train Word2Vec Model) | Console > PAI > Workflow Designer > Word2Vec Component | Word Count component as upstream input, Vocabulary table with word statistics | Trains neural word embedding models (skip-gram or CBOW) |
| 文本摘要预测 (Text Summarization Predict) | Console > PAI > Text Summarization Train > Text Summarization Predict | Activated OSS, Authorized Machine Learning Studio to access OSS | Runs batch predictions using trained text summarization models |
| 训练文本摘要模型 (Train Text Summarization Model) | PAI Console > Workflows > Create Workflow | Connected Sentence Split component upstream, Uploaded datasets to OSS | Trains Transformer-based models for text summarization |
| 机器阅读理解预测 (Machine Reading Comprehension Predict) | Console > PAI > Machine Learning Designer > Pipeline Editor | Access to Machine Learning Designer, OSS bucket with prediction dataset, Configured training component | Performs batch predictions for machine reading comprehension |

## 操作步骤

### 句子分割 (Sentence Splitting)

**Navigation**: Machine Learning Designer > Pipeline Editor > Component Configuration

**Prerequisites**:
- Access to Machine Learning Designer platform
- Input table with document content

**Steps**:

1. Navigate to the pipeline page
   - Element: **Fields Setting tab** (tab) — top of the pipeline editor

2. Set input columns and delimiters
   - Element: **Fields Setting tab** (tab) — top of the pipeline editor

3. Adjust compute resources if needed
   - Element: **Tuning tab** (tab) — top of the pipeline editor

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Column of Marked Document IDs | text_input | Yes | — | The name of the document ID column in the input table. |
| Marked Document Content Column | text_input | Yes | — | The name of the document content column in the input table. |
| Sentence Delimiter Set | text_input | No | ., !, ? | The punctuation characters that mark sentence boundaries. |
| Cores | number_input | No | — | The number of cores to use for processing. |
| Memory Size per Core | number_input | No | — | The memory allocated to each core. |

### 分词 (Split Word)

**Navigation**: PAI Designer > Workflow Canvas > Split Word Component

**Prerequisites**:
- A table with text data to tokenize
- Understanding of PAI Designer workflow

**Steps**:

1. Open the Split Word component configuration panel
   - Element: **Split Word** (button) — Workflow canvas
   - Notes: Click the Split Word component on the workflow canvas to open its configuration panel.

2. Select the column to tokenize
   - Element: **Column Name** (text_input) — Fields Setting tab

3. Configure recognition options
   - Element: **Recognition Options** (dropdown) — Parameters Setting tab
   - Notes: Select the entity types to detect, such as person names, organization names, etc.

4. Select tokenizer type
   - Element: **Filter** (dropdown) — Parameters Setting tab
   - Notes: Choose between TAOBAO_CHN and INTERNET_CHN tokenizers.

5. Enable POS tagging
   - Element: **Pos Tagger** (checkbox) — Parameters Setting tab
   - Notes: Check this box to add POS tags to each token.

6. Enable semantic tagging
   - Element: **Semantic Tagger** (checkbox) — Parameters Setting tab
   - Notes: Check this box to add semantic tags to each token.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Column Name | text_input | Yes | — | The column to tokenize. |
| Tokenizer | dropdown | No | TAOBAO_CHN, INTERNET_CHN | The tokenizer type. |
| Enable POS Tagger | checkbox | No | — | Whether to add POS tags to each token. |
| Enable Semantic Tagger | checkbox | No | — | Whether to add semantic tags to each token. |

### 过滤停用词 (Stop Word Filter)

**Navigation**: Designer > Workflow > Configure Component

**Prerequisites**:
- A tokenized text table
- A stop word table

**Steps**:

1. Configure parameters
   - Element: **Fields Setting** (tab) — top panel
   - Notes: Select the columns to filter and specify multiple columns with commas.

2. Set execution parameters
   - Element: **Execution Tuning** (tab) — top panel
   - Notes: Memory size and number of cores are automatically allocated by the system.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Column to Filter | dropdown | Yes | words_seg1, words_seg2, other_columns | Select the columns to filter. |
| Number of cores | text_input | No | Automatically allocated | Set the number of cores for the computation. |
| Memory size | text_input | No | Automatically allocated | Set the memory size per core. |

### N元语法计数 (Ngram Count)

**Navigation**: PAI > Machine Learning Designer > Pipeline Editor

**Prerequisites**:
- Access to Platform for AI (PAI)
- Input table with sentences
- Optional bag-of-words table

**Steps**:

1. Drag the N-gram Counting component onto the canvas
   - Element: **N-gram Counting** (panel) — Pipeline canvas
   - Notes: Available in the component library under 'Text Processing' category

2. Configure parameters in the right panel
   - Element: **Parameter Panel** (panel) — Right side of the canvas
   - Notes: Includes settings for input columns, vocabulary tables, and processing options

3. Set the maximum n-gram length
   - Element: **Maximum N-gram Length** (text_input) — Parameters section
   - Notes: Default value is 3

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Column of Sentences in Input Table | dropdown | Yes | col0, col1, col2 | The column that contains the sentences to process. |
| Maximum N-gram Length | number_input | No | — | The maximum n-gram length to generate. |
| Core Number | number_input | No | — | The number of cores to allocate. |

### 计算文档相似度 (Calculate Document Similarity)

**Navigation**: Machine Learning Designer > Pipeline > Configure Component

**Prerequisites**:
- Access to Machine Learning Designer
- Understanding of text data processing
- Familiarity with MaxCompute

**Steps**:

1. Open the pipeline page in Machine Learning Designer
   - Element: **Pipeline page** (tab) — Main dashboard

2. Navigate to the Fields setting tab
   - Element: **Fields setting tab** (tab) — Component configuration panel

3. Select the first and second columns for similarity calculation
   - Element: **First column for similarity calculation** (dropdown) — Fields setting tab
   - Notes: Defaults to the first string column in the table

4. Select the similarity calculation method
   - Element: **Similarity calculation method** (dropdown) — Parameters setting tab
   - Notes: Valid values: levenshtein, levenshtein_sim, lcs, lcs_sim, ssk, cosine, simhash_hamming, simhash_hamming_sim

5. Configure additional parameters like substring length and weight
   - Element: **Substring length** (text_input) — Parameters setting tab
   - Notes: Active when the method is ssk or cosine

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| First column for similarity calculation | dropdown | Yes | — | The first input column. Defaults to the first string column in the table. |
| Second column for similarity calculation | dropdown | Yes | — | The second input column. Defaults to the second string column in the table. |
| Similarity calculation method | dropdown | No | levenshtein, levenshtein_sim, lcs, lcs_sim, ssk, cosine, simhash_hamming, simhash_hamming_sim | The algorithm to use. |
| Substring length | number_input | No | — | The value of k — the number of words combined into each unit for comparison. Active when the method is levenshtein, ssk, or cosine. |
| Matching word pair weight | number_input | No | — | The lambda weight applied to matched word pairs in SSK. Active when the method is ssk. |

### 关键词提取 (Keyword Extraction)

**Navigation**: Console > PAI > Designer > Workflow Page > Add Component

**Prerequisites**:
- A table with document IDs and tokenized content
- Understanding of TextRank algorithm

**Steps**:

1. Add the Keyword Extraction component to the workflow
   - Element: **Keyword Extraction** (panel) — Designer workflow page
   - Notes: Available in the Designer workflow page.

2. Configure parameters in the right-side panel
   - Element: **Document ID column** (text_input) — Right-side panel
   - Notes: Select the column containing document IDs.

3. Select the column with tokenized document content
   - Element: **Word segmentation results** (text_input) — Right-side panel
   - Notes: Choose the column with tokenized words.

4. Set the number of keywords to output
   - Element: **Number of keywords to output** (text_input) — Right-side panel
   - Notes: Adjust the value as needed.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Document ID column | dropdown | Yes | docid | The column containing document IDs. |
| Word segmentation results | dropdown | Yes | word | The column containing tokenized document content. |
| Number of keywords to output | number_input | No | — | Number of top keywords to return. |
| Window size | number_input | No | — | Word co-occurrence window size for TextRank. |
| Damping coefficient | number_input | No | — | TextRank damping coefficient. |
| Maximum iterations | number_input | No | — | Maximum number of TextRank iterations. |
| Convergence coefficient | number_input | No | — | Residual threshold for convergence. |
| Number of cores | number_input | No | Auto | Worker count. |
| Memory per core | number_input | No | Auto | Memory per worker, in MB. |

### 计算PMI (Calculate PMI)

**Navigation**: Console > Machine Learning Designer > Pipelines > Configure Component

**Prerequisites**:
- Access to Machine Learning Designer
- A dataset with text documents

**Steps**:

1. Navigate to the pipeline page in Machine Learning Designer
   - Element: **Pipeline Page** (tab) — Main dashboard
   - Notes: Ensure you have created or selected a pipeline.

2. Select the PMI component
   - Element: **PMI Component** (button) — Component library
   - Notes: Drag and drop the PMI component into the pipeline canvas.

3. Configure parameters in the Fields setting tab
   - Element: **Fields setting** (tab) — Right-side panel
   - Notes: Select the document column containing words separated by spaces.

4. Configure parameters in the Parameters setting tab
   - Element: **Parameters setting** (tab) — Right-side panel
   - Notes: Set minimum frequency, window size, and other parameters as needed.

5. Configure resource settings in the Tuning tab
   - Element: **Tuning** (tab) — Right-side panel
   - Notes: Adjust computing cores and memory size per core for optimal performance.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Columns of documents with words separated with spaces | dropdown | Yes | doc, text, content | Select the document column whose words are separated by spaces. |
| Minimum frequency of words | number_input | No | — | Words appearing fewer times than this threshold are filtered out. |
| Window size | number_input | No | All words in the row | The number of words to the right of the current word that form the co-occurrence window. |
| Computing cores | number_input | No | Determined by the system | Number of CPU cores for the calculation. |
| Memory size per core (unit: MB) | number_input | No | Determined by the system | Memory allocated to each core. |

### 文本摘要 (Text Summarization)

**Navigation**: PAI Designer > Workflow Page

**Prerequisites**:
- Add the Sentence Splitting component upstream in your workflow
- Have a prepared input table with document IDs and sentences

**Steps**:

1. Configure the Text Summarization component
   - Element: **Fields setting** (tab) — Designer workflow page

2. Select the column that contains document IDs
   - Element: **Column for document ID** (text_input) — Fields setting tab

3. Select the sentence column
   - Element: **Sentence column** (text_input) — Fields setting tab

4. Set the number of key sentences to output
   - Element: **Number of key sentences to output** (text_input) — Parameters setting tab
   - Notes: Default: 3

5. Choose the sentence similarity calculation method
   - Element: **Sentence similarity calculation method** (dropdown) — Parameters setting tab
   - Notes: Options: lcs_sim, levenshtein_sim, ssk, cosine

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Column for document ID | text_input | Yes | — | The name of the column that contains document IDs. |
| Sentence column | text_input | Yes | — | The column that contains sentences. Only one column can be specified. |
| Number of key sentences to output | number_input | No | — | The number of key sentences to include in the summary. |
| Sentence similarity calculation method | dropdown | No | lcs_sim, levenshtein_sim, ssk, cosine | The algorithm used to measure sentence similarity. |
| Weight of matching string | number_input | No | — | Applies only when the similarity method is ssk. |
| Length of substring | number_input | No | — | Applies only when the similarity method is ssk or cosine. |
| Damping factor | number_input | No | — | Controls the probability of random traversal in the TextRank graph. |
| Maximum iterations | number_input | No | — | The maximum number of TextRank iterations. |
| Convergence coefficient | number_input | No | — | The threshold for declaring convergence. |

### 配置PLDA (Configure PLDA)

**Navigation**: Console > PAI > Machine Learning Designer > PLDA Component

**Prerequisites**:
- A PAI workspace with Machine Learning Designer access
- Input data in sparse matrix format (key-value pairs of word IDs and frequencies)
- Optional: Convert Row, Column, and Value to KV Pair component if data is not already in key-value format

**Steps**:

1. Click the PLDA component on the pipeline canvas
   - Element: **PLDA** (button) — pipeline canvas

2. Configure parameters in the right panel
   - Element: **Fields Setting tab** (tab) — right panel
   - Notes: Select feature columns for LDA training

3. Configure parameters in the Parameters Setting tab
   - Element: **Parameters Setting tab** (tab) — right panel
   - Notes: Set number of topics, alpha, beta, and other parameters

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Feature columns | dropdown | Yes | All columns, Selected columns | The columns used as input for LDA training |
| Topics | number_input | Yes | — | The number of topics (K). Valid values: 2–500. |
| Alpha | number_input | No | — | Prior Dirichlet parameter for the document-topic distribution P(z/d). |
| Beta | number_input | No | — | Prior Dirichlet parameter for the topic-word distribution P(w/z). |
| Burn-in iterations | number_input | No | — | Warm-up iterations before sampling begins. |
| Total iterations | number_input | No | — | Total number of Gibbs sampling iterations. |
| Enable sparse | toggle | No | true, false | Input data format: true for key-value pairs, false for word segmentation results |

### 训练Word2Vec模型 (Train Word2Vec Model)

**Navigation**: Console > PAI > Workflow Designer > Word2Vec Component

**Prerequisites**:
- A Word Count component as upstream input
- A vocabulary table with word statistics

**Steps**:

1. Open the workflow designer
   - Element: **Designer** (tab) — top navigation panel
   - Notes: Navigate to the workflow page where you can configure components.

2. Select the Word2Vec component
   - Element: **Fields Setting** (tab) — left navigation panel
   - Notes: Configure the input and output parameters for the Word2Vec component.

3. Select the word column
   - Element: **Select Word Column** (dropdown) — Fields Setting tab
   - Notes: Choose the column containing words for training.

4. Configure model parameters
   - Element: **Parameters Setting** (tab) — left navigation panel
   - Notes: Adjust parameters like word feature dimension, language model, and window size.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Select Word Column | dropdown | Yes | word_column_1, word_column_2, word_column_3 | The column of words to use for training. |
| Word Feature Dimension | number_input | Yes | — | The number of feature dimensions for words. |
| Language Model | dropdown | Yes | skip-gram model, cbow model | The language model used for training. |
| Word Window Size | number_input | Yes | — | The size of the word window. |
| Use Random Window | checkbox | No | — | Specifies whether to use a random window. |
| Minimum Word Frequency Cutoff | number_input | Yes | — | The value must be a positive integer. |
| Use Hierarchical Softmax | checkbox | No | — | Specifies whether to use hierarchical softmax. |
| Negative Sampling | number_input | No | — | The window size for negative sampling. |
| Downsampling Threshold | number_input | No | — | The threshold for downsampling. |
| Initial Learning Rate | number_input | Yes | — | The value must be greater than 0. |
| Number of Iterations | number_input | Yes | — | The value must be 1 or greater. |
| Number of Cores | number_input | No | System-assigned | The number of cores for execution. |
| Memory Size per Core | number_input | No | System-assigned | The amount of memory per core for execution. |

### 文本摘要预测 (Text Summarization Predict)

**Navigation**: Console > PAI > Text Summarization Train > Text Summarization Predict

**Prerequisites**:
- Activated OSS
- Authorized Machine Learning Studio to access OSS

**Steps**:

1. Add the Text Summarization Predict component to your workflow
   - Element: **Text Summarization Predict** (button) — Left panel in Designer
   - Notes: Ensure the component is placed in the correct position within the workflow.

2. Configure input ports
   - Element: **Prediction data** (dropdown) — Component properties panel
   - Notes: Select the appropriate upstream component for the prediction data.

3. Set model source parameters
   - Element: **Use custom model** (checkbox) — Field Settings tab
   - Notes: Choose between using a fine-tuned model or a custom model stored in OSS.

4. Configure model path
   - Element: **Model path** (text_input) — Field Settings tab
   - Notes: Enter the OSS path of the custom model if using a custom model.

5. Set output parameters
   - Element: **Prediction data output** (text_input) — Field Settings tab
   - Notes: Specify the OSS bucket path where the output file will be saved.

6. Run the workflow
   - Element: **Run** (button) — Top-right corner of the workflow editor
   - Notes: Click the Run button to execute the workflow.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Input data format | text_input | Yes | — | Column schema of the input file. |
| Source text column | text_input | Yes | — | Column in the input table that contains the source text to summarize. |
| Appended output columns | text_input | No | — | Input columns to append to the output. Separate multiple column names with a comma. |
| Output columns | text_input | Yes | — | Columns written to the output file. predictions contains the top summary; beams contains all beam search candidates. |
| Prediction data output | text_input | Yes | — | OSS bucket path where the output file is saved. |
| Use custom model | checkbox | No | Yes, No | Whether to use the default PAI model for direct prediction. Set to Yes to use a custom model stored in OSS. |
| Is Megatron model | checkbox | No | Yes, No | Set to Yes only when using a pre-trained model with the mg prefix listed in the Text Summarization Train component. |
| Model path | text_input | No | — | OSS path of the custom model. Required when Use custom model is set to Yes. |
| Batch size | number_input | Yes | — | Number of samples processed per step. For multi-GPU servers, this is the per-GPU batch size. |
| Maximum text length | number_input | Yes | — | Maximum sequence length of the input. Valid range: 1–512. |
| Language | text_input | No | zh, en | Language for text processing: zh for Chinese, en for English. |
| Copy text from source | checkbox | No | true, false | Whether to use the copy mechanism, which allows the model to copy tokens directly from the source text. |
| Minimum decoder length | number_input | Yes | — | Minimum output length. The model generates summaries longer than this value. |
| Maximum decoder length | number_input | Yes | — | Maximum output length. The model generates summaries shorter than this value. |
| Minimal Unique Field | number_input | Yes | — | Minimum n-gram size for the no-repeat constraint. Prevents repeated n-grams in the output. |
| Beam search size | number_input | Yes | — | Number of beams for beam search. Must match Number of returned candidates. |
| Number of returned candidates | number_input | Yes | — | Number of candidate summaries to include in the output. Must match Beam search size. |
| GPU type | text_input | Yes | gn5-c8g1.2xlarge | GPU instance type for the compute resource. |

### 训练文本摘要模型 (Train Text Summarization Model)

**Navigation**: PAI Console > Workflows > Create Workflow

**Prerequisites**:
- Connected a Sentence Split component upstream to split source text into one sentence per line
- Uploaded training and validation datasets to OSS

**Steps**:

1. Download the training dataset and validation dataset
   - Element: **Download the training dataset** (link) — Main content area
   - Notes: Download the datasets and upload them to OSS.

2. Add Read OSS Data components to the workflow
   - Element: **Read OSS Data-1** (panel) — Workflow canvas
   - Notes: Set the OSS data path for each component.

3. Connect the Read OSS Data components to the Text Summarization Training component
   - Element: **Text Summarization Training-1** (panel) — Workflow canvas
   - Notes: Configure parameters as described in the documentation.

4. Run the workflow
   - Element: **Run button** (button) — Top toolbar
   - Notes: Click the run button to start the training process.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Input data format | text_input | Yes | — | Column definitions in the input file. Each field is name:type:count. |
| Source column | text_input | Yes | — | Column name containing source text. |
| Summary Column Selection | text_input | Yes | — | Column name containing summary text. |
| Model save path | text_input | No | — | OSS directory where the trained model is saved. |
| Pre-trained model | text_input | Yes | — | Pre-trained model to fine-tune. |
| Batch size | number_input | Yes | — | Samples processed per training step. |
| Maximum text length | number_input | Yes | — | Maximum input sequence length in tokens. |
| Number of epochs | number_input | Yes | — | Number of full passes through the training dataset. |
| Learning rate | number_input | Yes | — | Learning rate for model weight updates. |
| Steps to Save a Model File | number_input | Yes | — | Number of training steps between model evaluations and checkpoint saves. |
| Language | dropdown | No | zh, en | Language of the training data. |
| Copy text from source | checkbox | No | true, false | Whether to copy source text to the output. |
| Minimum decoder length | number_input | Yes | — | Minimum output length in tokens. |
| Maximum decoder length | number_input | Yes | — | Maximum output length in tokens. |
| Minimum non-repeated n-gram | number_input | Yes | — | Minimum n-gram length that cannot repeat in the output. |
| Beam search size | number_input | Yes | — | Search space size for candidate outputs. |
| Number of returned candidates | number_input | Yes | — | Number of top-scoring candidates to return from beam search. |
| GPU machine type | text_input | Yes | — | GPU instance type for training. |

### 机器阅读理解预测 (Machine Reading Comprehension Predict)

**Navigation**: Console > PAI > Machine Learning Designer > Pipeline Editor

**Prerequisites**:
- Access to Machine Learning Designer
- OSS bucket with prediction dataset
- Machine reading comprehension training component configured

**Steps**:

1. Open Machine Learning Designer
   - Element: **Machine Learning Designer** (link) — Console home page

2. Create a new pipeline
   - Element: **Create Pipeline** (button) — Top navigation bar

3. Add 'Read File Data' component
   - Element: **Read File Data** (panel) — Component library

4. Configure 'Read File Data' component
   - Element: **OSS Data Path** (text_input) — Component properties panel
   - Notes: Enter the OSS path containing the prediction dataset

5. Add 'machine reading comprehension predict' component
   - Element: **machine reading comprehension predict** (panel) — Component library

6. Connect 'Read File Data' to 'machine reading comprehension predict'
   - Element: **Connection line** (link) — Pipeline canvas

7. Configure 'machine reading comprehension predict' component
   - Element: **Fields Setting** (tab) — Component properties panel
   - Notes: Set parameters like Language, Input Schema, Question Column, etc.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Language | dropdown | Yes | zh, en | The language of the input file |
| Input Schema | text_input | Yes | — | The data schema of each column in the input file |
| Question Column | text_input | Yes | — | The name of the column that contains questions in the input file |
| Context Column | text_input | Yes | — | The name of the column that contains text passages in the input file |
| Answer Column | text_input | Yes | — | The name of the column that contains answers in the input file |
| Id Column | text_input | Yes | — | The name of the ID column in the input file |
| Start Position Column | text_input | Yes | — | The name of the column that contains the starting positions of answer spans in the input file |
| Output data file | text_input | Yes | — | The path of the Object Storage Service (OSS) bucket that stores the answer file used by this component |
| Use User-defined Model | dropdown | Yes | no, yes | Specifies whether to use a custom model |
| OSS Directory for Alink Model | text_input | No | — | The path of the OSS bucket that stores the custom model |
| batchSize | number_input | Yes | — | The number of samples that you want to process at the same time |
| Sequence Length | number_input | Yes | — | The maximum length of a text passage that can be handled |
| Max Query Length | number_input | Yes | — | The maximum length of a question that can be handled |
| Max Answer Length | number_input | Yes | — | The maximum length of an answer that can be handled |
| Doc Stride | number_input | Yes | — | The length of a sliding window for each sliced text passage |
| pretrainModelNameOrPath | dropdown | Yes | User Defined, hfl/macbert-base-zh, hfl/macbert-large-zh, bert-base-uncased, bert-large-uncased | The name or path of the pre-trained model provided by the system |
| Additional Parameters | text_input | No | — | The custom parameters. You can fine-tune the model parameters based on your data |
| GPU Machine type | text_input | Yes | — | The instance type of the GPU-accelerated node that you want to use |
| num_GPU_worker | number_input | Yes | — | The number of GPUs for each worker |

## 常见问题

Q: Where do I find the Sentence Splitting component in the PAI console?
A: Navigate to Machine Learning Designer > Pipeline Editor, then locate the component in the Text Processing category of the component library.

Q: What happens if I leave the Sentence Delimiter Set field empty in Sentence Splitting?
A: The system uses the default delimiters: period (.), exclamation mark (!), and question mark (?).

Q: Can I modify the tokenizer type after creating a Split Word component?
A: Yes, you can always reopen the component configuration panel and change the tokenizer type between TAOBAO_CHN and INTERNET_CHN.

Q: What permissions do I need to run Text Summarization Predict with a custom model?
A: You need OSS read permissions for the model path and write permissions for the output path, plus authorization for Machine Learning Studio to access your OSS buckets.

Q: How do I handle Chinese text in Machine Reading Comprehension Predict?
A: Set the Language parameter to "zh" and use a Chinese pre-trained model like "hfl/macbert-base-zh" for optimal results.