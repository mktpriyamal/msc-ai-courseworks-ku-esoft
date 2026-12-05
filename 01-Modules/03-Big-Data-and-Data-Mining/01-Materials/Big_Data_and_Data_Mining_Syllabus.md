# MSc Artificial Intelligence — CI7524: Big Data and Data Mining
## Master Syllabus, Topic Gap Analysis & Centralized Dependency Roadmap

**Module Code:** CI7524 (Level 7 — 15 Credits, Core Module, Teaching Block 1)  
**Awarding Institution:** Kingston University London / Educare Global Academy  
**Module Leadership & Teaching Team (from Lecture Slides):**
- **Dr. Pushpa Kumarapeli** (Module Leader — Associate Professor, School Director Learning & Teaching, ECE/CSM, Kingston University London; Research: Software Engineering, Health Informatics, Cloud Computing, Data Engineering, Business Process Modelling, AI in Education)
- **Tia Haddad** (Teaching Assistant — Doctoral Researcher in Software Engineering; Research: Big Healthcare Data [BHD], Microservices Architecture [MSA], Sustainable Software Engineering [SEE])
- **Nirasha Kulasooriya** (Lecturer — Topic 01: Introduction to Big Data)

---

## 1. Source Material Inventory & Deduplication Analysis

All files in the workspace (`/mnt/D/DOCUMENTS/MSC/Material/Big Data and Data Mining/`) have been inspected and mapped:

| Source File Path | Type | Pages / Sheets | Core Content & Role in Syllabus |
| :--- | :--- | :--- | :--- |
| `Lectuer_week 1 & 2/CI7524_Lectures_1_Intro.pdf` | Lecture Slides (PDF) | 12 Slides | Module overview, LO1–LO5, Single 100% Coursework Assessment Strategy, Indicative Marking Rubric (6 Criteria across 4 grade bands), Study strategies ("Use the Force", NotebookLM, aiming for 90%+), 5-Day Pedagogical Progression Plan (Days 1–5), and Healthcare Big Data contextual framing. |
| `Lectuer_week 1 & 2/Big Data and Data Mining - Topic 01.pdf` | Lecture Slides (PDF) | 22 Slides | Topic 01: Introduction to Big Data, Core & Additional Textbooks, The Data Sense-Making Challenge, The 16GB RAM vs. 500GB Dataset Problem, The AI Paradox, Formal Definition of Big Data (Scale, Speed, Complexity, Diversity), The Classic 3Vs (Volume, Velocity, Variety), Beyond the 3Vs (Veracity, Value, Variability, Volatility, Visualization), 5Vs Visual Cascade, Why "Big Data ≠ Lots of Data" (Examples A, B, C), The Big Data Iceberg (11 layers), and the End-to-End Big Data + AI Pipeline (8 stages with feedback loops). |
| `CI7524 Big Data and Data Mining.docx` | Official Module Descriptor (DOCX) | Level 7 Spec | Official curriculum breakdown across **Topic 1** (Working with large and complex datasets: Big data characteristics, historical context, evolution, Data warehouse & data lake architectures, Batch & stream processing, ML applications, Real-time analytics & stream frameworks, Use cases), **Topic 2** (Data mining approaches: Mathematical preliminaries, Data mining lifecycle & workflow [cleaning, integration, feature engineering], Data mining techniques [clustering, time-series analysis], Supervised vs. unsupervised reflection, Role of component analysis), and **Common Theme** (Data governance frameworks, security challenges, privacy regulations, responsible data mining). |
| `C4 MSc Artificial Intelligence.docx` | Programme Specification (DOCX) | Full Programme Spec | Programme Learning Outcomes (A1–A6, B1–B6, C1–C6), Future Skills Graduate Attributes, Enterprise AI engineering gap (bridging AI theory and scalable system engineering), and how CI7524 connects to CI7340, CI7522, CI7521, and CI7000. |
| `MSc_AI_Module_Delivery_Assessment.xlsx` | Assessment Matrix (XLSX) | 2 Sheets | Delivery schedule (TB1/TB2/SPAN), assessment weightings (CI7524 = 100% General Assessment, 3000 words equivalent), and QAE consistency notes. |
| `CI7340...docx`, `CI7521...docx`, `CI7522...docx`, `CI7523...docx`, `CI7525...docx`, `CI7526...docx`, `CI7000...docx` | Sibling Module Descriptors | 7 DOCX Files | Cross-module boundaries showing how CI7524's data engineering & mining pipelines feed into Machine Learning & Deep Learning (CI7521), Ethics & Regulation (CI7522), and the MSc Dissertation (CI7000). |

---

## 2. Comprehensive Curriculum & Topic Gap Analysis

University lecture slides are concise visual prompts designed for live delivery. To enable a student to achieve **90%+ (Distinction)** through self-study, the following critical gaps between the slide bullet points and full MSc-level mastery have been identified and bridged across the modules:

1. **The "16GB RAM vs. 500GB Dataset" Engineering Gap (`Topic 01, Slide 10`):**
   - *Slide Prompt:* Poses the question `"You have a laptop with 16GB RAM. I give you a 500 GB dataset. What do you do?"` without listing the concrete architectural and programmatic solutions on the slide.
   - *Gap-Analysis Bridge:* Full quantitative and code-level breakdown of Memory Hierarchy, Out-of-Core Processing (Chunking/Streaming in Python & Pandas, Memory-Mapped Files `mmap`, Polars/Dask lazy evaluation), Columnar Compression (Apache Parquet vs. CSV), Data Type Downcasting, Sampling/Stratification, Vertical Scaling (Scale-Up) vs. Horizontal Scaling (Scale-Out), and Distributed Cluster Computing (HDFS + Apache Spark).
2. **Quantitative Metrics for the 3Vs, 5Vs & 8Vs (`Topic 01, Slides 15–18`):**
   - *Slide Prompt:* Lists the names of the Vs (`Volume, Velocity, Variety, Veracity, Value, Variability, Volatility, Visualization`) and three short examples (`Example A: 1 TB clean CSV`, `Example B: 100 GB multimodal`, `Example C: 10 GB sensitive medical data`).
   - *Gap-Analysis Bridge:* Detailed mathematical/engineering metrics for each V, deep comparative evaluation of Examples A, B, and C across all 8 Vs, and concrete architectural prescriptions for each scenario.
3. **Deep Layer-by-Layer Breakdown of "The Big Data Iceberg" & "AI Pipeline" (`Topic 01, Slides 19 & 21`):**
   - *Slide Prompt:* Visual diagrams showing 11 iceberg layers and 8 AI pipeline stages with feedback arrows.
   - *Gap-Analysis Bridge:* Exhaustive engineering explanation of every single layer below the waterline (`Infrastructure, Storage, Networking, Processing, Security, Governance, Quality, Privacy, Algorithms, Human Expertise`) and every forward/backward feedback loop in the 8-stage AI Pipeline (`Data Sources ↔ Ingestion ↔ Storage ↔ Processing ↔ Feature Engineering ↔ ML/AI ↔ Prediction ↔ Decision`).
4. **Full Technical Depth for Days 2–5 & Official Descriptor Topics 1 & 2 (`Intro Slide 9` & `CI7524.docx`):**
   - *Slide Prompt:* Outlines the 5-Day progression (`Day 1: Foundations & Healthcare Data`, `Day 2: Data Mining Theory & Evolution`, `Day 3: Architectures & Microservices`, `Day 4: Cloud Computing & AWS Toolchain`, `Day 5: Sustainability, Ethics & Coursework`) and the Module Descriptor specifies Warehouse/Lake architectures, Batch/Stream processing, Mathematical Preliminaries, Cleaning/Integration/Feature Engineering, Clustering, Time-Series, Component Analysis, and Governance/Privacy.
   - *Gap-Analysis Bridge:* Dedicated, code-rich modules (Modules 02, 03, 04, and 05) providing full mathematical derivations, step-by-step hand calculations, architectural blueprints, and executable Python implementations for every single topic in the CI7524 specification.

---

## 3. Centralized Zero-to-Hero Dependency Lesson Series (`learnings/dependencies/`)

To ensure a student with zero prior background in Big Data programming, databases, linear algebra, or statistics can master every concept seamlessly, all prerequisite libraries and mathematical foundations are organized centrally in `learnings/dependencies/`:

```text
learnings/dependencies/
├── Dep_01_Python_Pandas_and_Out_of_Core_Data_Processing/
│   ├── images/
│   ├── 01_DataFrames_Memory_Model_and_Data_Types.md
│   ├── 02_Chunking_Generators_and_Out_of_Core_Processing.md
│   └── 03_Data_Wrangling_Merging_and_Aggregations_at_Scale.md
├── Dep_02_SQL_NoSQL_and_Distributed_Storage_Foundations/
│   ├── images/
│   ├── 01_Relational_Databases_SQL_and_ACID_vs_BASE.md
│   ├── 02_NoSQL_Data_Models_Document_KeyValue_Columnar_Graph.md
│   └── 03_Columnar_File_Formats_Parquet_ORC_and_Partitioning.md
├── Dep_03_Linear_Algebra_Vectors_Matrices_and_Eigen_Decomposition/
│   ├── images/
│   ├── 01_Vectors_High_Dimensional_Spaces_and_Norms.md
│   ├── 02_Matrices_Transformations_and_Covariance_Matrices.md
│   └── 03_Eigenvalues_Eigenvectors_and_Matrix_Factorization.md
├── Dep_04_Probability_Distributions_and_Statistical_Foundations/
│   ├── images/
│   ├── 01_Descriptive_Statistics_Central_Tendency_and_Dispersion.md
│   ├── 02_Probability_Normal_Distribution_and_Z_Scores.md
│   └── 03_Correlation_Covariance_and_Hypothesis_Testing.md
├── Dep_05_Apache_Spark_and_PySpark_Zero_to_Hero/
│   ├── images/
│   ├── 01_Distributed_Computing_Architecture_and_Spark_Execution.md
│   ├── 02_PySpark_DataFrames_SQL_and_Data_Cleaning.md
│   └── 03_Spark_MLlib_Scalable_Machine_Learning_Pipelines.md
└── Dep_06_Scikit_Learn_and_Data_Mining_Workflows_in_Python/
    ├── images/
    ├── 01_Scikit_Learn_API_Estimators_Transformers_and_Pipelines.md
    ├── 02_Unsupervised_Learning_in_Practice_Clustering_and_PCA.md
    └── 03_Supervised_Modelling_Cross_Validation_and_Evaluation_Metrics.md
```

### Dependency Series Breakdown

#### `Dep_01_Python_Pandas_and_Out_of_Core_Data_Processing`
- **01_DataFrames_Memory_Model_and_Data_Types.md:** How data lives in RAM, inspecting exact memory footprints (`memory_usage(deep=True)`), downcasting numeric types (`int64` → `int8`/`int16`, `float64` → `float32`), `category` dtype for strings, and why a 10GB CSV expands to 40GB+ in RAM.
- **02_Chunking_Generators_and_Out_of_Core_Processing.md:** Directly solving the 16GB RAM vs. 500GB dataset problem in Python using `pd.read_csv(..., chunksize=...)`, Python generators, incremental map-reduce aggregation, and Out-of-Core / Lazy DataFrames (`Dask` and `Polars`).
- **03_Data_Wrangling_Merging_and_Aggregations_at_Scale.md:** Vectorized filtering, missing value handling, high-performance joins/merges, `groupby` split-apply-combine mechanics, and window calculations.

#### `Dep_02_SQL_NoSQL_and_Distributed_Storage_Foundations`
- **01_Relational_Databases_SQL_and_ACID_vs_BASE.md:** Relational schemas, normalization vs. denormalization, analytical SQL (`GROUP BY`, joins, window functions), ACID transactions vs. Distributed CAP Theorem and BASE consistency.
- **02_NoSQL_Data_Models_Document_KeyValue_Columnar_Graph.md:** Why RDBMS struggles with Variety & Velocity; deep dive into Document stores (JSON/MongoDB), Key-Value stores (Redis/DynamoDB), Wide-Column stores (Cassandra/HBase), and Graph databases (Neo4j).
- **03_Columnar_File_Formats_Parquet_ORC_and_Partitioning.md:** Row-oriented storage (CSV/JSON) vs. Columnar storage (Apache Parquet / ORC), Run-Length & Dictionary Encoding, Predicate Pushdown, Projection Pushdown, and Hive-style directory partitioning.

#### `Dep_03_Linear_Algebra_Vectors_Matrices_and_Eigen_Decomposition`
- **01_Vectors_High_Dimensional_Spaces_and_Norms.md:** Representing data records as feature vectors in $\mathbb{R}^d$, vector operations, $L_1$ (Manhattan), $L_2$ (Euclidean), and $L_\infty$ (Supremum) norms, dot products, and geometric angles/projections.
- **02_Matrices_Transformations_and_Covariance_Matrices.md:** Data matrices $X \in \mathbb{R}^{n \times d}$, matrix transpose, multiplication, mean-centering data, and step-by-step hand calculation of the **Covariance Matrix (සහවිචලතා න්‍යාසය)** $\Sigma = \frac{1}{n-1} X_{centered}^T X_{centered}$.
- **03_Eigenvalues_Eigenvectors_and_Matrix_Factorization.md:** Geometric intuition of linear transformations, **Eigenvalues (නිජ අගයන්)** and **Eigenvectors (නිජ දෛශික)** ($Av = \lambda v$), solving $\det(A - \lambda I) = 0$ by hand on a $2 \times 2$ matrix, Spectral Decomposition, and **Singular Value Decomposition - SVD (ඒකීය අගය වියෝජනය)**.

#### `Dep_04_Probability_Distributions_and_Statistical_Foundations`
- **01_Descriptive_Statistics_Central_Tendency_and_Dispersion.md:** **Mean (මධ්‍යන්‍යය)**, **Median (මධ්‍යස්ථය)**, **Mode (මාතය)**, **Variance (විචලතාවය)**, **Standard Deviation (සම්මත අපගමනය)**, Percentiles, **Interquartile Range - IQR (අන්තර්-චතුර්ථක පරාසය)**, **Skewness (කුටිකතාව)**, and **Kurtosis (කකුදතාව)**.
- **02_Probability_Normal_Distribution_and_Z_Scores.md:** Conditional probability, **Bayes' Theorem (බේස් ප්‍රමේයය)**, **Probability Density Function - PDF (සම්භාවිතා ඝනත්ව ශ්‍රිතය)**, **Normal Distribution (ප්‍රමත ව්‍යාප්තිය)**, **Z-Score (සම්මත ලකුණු)** standardization, and the 68–95–99.7 Rule for outlier detection.
- **03_Correlation_Covariance_and_Hypothesis_Testing.md:** **Covariance (සහවිචලතාව)** vs. **Pearson Correlation Coefficient (පියර්සන් සහසම්බන්ධතා සංගුණකය)**, **Spearman Rank Correlation**, **Null Hypothesis (ශූන්‍ය කල්පිතය)**, **Alternative Hypothesis (විකල්ප කල්පිතය)**, $p$-values, and the danger of spurious correlations in massive datasets.

#### `Dep_05_Apache_Spark_and_PySpark_Zero_to_Hero`
- **01_Distributed_Computing_Architecture_and_Spark_Execution.md:** Why single-node processing hits a wall; Cluster Manager, Driver node, Executor nodes, Partitions, Narrow vs. Wide Transformations, Actions, Lazy Evaluation, and the Directed Acyclic Graph (DAG) scheduler.
- **02_PySpark_DataFrames_SQL_and_Data_Cleaning.md:** Writing PySpark code from scratch—`SparkSession`, explicit Schema definition, reading Parquet/CSV/JSON, distributed filtering, handling missing values, aggregations, and Catalyst Optimizer SQL queries.
- **03_Spark_MLlib_Scalable_Machine_Learning_Pipelines.md:** Building distributed Data Mining pipelines with `pyspark.ml`: `VectorAssembler`, `StandardScaler`, distributed `KMeans`, `PCA`, and `RandomForestClassifier` at scale.

#### `Dep_06_Scikit_Learn_and_Data_Mining_Workflows_in_Python`
- **01_Scikit_Learn_API_Estimators_Transformers_and_Pipelines.md:** The unified Scikit-Learn architecture (`Estimator`, `Transformer`, `Predictor`), `fit()` vs. `transform()` vs. `fit_transform()`, preventing **Data Leakage** with `Pipeline` and `ColumnTransformer`.
- **02_Unsupervised_Learning_in_Practice_Clustering_and_PCA.md:** End-to-end Python implementation of `KMeans`, `MiniBatchKMeans`, `AgglomerativeClustering`, `DBSCAN`, Elbow & **Silhouette Score (සිලුවට් ලකුණු)** evaluation, and `PCA` dimensionality reduction.
- **03_Supervised_Modelling_Cross_Validation_and_Evaluation_Metrics.md:** Stratified Train/Test splitting, **$k$-Fold Cross-Validation ($k$-වැදෑරුම් හරස් වලංගුකරණය)**, **Confusion Matrix (ව්‍යාකූලතා න්‍යාසය)**, **Precision**, **Recall**, **F1-Score**, **ROC-AUC**, and `GridSearchCV` hyperparameter tuning.

---

## 4. Core Module & Lesson Breakdown (`learnings/Module_01` to `Module_05`)

### Module 01: Module Overview, Assessment Strategy & Big Data Foundations
**Directory:** `learnings/Module_01_Big_Data_Foundations_and_Paradigm/`  
**Mapped Sources:** `CI7524_Lectures_1_Intro.pdf` (Slides 1–12), `Big Data and Data Mining - Topic 01.pdf` (Slides 1–22), `CI7524 Big Data and Data Mining.docx`, `C4 MSc Artificial Intelligence.docx`, `MSc_AI_Module_Delivery_Assessment.xlsx`  
**Core Prerequisite Dependencies:** `Dep_01_Python_Pandas_and_Out_of_Core_Data_Processing`, `Dep_02_SQL_NoSQL_and_Distributed_Storage_Foundations`

- **`Lesson_1.1_Module_Overview_Rubric_and_Healthcare_Context.md`**
  - **Slides Covered:** `CI7524_Lectures_1_Intro.pdf` (Slides 1–12) & `Big Data and Data Mining - Topic 01.pdf` (Slides 1–7).
  - **Key Topics:** Teaching team research profiles (Health Informatics, BHD, MSA, SEE), Module Aims & Learning Outcomes (LO1–LO5), Single 100% Coursework Portfolio (3000 words equivalent), complete cell-by-cell breakdown of the **Indicative Marking Rubric** (Slide 5: Criteria 1–6 across Excellent 70–100%, Good 60–69%, Satisfactory 50–59%, Fail <50%), 5-Day Pedagogical Progression Plan (Slide 9), Healthcare Big Data framing (Slide 10: Governance, Privacy, Bias, Security, Interoperability, High-stakes decisions), Core & Additional Textbooks (Aggarwal, Deisenroth, Blum/Hopcroft/Kannan, Han/Pei/Tong, Leskovec/Rajaraman/Ullman, Gupta, Zaki/Meira), and study habits to achieve 90%+.
- **`Lesson_1.2_The_16GB_RAM_Challenge_AI_Paradox_and_Big_Data_Definition.md`**
  - **Slides Covered:** `Big Data and Data Mining - Topic 01.pdf` (Slides 8–14).
  - **Key Topics:** *"The challenge is no longer finding data. The challenge is making sense of it."* (Slide 9), Complete architectural & coding solution to *"You have a laptop with 16GB RAM. I give you a 500 GB dataset. What do you do?"* (Slide 10: RAM vs. Disk I/O math, Out-of-Core chunking, Columnar Parquet, Dtype optimization, Sampling, Vertical vs. Horizontal Scaling, Distributed Clusters), **The AI Paradox** (Slides 11–12: *Better AI → More Data → More Complexity → Greater Infrastructure Requirements*, Neural Scaling Laws, Data-Centric AI), and the formal definition of **Big Data** (Slides 13–14: Scale, Speed, Complexity, Diversity vs. Traditional Data Processing bottlenecks).
- **`Lesson_1.3_The_3Vs_5Vs_8Vs_and_Why_Big_Data_Is_Not_Just_Lots_of_Data.md`**
  - **Slides Covered:** `Big Data and Data Mining - Topic 01.pdf` (Slides 15–18).
  - **Key Topics:** **The Classic 3 Vs** (Slide 15: **Volume**, **Velocity**, **Variety** — Structured, Semi-Structured, Unstructured), **Beyond the 3Vs** (Slide 16: **Veracity**, **Value**, **Variability**, **Volatility**, **Visualization**), **The 5 Vs Cascade** (Slide 17 diagram analysis), and deep case-by-case dissection of **Slide 18: "Big Data ≠ Lots of Data"** (**Example A:** 1 TB of clean CSV data; **Example B:** 100 GB of multi-modal videos, audio, images, JSON, logs, sensor streams; **Example C:** 10 GB of highly sensitive medical data).
- **`Lesson_1.4_The_Big_Data_Iceberg_and_End_to_End_AI_Pipeline.md`**
  - **Slides Covered:** `Big Data and Data Mining - Topic 01.pdf` (Slides 19–22) & `CI7524_Lectures_1_Intro.pdf` (Slides 9–10).
  - **Key Topics:** Deep architectural tour of **Slide 19: The Big Data Iceberg** (Visible tip: Data; 10 submerged layers: Infrastructure, Storage, Networking, Processing, Security, Governance, Quality, Privacy, Algorithms, Human Expertise), and **Slide 21: Big Data + AI Pipeline** (8 sequential stages and bidirectional feedback loops: Data Sources → Data Ingestion → Storage → Processing → Feature Engineering → ML/AI → Prediction → Decision), illustrated with an end-to-end Healthcare ICU Sepsis Prediction pipeline.

---

### Module 02: Big Data Architectures, Storage Solutions & Distributed Processing
**Directory:** `learnings/Module_02_Big_Data_Architectures_and_Processing/`  
**Mapped Sources:** `CI7524 Big Data and Data Mining.docx` (Topic 1 & LO1, LO2), `CI7524_Lectures_1_Intro.pdf` (Slides 2, 3, 9: Day 3 Architectures & Microservices, Day 4 Cloud Computing & AWS Toolchain)  
**Core Prerequisite Dependencies:** `Dep_02_SQL_NoSQL_and_Distributed_Storage_Foundations`, `Dep_05_Apache_Spark_and_PySpark_Zero_to_Hero`

- **`Lesson_2.1_Distributed_Computing_HDFS_MapReduce_and_Apache_Spark.md`**
  - **Key Topics:** Shared-Nothing Architecture, Data Locality principle, **Hadoop Distributed File System (HDFS)** (Block splitting 128MB, NameNode vs. DataNodes, 3x Replication & Rack Awareness), **MapReduce Programming Model** (`Map` → `Shuffle & Sort` → `Reduce`, Combiners, step-by-step worked trace on patient diagnosis logs), why MapReduce disk I/O bottlenecks iterative ML, and **Apache Spark** (In-memory RDDs, DataFrames, Catalyst Optimizer, Tungsten engine, DAG execution).
- **`Lesson_2.2_Data_Warehouses_Data_Lakes_and_Lakehouse_Architectures.md`**
  - **Key Topics:** OLTP vs. OLAP workloads, **Data Warehouses** (Kimball vs. Inmon, Star Schema vs. Snowflake Schema, Fact & Dimension tables, Schema-on-Write, ETL), **Data Lakes** (Object storage, Schema-on-Read, ELT, preventing "Data Swamps"), and **Modern Data Lakehouse Architecture** (Delta Lake / Apache Iceberg, ACID transactions on object storage, **Medallion Architecture**: Bronze [Raw] → Silver [Cleaned/Conformed] → Gold [Curated Analytics/ML Features]).
- **`Lesson_2.3_Batch_vs_Stream_Processing_and_Real_Time_Analytics.md`**
  - **Key Topics:** High-Throughput **Batch Processing** vs. Low-Latency **Stream Processing**, Event Time vs. Ingestion Time vs. Processing Time, Watermarks & Late Data, Stream Windowing (**Tumbling Windows**, **Sliding/Hopping Windows**, **Session Windows**), **Apache Kafka** (Brokers, Topics, Partitions, Consumer Groups) + **Apache Flink / Spark Structured Streaming**, and **Lambda Architecture** (Batch Layer + Speed Layer + Serving Layer) vs. **Kappa Architecture**.
- **`Lesson_2.4_Microservices_for_Scalable_Analytics_and_AWS_Cloud_Toolchain.md`**
  - **Key Topics:** `CI7524_Lectures_1_Intro.pdf` Day 3 & Day 4 deep dive: Monolithic vs. **Microservices Architecture (MSA)** for Big Data & AI systems, Event-Driven Microservices, Containers (Docker/Kubernetes), and the complete **AWS Big Data & Analytics Toolchain** (Amazon S3, AWS Glue & Glue Data Catalog, Amazon Kinesis Data Streams/Firehose, Amazon EMR, Amazon Redshift, Amazon Athena, AWS Step Functions, and Amazon SageMaker).

---

### Module 03: Data Mining Lifecycle, Mathematical Preliminaries & Feature Engineering
**Directory:** `learnings/Module_03_Data_Mining_Lifecycle_and_Preprocessing/`  
**Mapped Sources:** `CI7524 Big Data and Data Mining.docx` (Topic 2: Mathematical preliminaries; Data mining lifecycle and workflow — cleaning, integration, feature engineering), `CI7524_Lectures_1_Intro.pdf` (Slides 2, 9: Day 1 & Day 2), `Big Data and Data Mining - Topic 01.pdf` (Slide 21: Processing & Feature Engineering)  
**Core Prerequisite Dependencies:** `Dep_01_Python_Pandas_and_Out_of_Core_Data_Processing`, `Dep_03_Linear_Algebra_Vectors_Matrices_and_Eigen_Decomposition`, `Dep_04_Probability_Distributions_and_Statistical_Foundations`

- **`Lesson_3.1_Data_Mining_Theory_Evolution_and_Lifecycle_Frameworks.md`**
  - **Key Topics:** Evolution from Database Queries → OLAP → Data Mining → Big Data Analytics (Day 2), Descriptive vs. Predictive Data Mining tasks, **KDD (Knowledge Discovery in Databases)** 7-stage process (Han, Pei & Tong textbook), **CRISP-DM** 6-phase industry standard lifecycle (**Business Understanding**, **Data Understanding**, **Data Preparation**, **Modelling**, **Evaluation**, **Deployment**), **SEMMA** (Sample, Explore, Modify, Model, Assess), and mapping CRISP-DM to the CI7524 Coursework.
- **`Lesson_3.2_Mathematical_Preliminaries_Distance_Metrics_and_Curse_of_Dimensionality.md`**
  - **Key Topics:** Representing datasets as $n \times d$ matrices, Attribute types (Nominal, Ordinal, Interval, Ratio), **Minkowski Distance ($L_p$ Norm)** family with worked hand calculations (**Manhattan Distance $L_1$**, **Euclidean Distance $L_2$**, **Supremum/Chebyshev Distance $L_\infty$**), **Cosine Similarity & Cosine Distance** for text/high-dimensional vectors, **Jaccard Similarity** for binary/set data, **Mahalanobis Distance** (accounting for feature covariance), and the **Curse of Dimensionality** (Blum, Hopcroft & Kannan / Aggarwal textbook proof: distance concentration and volume of hyperspheres in high dimensions).
- **`Lesson_3.3_Data_Quality_Cleaning_Integration_and_Missing_Data_Imputation.md`**
  - **Key Topics:** Data Quality dimensions (Accuracy, Completeness, Consistency, Timeliness, Believability), Taxonomy of Missing Data (**MCAR — Missing Completely at Random**, **MAR — Missing at Random**, **MNAR — Missing Not at Random**), Imputation techniques (Mean/Median/Mode, $k$-NN Imputation, MICE Iterative Imputation, Missingness Indicator flags), Noise & Outlier Detection (**Z-Score**, **IQR Tukey Fences**, **Isolation Forest**, **LOF**), and **Data Integration** (Schema Matching, Entity Resolution, Record Linkage, Redundancy/Correlation detection via $\chi^2$ and Pearson $r$).
- **`Lesson_3.4_Feature_Engineering_Scaling_Encoding_and_Selection.md`**
  - **Key Topics:** Why raw data fails in ML/Data Mining (Slide 21), Feature Scaling (**Min-Max Normalization**, **Z-Score Standardization**, **Robust Scaling** with Median/IQR, **Log/Box-Cox Power Transformations** for skewed data), Categorical Encoding (One-Hot, Ordinal, Target Encoding, Frequency Encoding), Feature Extraction (Date/Time cyclical encoding $\sin/\cos$, Rolling aggregations), Feature Selection (**Filter**: Variance Threshold, Mutual Information, ANOVA $F$-test; **Wrapper**: RFE; **Embedded**: LASSO $L_1$ Regularization, Tree Feature Importance), and **Class Imbalance** (**SMOTE**, Random Undersampling, Cost-Sensitive Learning).

---

### Module 04: Core Data Mining Techniques — Unsupervised, Supervised, Component & Time-Series Analysis
**Directory:** `learnings/Module_04_Data_Mining_Algorithms_and_Model_Selection/`  
**Mapped Sources:** `CI7524 Big Data and Data Mining.docx` (Topic 2: Clustering, time series analysis, supervised and unsupervised algorithms, role of component analysis; LO3 & LO4), `CI7524_Lectures_1_Intro.pdf` (Slides 2, 3, 4, 5)  
**Core Prerequisite Dependencies:** `Dep_03_Linear_Algebra_Vectors_Matrices_and_Eigen_Decomposition`, `Dep_04_Probability_Distributions_and_Statistical_Foundations`, `Dep_06_Scikit_Learn_and_Data_Mining_Workflows_in_Python`

- **`Lesson_4.1_Clustering_Algorithms_KMeans_Hierarchical_and_DBSCAN.md`**
  - **Key Topics:** Unsupervised structure discovery, **K-Means Clustering** (Objective function WCSS / Inertia, Lloyd's iterative algorithm, worked hand calculation, K-Means++ initialization, **Mini-Batch K-Means** for massive datasets), **Hierarchical Clustering** (Agglomerative bottom-up vs. Divisive top-down, Single, Complete, Average, and Ward's Linkage, Dendrogram cutting), **Density-Based Clustering (DBSCAN)** ($\epsilon$-neighborhood, `MinPts`, Core, Border, and Noise points, discovering non-convex clusters), and Internal/External Validation Metrics (**Elbow Method**, **Silhouette Coefficient**, **Davies-Bouldin Index**, **Adjusted Rand Index**).
- **`Lesson_4.2_Component_Analysis_and_Dimensionality_Reduction_PCA_SVD_tSNE.md`**
  - **Key Topics:** The Role of Component Analysis in Data Mining (CI7524 Topic 2), **Principal Component Analysis (PCA)** complete mathematical workflow (Standardization → Covariance Matrix $\Sigma$ → Eigen-decomposition $\Sigma v = \lambda v$ → Principal Components → **Explained Variance Ratio** & Scree Plot selection), **Singular Value Decomposition (SVD)** ($X = U \Sigma V^T$, Truncated SVD for sparse high-dimensional data & Latent Semantic Analysis), Linear Discriminant Analysis (LDA), and Non-Linear Manifold Learning (**t-SNE** & **UMAP**) for visualising high-dimensional clusters.
- **`Lesson_4.3_Association_Rule_Mining_and_Time_Series_Data_Mining.md`**
  - **Key Topics:** Part A — **Frequent Pattern & Association Rule Mining** (Market Basket & Clinical Co-morbidity mining, Itemsets, **Support**, **Confidence**, **Lift**, and **Conviction** formulas with step-by-step hand calculation, **Apriori Principle** anti-monotonicity property vs. **FP-Growth** prefix-tree compression). Part B — **Time-Series Data Mining** (Time-series components: **Trend $T_t$**, **Seasonality $S_t$**, **Cyclicity $C_t$**, **Irregular Noise $I_t$**, Additive vs. Multiplicative Decomposition, **Stationarity** & Augmented Dickey-Fuller [ADF] test, **Autocorrelation Function [ACF]** & **PACF**, Moving Averages, **ARIMA / SARIMA**, Dynamic Time Warping [DTW], and Real-Time Sensor Anomaly Detection).
- **`Lesson_4.4_Supervised_Data_Mining_Models_and_Model_Suitability_Justification_LO4.md`**
  - **Key Topics:** Reflecting on Supervised vs. Unsupervised Paradigms, Core Supervised Classifiers & Regressors (**Decision Trees** [Entropy, Information Gain, Gini Impurity hand calculation], **Random Forests** [Bagging], **Gradient Boosted Trees** [XGBoost / LightGBM], **Logistic Regression**, **Support Vector Machines**, **$k$-Nearest Neighbors**), Evaluation Metrics (**Confusion Matrix**, **Precision**, **Recall / Sensitivity**, **Specificity**, **F1-Score**, **ROC-AUC**, **PR-AUC** for imbalanced data, **RMSE**, **MAE**, **$R^2$**), and the **LO4 Model Suitability & Justification Framework** (how to rigorously justify model choices in the CI7524 coursework based on sample size, dimensionality, linearity, interpretability, missingness, noise, and compute constraints).

---

### Module 05: Data Governance, Security, Privacy, Ethics & Coursework Portfolio Blueprint
**Directory:** `learnings/Module_05_Governance_Ethics_Sustainability_and_Coursework/`  
**Mapped Sources:** `CI7524 Big Data and Data Mining.docx` (Common to both topics: Data governance frameworks, security challenges, privacy issues and regulations, responsible data mining practices; LO5), `CI7524_Lectures_1_Intro.pdf` (Slides 4, 5, 9, 10: Day 5 Sustainability, ethics, coursework introduction; Healthcare governance/privacy/bias/interoperability; 100% Rubric)  
**Core Prerequisite Dependencies:** `Dep_01_Python_Pandas_and_Out_of_Core_Data_Processing`, `Dep_05_Apache_Spark_and_PySpark_Zero_to_Hero`, `Dep_06_Scikit_Learn_and_Data_Mining_Workflows_in_Python`

- **`Lesson_5.1_Data_Governance_Frameworks_Lineage_and_Healthcare_Interoperability.md`**
  - **Key Topics:** Why Governance is submerged inside the Big Data Iceberg (Slide 19), **DAMA-DMBOK Data Governance Framework**, Data Ownership vs. Data Stewardship, Active Metadata Management, Data Catalogs & Automated **Data Lineage**, **FAIR Data Principles** (Findable, Accessible, Interoperable, Reusable), Master Data Management (MDM), and **Healthcare Data Interoperability** (`CI7524_Lectures_1_Intro.pdf` Slide 10: EHR fragmentation, Syntactic vs. Semantic Interoperability, **HL7 FHIR**, **DICOM**, **ICD-10**, and **SNOMED-CT**).
- **`Lesson_5.2_Big_Data_Security_Privacy_Regulations_and_Anonymization_Mathematics.md`**
  - **Key Topics:** Big Data Security Threat Landscape (Defense-in-depth, Encryption at Rest [AES-256] & In Transit [TLS 1.3], Role-Based [RBAC] vs. Attribute-Based Access Control [ABAC], Audit Logging), Legal & Regulatory Frameworks (**UK GDPR / EU GDPR** 7 Principles, Lawful Basis, Special Category Health Data, Right to Erasure, Article 22 Automated Decision-Making; **US HIPAA** Safe Harbor vs. Expert Determination; **Singapore PDPA**), Re-identification attacks (Linkage attacks using Quasi-Identifiers), and Mathematical Privacy-Preserving Data Mining (**$k$-Anonymity**, **$l$-Diversity**, **$t$-Closeness**, and **$\epsilon$-Differential Privacy** with worked hand calculations and Python anonymization code).
- **`Lesson_5.3_Responsible_Data_Mining_Algorithmic_Bias_Explainability_and_Green_AI.md`**
  - **Key Topics:** Ethical challenges in High-Stakes Decision-Making (`Intro Slide 10`), Taxonomy of Bias (**Historical Bias**, **Representation/Sampling Bias**, **Measurement Bias**, **Confirmation Bias**, **Survivorship Bias** — e.g., pulse oximeter & healthcare cost-proxy case studies), Mathematical Fairness Definitions (**Demographic Parity**, **Equal Opportunity**, **Equalized Odds**), **Explainable AI (XAI)** for Data Mining (Global vs. Local interpretability, **SHAP** values & **LIME**), and **Sustainable Software Engineering (SEE) & Green Big Data** (`Intro Slides 1 & 9`: Carbon footprint of data centers, PUE, energy-aware algorithm selection, Parquet compression savings, spot instances, and carbon-aware scheduling).
- **`Lesson_5.4_CI7524_Coursework_Portfolio_Blueprint_and_End_to_End_Case_Study.md`**
  - **Key Topics:** Complete masterclass for the **CI7524 100% Assessment (3000-word equivalent Data Engineering & Data Mining Solution Development)**: structuring the report/scientific paper, mapping every section to **LO1–LO5** and the **6 Rubric Criteria (Slide 5)** to hit the **70–100% (Excellent / Distinction)** band, common pitfalls that cause students to lose marks, and a complete worked **Reference Solution Blueprint** (Healthcare Readmission & Patient Risk Stratification Big Data Pipeline: Architecture diagram, Medallion storage design, PySpark/Pandas preprocessing, PCA + K-Means + XGBoost implementation, Model Suitability Justification table, $k$-Anonymity + SHAP governance integration, and executive presentation).

---

## 5. Recommended Step-by-Step Study Order

```mermaid
flowchart TD
    subgraph P0["Phase 0: Foundational Dependency Series (As Needed)"]
        D1["Dep 01: Python, Pandas & Out-of-Core Processing"]
        D2["Dep 02: SQL, NoSQL & Parquet Columnar Storage"]
        D3["Dep 03: Linear Algebra, Vectors, Matrices & Eigenvalues"]
        D4["Dep 04: Probability, Distributions & Statistics"]
        D5["Dep 05: Apache Spark & PySpark Zero-to-Hero"]
        D6["Dep 06: Scikit-Learn & Data Mining Workflows"]
    end

    subgraph M1["Module 01: Big Data Foundations & Paradigm (Weeks 1-2 Slides)"]
        L11["Lesson 1.1: Module Roadmap, Rubric & Healthcare Context"]
        L12["Lesson 1.2: 16GB RAM Challenge, AI Paradox & Big Data Definition"]
        L13["Lesson 1.3: 3Vs, 5Vs, 8Vs & Why Big Data != Lots of Data"]
        L14["Lesson 1.4: The Big Data Iceberg & End-to-End AI Pipeline"]
        L11 --> L12 --> L13 --> L14
    end

    subgraph M2["Module 02: Big Data Architectures & Distributed Processing"]
        L21["Lesson 2.1: HDFS, MapReduce & Apache Spark"]
        L22["Lesson 2.2: Data Warehouses, Data Lakes & Lakehouses"]
        L23["Lesson 2.3: Batch vs. Stream Processing & Kafka/Flink"]
        L24["Lesson 2.4: Microservices (MSA) & AWS Cloud Toolchain"]
        L21 --> L22 --> L23 --> L24
    end

    subgraph M3["Module 03: Data Mining Lifecycle, Math & Preprocessing"]
        L31["Lesson 3.1: KDD, CRISP-DM & SEMMA Lifecycles"]
        L32["Lesson 3.2: Proximity, Distance Metrics & Curse of Dimensionality"]
        L33["Lesson 3.3: Data Quality, Missing Data (MCAR/MAR/MNAR) & Outliers"]
        L34["Lesson 3.4: Feature Engineering, Scaling, Encoding & SMOTE"]
        L31 --> L32 --> L33 --> L34
    end

    subgraph M4["Module 04: Data Mining Algorithms & Model Justification"]
        L41["Lesson 4.1: Clustering (K-Means, Hierarchical, DBSCAN)"]
        L42["Lesson 4.2: Component Analysis (PCA, SVD, t-SNE/UMAP)"]
        L43["Lesson 4.3: Association Rules (Apriori/FP-Growth) & Time-Series"]
        L44["Lesson 4.4: Supervised Mining & LO4 Model Justification Matrix"]
        L41 --> L42 --> L43 --> L44
    end

    subgraph M5["Module 05: Governance, Privacy, Ethics, Green AI & Coursework"]
        L51["Lesson 5.1: Data Governance, Lineage & HL7 FHIR Interoperability"]
        L52["Lesson 5.2: Security, GDPR/HIPAA & k-Anonymity / Differential Privacy"]
        L53["Lesson 5.3: Algorithmic Bias, Fairness, SHAP & Green Big Data (SEE)"]
        L54["Lesson 5.4: 100% Coursework Portfolio Blueprint (Distinction Guide)"]
        L51 --> L52 --> L53 --> L54
    end

    D1 & D2 --> M1
    D2 & D5 --> M2
    D1 & D3 & D4 --> M3
    D3 & D4 & D6 --> M4
    D5 & D6 --> M5
    M1 --> M2 --> M3 --> M4 --> M5
```
