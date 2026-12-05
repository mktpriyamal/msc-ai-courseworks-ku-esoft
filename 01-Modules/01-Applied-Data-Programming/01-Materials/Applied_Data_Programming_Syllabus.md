# CI7340: Applied Data Programming — Complete Course Syllabus, Dependency Map & Study Roadmap

**Course Code:** CI7340  
**Module Title:** Applied Data Programming  
**Lecturer:** Dr. Lochandaka Ranathunga  
**Target Goal:** Master the complete lecture material from scratch through a structured, module-by-module learning path—combining 39 Core Module Lessons (`learnings/Module_0X_.../Lesson_X.Y_*.md`) and 46 Zero-to-Hero Dependency Lessons (`learnings/dependencies/<Dependency_Name>/`) with bidirectional links, English-primary technical/mathematical terminology, visual diagrams, and hands-on practical exercises.

---

## 1. Inventory of Lecture Materials in This Folder

Below is the complete list of PDF lecture notes (and companion practical files) available in this workspace, mapped to their role in the course:

### Lecture PDFs
1. **[Introduction to Applied Data Programming Module.pdf](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/Introduction%20to%20Applied%20Data%20Programming%20Module.pdf)** *(Note: An identical copy exists in [Lecture_week 1/Introduction to Applied Data Programming Module.pdf](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/Lecture_week%201/Introduction%20to%20Applied%20Data%20Programming%20Module.pdf))* — Course overview, learning outcomes, syllabus outline, recommended textbooks, and assessment structure.
2. **[Introduction to Data Science.pdf](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/Introduction%20to%20Data%20Science.pdf)** — Foundational concepts of data warehousing, ETL, Big Data, the Data Science discipline, workflows, and language comparisons (Python vs. R vs. SAS).
3. **[The Data Science Roadmap.pdf](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/The%20Data%20Science%20Roadmap.pdf)** — Chapter 2 from *The Data Science Handbook* (by Field Cady), detailing the end-to-end lifecycle of a real-world data science project from problem framing to code deployment.
4. **[Python Intro 3.pdf](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/Python%20Intro%203.pdf)** — Core Python programming fundamentals, interpreter modes, type systems, built-in data structures, control flow, basic functions, and input/output.
5. **[Python 3-2.pdf](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/Python%203-2.pdf)** — Intermediate Python concepts including modular programming (`.py` modules and `__name__`), advanced function arguments (`*args`, `**kwargs`, mutable default pitfalls), `lambda` functions, and list comprehensions.
6. **[(L) Introduction to Maths and Statistics-converted.pdf](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/(L)%20Introduction%20to%20Maths%20and%20Statistics-converted.pdf)** — Essential mathematical foundations (vectors, matrices, determinants, linear algebra terminology) and statistical concepts (descriptive vs. inferential statistics, central tendency, dispersion, correlation, normal distribution, confidence intervals, and hypothesis testing).
7. **[Intro-to-Visualization.pdf](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/Intro-to-Visualization.pdf)** — Theory and best practices of data visualization, Tufte's design principles, choosing the right chart for distributions/relationships/compositions/comparisons, and visualizing high-dimensional data.
8. **[Introduction to Exploratory Data nalysis.pdf](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/Introduction%20to%20Exploratory%20Data%20nalysis.pdf)** — Comprehensive guide to Exploratory Data Analysis (EDA) theory (data types, sources, measurement error, Anscombe's quartet, pattern discovery case studies) and hands-on data manipulation with the Python `pandas` library (`Series` and `DataFrame`).

### Companion Practical Notebooks & Datasets
- **[f1.ipynb](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/f1.ipynb)** — Practical lab for `Python Intro 3.pdf` and `Python 3-2.pdf`.
- **[Maths&stat.ipynb](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/Maths&stat.ipynb)** — Practical lab for `(L) Introduction to Maths and Statistics-converted.pdf` using `NumPy` and `SciPy`.
- **[Visualize.ipynb](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/Visualize.ipynb)** — Practical lab for `Intro-to-Visualization.pdf` using `Matplotlib`.
- **[EDA.ipynb](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/EDA.ipynb)**, **[Pivot.csv](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/Pivot.csv)**, & **[Stack_Unstack.xlsx](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/Stack_Unstack.xlsx)** — Practical lab and datasets for `Introduction to Exploratory Data nalysis.pdf` using `Pandas`.

---

## 2. Recommended Learning Order (Core Modules + Dependency Lesson Series)

To build a solid understanding from the ground up, follow this 6-Module progression alongside each module's dedicated **Zero-to-Hero Dependency Series**:

```mermaid
flowchart TD
    M1["Module 1: Course Orientation & The Data Science Landscape"]
    D1["Module 1 Dependencies:<br/>• Dep_01: RDBMS, SQL & Data Warehousing<br/>• Dep_02: Jupyter Notebook & DS Environment"]
    M2["Module 2: Python Programming Foundations"]
    D2["Module 2 Dependencies:<br/>• Dep_01: Memory, Pointers & Object References<br/>• Dep_02: Binary, IEEE-754, Unicode & Hash Tables"]
    M3["Module 3: Modular & Intermediate Python Programming"]
    D3["Module 3 Dependencies:<br/>• Dep_01: Namespaces, LEGB Scope & Call Stack<br/>• Dep_02: Functional Programming, Iterators & Generators"]
    M4["Module 4: Mathematics & Statistics for Data Science"]
    D4["Module 4 Dependencies:<br/>• Dep_01: NumPy Zero-to-Hero<br/>• Dep_02: SciPy for Scientific & Statistical Computing<br/>• Dep_03: Vectors & Matrices Geometric Intuition<br/>• Dep_04: Standard Deviation, Normal Dist & Hypothesis Testing"]
    M5["Module 5: Data Visualization Principles & Techniques"]
    D5["Module 5 Dependencies:<br/>• Dep_01: Matplotlib Zero-to-Hero<br/>• Dep_02: Seaborn & Statistical Visualization"]
    M6["Module 6: Exploratory Data Analysis (EDA) & Pandas Mastery"]
    D6["Module 6 Dependencies:<br/>• Dep_01: Pandas Zero-to-Hero<br/>• Dep_02: Data Formats (CSV/JSON/Excel), APIs & Web Scraping"]

    D1 --> M1 --> D2 --> M2 --> D3 --> M3 --> D4 --> M4 --> D5 --> M5 --> D6 --> M6
```

---

## 3. Detailed Module Breakdown, Core Lessons & Dependency Lesson Series

### Module 1: Course Orientation & The Data Science Landscape
**Folder:** `learnings/Module_01_Course_Orientation_and_Data_Science_Landscape/`  
**Source PDFs:**
- `Introduction to Applied Data Programming Module.pdf`
- `Introduction to Data Science.pdf`
- `The Data Science Roadmap.pdf`

#### Core Module Lessons (`Lesson 1.1` – `Lesson 1.8`):
- **Lesson 1.1: Module Overview, Expectations & Assessment Structure** (`Lesson_1.1_Module_Overview_Expectations_and_Assessment.md`) — CI7340 scope, 5 learning outcomes, recommended textbooks, and assessment breakdown (40% Report, 50% Practical, 10% Presentation).
- **Lesson 1.2: Data Asset Organization, Data Warehousing & ETL** (`Lesson_1.2_Data_Asset_Organization_Data_Warehousing_and_ETL.md`) — Evolution from spider-web extract systems to Data Warehouses, Operational (OLTP) vs. Informational (OLAP) processing, BI architectures, and ETL pipelines.
- **Lesson 1.3: Introduction to Big Data — Structured vs. Unstructured Data** (`Lesson_1.3_Introduction_to_Big_Data_Structured_vs_Unstructured.md`) — Real-world scale (Heathrow Airport, social media metrics), Structured RDBMS vs. Unstructured distributed systems, and the 5 Vs of Big Data.
- **Lesson 1.4: What is Data Science & The Role of a Data Scientist** (`Lesson_1.4_What_is_Data_Science_and_Role_of_Data_Scientist.md`) — Intersection of statistics, machine learning, and domain expertise; Data Analyst vs. Data Scientist responsibilities.
- **Lesson 1.5: Tools for Data Science — Python vs. R vs. SAS** (`Lesson_1.5_Tools_for_Data_Science_Python_vs_R_vs_SAS.md`) — Multi-criteria comparison of Python, R, and SAS, plus an introduction to the Python Data Science ecosystem (`NumPy`, `SciPy`, `Pandas`, `Matplotlib`, `Seaborn`, `Scikit-learn`).
- **Lesson 1.6: The Data Science Roadmap — Framing the Problem & Understanding Clients** (`Lesson_1.6_The_Data_Science_Roadmap_Framing_the_Problem.md`) — Field Cady's 6-stage lifecycle, Human Clients vs. Machine Clients, SOW vs. PRD.
- **Lesson 1.7: Grappling with Real-World Data — Basic Questions, Wrangling & Exploration** (`Lesson_1.7_Understanding_Data_Questions_Wrangling_and_Exploration.md`) — 10-question dataset audit checklist, motor failure target leakage trap, 4-step data wrangling recipe, and hypothesis generation.
- **Lesson 1.8: Feature Extraction, Modeling, Communication, Deployment & Iteration** (`Lesson_1.8_Feature_Extraction_Modeling_Communication_and_Deployment.md`) — Tabular feature extraction, classification/regression/clustering, batch vs. real-time deployment, runbooks, and unit tests.

#### Module 1 Dependency Lesson Series (`dependencies/`):
1. **`dependencies/Dep_01_RDBMS_SQL_and_Data_Warehousing_Foundations/`** *(Study before Lesson 1.2 & Lesson 1.3)*
   - `01_Relational_Databases_Tables_Keys_and_SQL_Basics.md` — Tables, rows, columns, Primary Keys (PK), Foreign Keys (FK), and core SQL queries (`SELECT`, `WHERE`, `JOIN`, `GROUP BY`).
   - `02_OLTP_vs_OLAP_and_Star_Snowflake_Schemas.md` — Normalization vs. Denormalization, Fact Tables, Dimension Tables, Star Schema, and Snowflake Schema.
   - `03_ETL_Pipelines_Data_Warehouses_Data_Marts_and_Data_Lakes.md` — End-to-end ETL vs. ELT pipelines, staging areas, Data Warehouses vs. Data Marts vs. Data Lakes.
2. **`dependencies/Dep_02_Jupyter_Notebook_and_Data_Science_Environment/`** *(Study before Lesson 1.1 & Lesson 1.5)*
   - `01_Python_Environments_Pip_Conda_and_Virtualenv.md` — Managing isolated Python environments (`venv`, `conda`) and package managers (`pip`) to avoid dependency conflicts.
   - `02_Jupyter_Notebook_Architecture_Kernels_and_Shortcuts.md` — Client-server-kernel architecture, `.ipynb` JSON structure, Command vs. Edit mode, and essential shortcuts.
   - `03_Markdown_Magic_Commands_and_Reproducible_DS_Workflows.md` — Writing LaTeX formulas and documentation in Markdown, IPython magic commands (`%timeit`, `%matplotlib inline`, `!pip`), and kernel state hygiene.

---

### Module 2: Python Programming Foundations
**Folder:** `learnings/Module_02_Python_Programming_Foundations/`  
**Source PDF:** `Python Intro 3.pdf` *(Companion Lab: `f1.ipynb`)*

#### Core Module Lessons (`Lesson 2.1` – `Lesson 2.7`):
- **Lesson 2.1: Introduction to Python & The Python Interpreter** (`Lesson_2.1_Introduction_to_Python_and_Interpreter.md`) — Python history, multi-paradigm features, bytecode compilation on the PVM, Normal vs. Interactive REPL modes, CLI flags (`-c`, `-O`, `-d`).
- **Lesson 2.2: Python Syntax Fundamentals, Dynamic Typing & Numeric Types** (`Lesson_2.2_Python_Syntax_Dynamic_Typing_and_Numeric_Types.md`) — Significant whitespace, comments/docstrings, Strong vs. Dynamic typing, `int`, `float`, `complex`, and arithmetic operators.
- **Lesson 2.3: Sequence Data Types — Strings, Unicode, Lists & Tuples** (`Lesson_2.3_Sequence_Data_Types_Strings_Unicode_Lists_Tuples.md`) — Sequence hierarchy, string immutability, escape sequences, raw strings, Unicode/UTF-8 encoding, Tuples vs. mutable Lists.
- **Lesson 2.4: Common & Mutable Sequence Operations** (`Lesson_2.4_Common_and_Mutable_Sequence_Operations.md`) — Indexing, slicing (`s[i:j:k]`), concatenation, repetition, and in-place list mutations (`.append()`, `.extend()`, `.insert()`, `.pop()`, `.remove()`, `.sort()`, slice assignment).
- **Lesson 2.5: Sets and Dictionaries (Mappings)** (`Lesson_2.5_Sets_and_Dictionaries_Mappings.md`) — Unordered unique `set`/`frozenset` operations (union, intersection, difference, symmetric difference) and hash-table `dict` key-value mappings.
- **Lesson 2.6: Control Flow Tools — Conditionals, Loops & `range()`** (`Lesson_2.6_Control_Flow_Conditionals_Loops_and_Range.md`) — `while`, `if/elif/else`, `for`, `range()`, `break`, `continue`, `pass`, loop `else` clause (prime number check), and Even Fibonacci Sum calculation.
- **Lesson 2.7: Defining Functions, Reference Semantics & User Input** (`Lesson_2.7_Defining_Functions_Reference_Semantics_and_Input.md`) — `def`, tuple return unpacking, Pass-by-Object-Reference semantics, `__name__ == "__main__"`, and `input()` vs. `raw_input()`.

#### Module 2 Dependency Lesson Series (`dependencies/`):
1. **`dependencies/Dep_01_Computer_Memory_Pointers_and_Object_References/`** *(Study before Lesson 2.2, Lesson 2.4 & Lesson 2.7)*
   - `01_How_RAM_Works_Stack_vs_Heap_and_PyObject_Structure.md` — Memory addresses, Stack vs. Heap allocation, and CPython's `PyObject` header (reference count, type pointer, value).
   - `02_Variables_as_Name_Tags_id_is_vs_Double_Equals.md` — Why Python variables are labels/references rather than C-style memory boxes; `id()`, `is` (identity) vs. `==` (equality), and integer interning.
   - `03_Mutability_Aliasing_Shallow_Copy_and_Deep_Copy.md` — In-place mutation vs. rebinding, aliasing bugs with nested lists, Shallow Copy (`list.copy()`, `[:]`) vs. Deep Copy (`copy.deepcopy()`).
2. **`dependencies/Dep_02_Number_Systems_Binary_Unicode_and_Hash_Tables/`** *(Study before Lesson 2.2, Lesson 2.3 & Lesson 2.5)*
   - `01_Binary_Hexadecimal_and_IEEE754_Floating_Point_Precision.md` — Base-2 and Base-16 number systems, IEEE 754 floating-point representation, why `0.1 + 0.2 != 0.3`, and `math.isclose()` / `decimal.Decimal`.
   - `02_Character_Encoding_ASCII_Unicode_Code_Points_and_UTF8.md` — ASCII tables, Unicode code points (`ord()`, `chr()`), variable-length UTF-8 byte encoding (including Sinhala characters), and `.encode()`/`.decode()`.
   - `03_How_Hash_Functions_and_Hash_Tables_Power_Sets_and_Dicts.md` — `hash()`, hash buckets, collision resolution, why mutable objects (`list`) are unhashable, and why `set`/`dict` lookup is $O(1)$ compared to $O(n)$ in lists.

---

### Module 3: Modular & Intermediate Python Programming
**Folder:** `learnings/Module_03_Modular_and_Intermediate_Python/`  
**Source PDF:** `Python 3-2.pdf` *(Companion Lab: `f1.ipynb`)*

#### Core Module Lessons (`Lesson 3.1` – `Lesson 3.5`):
- **Lesson 3.1: Python Modules, Import Mechanics & `__name__ == "__main__"`** (`Lesson_3.1_Python_Modules_Import_Mechanics_and_Main.md`) — Reusable `.py` modules (`fib.py`), import styles, `sys.modules` caching, and the `foo.py`/`bar.py` circular import execution trace.
- **Lesson 3.2: The Module Search Path (`sys.path` & `PYTHONPATH`)** (`Lesson_3.2_The_Module_Search_Path_sys_path_and_PYTHONPATH.md`) — Built-in modules, `sys.path` resolution order, `PYTHONPATH` environment variable, and runtime path modification.
- **Lesson 3.3: Function Arguments — Default Values & The Mutable Default Pitfall** (`Lesson_3.3_Function_Arguments_Default_Values_and_Mutable_Pitfall.md`) — Default parameters, the classic mutable default (`item_list=[]`) bug via `__defaults__`, and the `None` sentinel pattern.
- **Lesson 3.4: Keyword Arguments, Packing (`*args`, `**kwargs`) & Unpacking** (`Lesson_3.4_Keyword_Arguments_Packing_args_kwargs_and_Unpacking.md`) — Positional vs. keyword ordering rules, `*args` tuple packing, `**kwargs` dict packing, and call-time `*`/`**` unpacking.
- **Lesson 3.5: Anonymous `lambda` Functions & List Comprehensions** (`Lesson_3.5_Anonymous_Lambda_Functions_and_List_Comprehensions.md`) — Single-expression `lambda` functions, list comprehensions with filtering, nested loops, and 2D matrix transposition.

#### Module 3 Dependency Lesson Series (`dependencies/`):
1. **`dependencies/Dep_01_Python_Namespaces_LEGB_Scope_and_Call_Stack/`** *(Study before Lesson 3.1, Lesson 3.2 & Lesson 3.3)*
   - `01_What_is_a_Namespace_globals_locals_and_dir.md` — Namespaces as symbol-to-object dictionaries, module vs. function namespaces, and inspecting scopes with `globals()`, `locals()`, and `dir()`.
   - `02_The_LEGB_Scope_Rule_global_and_nonlocal_Keywords.md` — Local, Enclosing, Global, and Built-in scope resolution, variable shadowing, `UnboundLocalError`, and `global` vs. `nonlocal`.
   - `03_Call_Stack_Frames_and_Definition_Time_vs_Runtime_Evaluation.md` — How stack frames are pushed/popped on function calls, first-class function objects, and why default arguments (`__defaults__`) are bound at `def` time rather than call time.
2. **`dependencies/Dep_02_Functional_Programming_Iterators_and_Generators/`** *(Study before Lesson 3.5)*
   - `01_First_Class_Functions_Higher_Order_Functions_map_filter_sorted.md` — Treating functions as data, closures, and higher-order functions (`map()`, `filter()`, `sorted(key=...)`, `functools.reduce()`).
   - `02_Iterables_vs_Iterators_and_the_Iterator_Protocol.md` — How `for` loops work under the hood using `iter()`, `next()`, `__iter__()`, `__next__()`, and `StopIteration`.
   - `03_Generator_Functions_yield_and_Generator_Expressions.md` — Lazy evaluation with `yield`, generator expressions `(x**2 for x in seq)` vs. list comprehensions `[x**2 for x in seq]`, and processing massive datasets with $O(1)$ memory.

---

### Module 4: Mathematics & Statistics for Data Science
**Folder:** `learnings/Module_04_Mathematics_and_Statistics_for_Data_Science/`  
**Source PDF:** `(L) Introduction to Maths and Statistics-converted.pdf` *(Companion Lab: `Maths&stat.ipynb`)*

#### Core Module Lessons (`Lesson 4.1` – `Lesson 4.7`):
- **Lesson 4.1: Linear Algebra Revision — Vectors & Vector Operations** (`Lesson_4.1_Linear_Algebra_Vectors_and_Vector_Operations.md`) — Scalars, $n$-dimensional vectors, special vectors (Zero, Ones, Unit), vector addition, magnitude/norm, dot product, angle between vectors, and 3D cross product in `NumPy`.
- **Lesson 4.2: Matrices, Determinants, Transpose & Matrix Terminology** (`Lesson_4.2_Matrices_Determinants_Transpose_and_Terminology.md`) — $m \times n$ matrices, $2 \times 2$ and $3 \times 3$ determinants, transpose, matrix arithmetic, matrix multiplication (`@`), special matrix types, trace, rank, and eigenvalues/eigenvectors.
- **Lesson 4.3: Introduction to Statistics — Population, Sample & Categories** (`Lesson_4.3_Introduction_to_Statistics_Population_Sample_Categories.md`) — Role of statistics in Data Science/ML, Population ($\mu, \sigma$) vs. Sample ($\bar{x}, s$), sampling strategies, and Descriptive vs. Inferential Statistics.
- **Lesson 4.4: Descriptive Statistics I — Measures of Central Tendency** (`Lesson_4.4_Descriptive_Statistics_I_Measures_of_Central_Tendency.md`) — Mean, Median (odd/even $n$), and Mode, outlier sensitivity, and skewness relationships.
- **Lesson 4.5: Descriptive Statistics II — Measures of Spread (Variability) & Correlation** (`Lesson_4.5_Descriptive_Statistics_II_Measures_of_Spread_and_Correlation.md`) — Range, Quartiles ($Q_1, Q_2, Q_3$), Interquartile Range ($\text{IQR}$), Variance ($\sigma^2, s^2$), Standard Deviation ($\sigma, s$), and Pearson Linear Correlation Coefficient ($r$).
- **Lesson 4.6: The Normal (Gaussian) Distribution** (`Lesson_4.6_The_Normal_Gaussian_Distribution.md`) — Bell curve properties, Probability Density Function (PDF) formula, Standard Normal Distribution ($Z$-scores), and the $68\% - 95\% - 99.7\%$ Empirical Rule.
- **Lesson 4.7: Inferential Statistics — Confidence Intervals & Hypothesis Testing** (`Lesson_4.7_Inferential_Statistics_Confidence_Intervals_and_Hypothesis_Testing.md`) — Point vs. Interval estimation, Confidence Intervals ($\bar{x} \pm Z \frac{s}{\sqrt{n}}$), Null ($H_0$) vs. Alternative ($H_1$) Hypotheses, $p$-values, Student's $t$-test, and One-Way ANOVA.

#### Module 4 Dependency Lesson Series (`dependencies/`):
1. **`dependencies/Dep_01_NumPy_Zero_to_Hero/`** *(Study before Lesson 4.1 & Lesson 4.2)*
   - `01_What_is_NumPy_and_ndarrays_Memory_Architecture.md` — Why Python lists are slow for math, contiguous C arrays in `ndarray`, `.ndim`, `.shape`, `.size`, `.dtype`, and `itemsize`.
   - `02_Array_Creation_Indexing_Slicing_and_Reshaping.md` — `np.array`, `zeros`, `ones`, `eye`, `arange`, `linspace`, 2D/3D indexing, boolean masking, `.reshape()`, and views vs. copies.
   - `03_Vectorization_Broadcasting_and_Universal_Functions.md` — Eliminating Python loops with `ufuncs`, element-wise operations, and the 3 rules of NumPy Broadcasting.
   - `04_NumPy_Linear_Algebra_linalg_and_Statistical_Aggregations.md` — `np.dot`, `@`, `np.cross`, `np.linalg` (`norm`, `det`, `inv`, `eig`, `matrix_rank`, `solve`), and axis-based aggregations (`axis=0` vs. `axis=1`).
2. **`dependencies/Dep_02_SciPy_for_Scientific_and_Statistical_Computing/`** *(Study before Lesson 4.4 – Lesson 4.7)*
   - `01_Introduction_to_SciPy_Ecosystem_and_scipy_linalg.md` — How `SciPy` builds on `NumPy`, overview of subpackages, and `scipy.linalg` vs. `numpy.linalg`.
   - `02_SciPy_stats_Distributions_PDF_CDF_PPF_and_Z_Scores.md` — Continuous and discrete random variables in `scipy.stats`, `.pdf()`, `.cdf()`, `.sf()`, `.ppf()`, `.rvs()`, and `stats.zscore()`.
   - `03_Statistical_Tests_in_SciPy_ttest_ANOVA_and_Correlation.md` — Computing descriptive stats (`stats.mode`, `stats.iqr`, `stats.describe`), correlation (`pearsonr`, `spearmanr`), `ttest_1samp`, `ttest_ind`, `ttest_rel`, and `f_oneway`.
3. **`dependencies/Dep_03_Vectors_and_Matrices_Intuition/`** *(Study alongside Lesson 4.1 & Lesson 4.2)*
   - `01_Geometric_Intuition_of_Vectors_Norm_Dot_and_Cross_Product.md` — Visual intuition of vectors as arrows and data points, $L_1$/$L_2$ norms, dot product as projection/cosine similarity, and 3D cross product right-hand rule.
   - `02_Matrices_as_Linear_Transformations_and_Determinant_Area.md` — Why matrix multiplication works the way it does, transforming basis vectors $\hat{i}$ and $\hat{j}$, and determinant as the area/volume scaling factor (singular matrices when $\det(A)=0$).
   - `03_Eigenvalues_Eigenvectors_and_Matrix_Rank_From_Scratch.md` — Linear independence, span, Matrix Rank as true information dimensionality, and step-by-step derivation of $\det(A - \lambda I) = 0$ for Principal Component Analysis (PCA).
4. **`dependencies/Dep_04_Standard_Deviation_Normal_Distribution_and_Hypothesis_Testing/`** *(Study alongside Lesson 4.3 – Lesson 4.7)*
   - `01_Intuition_of_Variance_Standard_Deviation_and_Bessels_Correction.md` — Why deviations sum to zero, why we square deviations, and a visual/mathematical proof of why sample variance divides by $n-1$ (Degrees of Freedom / Bessel's Correction).
   - `02_Probability_Distributions_Central_Limit_Theorem_and_Normal_Distribution.md` — Discrete PMF vs. Continuous PDF, why the Normal Distribution appears everywhere in nature via the Central Limit Theorem (CLT), and reading $Z$-tables.
   - `03_Sampling_Distributions_Standard_Error_and_Confidence_Intervals.md` — Standard Deviation ($s$) vs. Standard Error of the Mean ($\text{SEM} = \frac{s}{\sqrt{n}}$), what "95% Confidence" actually means across 100 repeated samples, and $Z$-intervals vs. $t$-intervals.
   - `04_Complete_Guide_to_Hypothesis_Testing_p_values_t_test_and_ANOVA.md` — The courtroom analogy ($H_0$ = innocent until proven guilty), Type I ($\alpha$) vs. Type II ($\beta$) errors, one-tailed vs. two-tailed $p$-values, and when to choose $Z$-test, $t$-test, or ANOVA ($F = \frac{\text{MS}_{\text{between}}}{\text{MS}_{\text{within}}}$).

---

### Module 5: Data Visualization Principles & Techniques
**Folder:** `learnings/Module_05_Data_Visualization_Principles_and_Techniques/`  
**Source PDF:** `Intro-to-Visualization.pdf` *(Companion Lab: `Visualize.ipynb`)*

#### Core Module Lessons (`Lesson 5.1` – `Lesson 5.5`):
- **Lesson 5.1: The Purpose of Data Visualization & Tufte's Design Principles** (`Lesson_5.1_Purpose_of_Data_Visualization_and_Tufte_Principles.md`) — Analysis vs. Communication, Edward Tufte's graphical excellence, Lie Factor formula, Data-Ink Ratio, and eliminating Chart-Junk.
- **Lesson 5.2: Choosing the Right Visualization — Distributions & Relationships** (`Lesson_5.2_Choosing_Right_Visualization_Distributions_and_Relationships.md`) — The 4 chart families, Bar Plots ($\le 15$ categories), Histograms (bin width sensitivity), Scatter Plots (2D relationships), and Line Plots (time series).
- **Lesson 5.3: Visualizing Composition, Spread & Comparisons** (`Lesson_5.3_Visualizing_Composition_Spread_and_Comparisons.md`) — Pie Charts (and human angle perception limits), Box-and-Whisker Plots (5-number summary, $1.5 \times \text{IQR}$ fences, skewness), Stacked Area Graphs, and Overlaid Histograms/KDEs.
- **Lesson 5.4: "Visualizing the Impossible" — High-Dimensional & Multivariate Data** (`Lesson_5.4_Visualizing_the_Impossible_High_Dimensional_and_Multivariate.md`) — Small multiples/Pair plots, encoding extra dimensions via Color Hue/Saturation and Bubble Size, Heatmaps, and Multivariate Bar Plots with 95% Confidence Intervals.
- **Lesson 5.5: Graph Selection Criteria & Human Visual Perception** (`Lesson_5.5_Graph_Selection_Criteria_and_Human_Visual_Perception.md`) — 5 formal evaluation criteria (Apprehension, Clarity, Truthfulness, Efficiency, Necessity), Pre-attentive Processing, and Cleveland & McGill's visual encoding hierarchy.

#### Module 5 Dependency Lesson Series (`dependencies/`):
1. **`dependencies/Dep_01_Matplotlib_Zero_to_Hero/`** *(Study before Lesson 5.1 – Lesson 5.5)*
   - `01_Matplotlib_Anatomy_Figure_Axes_and_Pyplot_vs_OO_API.md` — Anatomy of a Matplotlib chart (`Figure`, `Axes`, `Axis`, `Artist`) and why the Object-Oriented API (`fig, ax = plt.subplots()`) is preferred over stateful `plt.*` calls.
   - `02_Customizing_Plots_Colors_Markers_Labels_Legends_and_Spines.md` — Controlling colors, colormaps, markers, line styles, axis limits, ticks, legends, gridlines, and removing top/right spines (`ax.spines`).
   - `03_Subplots_GridSpec_Annotations_and_Saving_Publication_Figures.md` — Building multi-panel grids (`plt.subplots(nrows, ncols)`, `GridSpec`), sharing axes, adding callout arrows (`ax.annotate()`), and exporting high-DPI PNG/PDF figures.
   - `04_Statistical_Charts_in_Matplotlib_Histograms_Boxplots_ErrorBars_Heatmaps.md` — Step-by-step code mastery of `ax.bar()`, `ax.hist()`, `ax.scatter()`, `ax.boxplot()`, `ax.stackplot()`, `ax.errorbar()`, and `ax.imshow()`.
2. **`dependencies/Dep_02_Seaborn_and_Statistical_Visualization/`** *(Study before Lesson 5.3 & Lesson 5.4)*
   - `01_Introduction_to_Seaborn_Themes_and_DataFrame_Integration.md` — How `Seaborn` wraps `Matplotlib`, built-in themes (`sns.set_theme()`), color palettes, and directly mapping `Pandas` DataFrame columns to visual channels (`x`, `y`, `hue`, `size`, `style`).
   - `02_Distribution_Categorical_and_Relational_Plots_in_Seaborn.md` — Mastering `sns.histplot(kde=True)`, `sns.kdeplot()`, `sns.boxplot()`, `sns.violinplot()`, `sns.barplot(errorbar=('ci', 95))`, `sns.scatterplot()`, and `sns.lineplot()`.
   - `03_Multivariate_Visualization_PairPlot_FacetGrid_and_Heatmaps.md` — Visualizing high-dimensional datasets with `sns.pairplot()`, `sns.FacetGrid()`, `sns.jointplot()`, and annotated correlation matrices (`sns.heatmap(annot=True)`).

---

### Module 6: Exploratory Data Analysis (EDA) & Pandas Mastery
**Folder:** `learnings/Module_06_Exploratory_Data_Analysis_and_Pandas_Mastery/`  
**Source PDF:** `Introduction to Exploratory Data nalysis.pdf` *(Companion Lab: `EDA.ipynb`, `Pivot.csv`, `Stack_Unstack.xlsx`)*

#### Core Module Lessons (`Lesson 6.1` – `Lesson 6.7`):
- **Lesson 6.1: Nature of Data — Sources, Types & Common Data Quality Issues** (`Lesson_6.1_Nature_of_Data_Sources_Types_and_Quality_Issues.md`) — Datum vs. Data, Internal vs. External sources (APIs, RSS, Web Scraping), Qualitative vs. Quantitative, Atomic vs. Compound types, and the 4 classic data quality issues.
- **Lesson 6.2: Foundations of EDA vs. Confirmatory Data Analysis (CDA)** (`Lesson_6.2_Foundations_of_EDA_vs_Confirmatory_Data_Analysis.md`) — The 3 pillars of EDA, Anscombe's Quartet ("Beware of Summary Stats"), EDA vs. CDA, and Classical Measurement Theory ($X = T + e$).
- **Lesson 6.3: Data Organization (Stacked vs. Unstacked) & Step-by-Step Variance Analysis** (`Lesson_6.3_Data_Organization_Stacked_vs_Unstacked_and_Variance_Analysis.md`) — Stacked (Long) vs. Unstacked (Wide) formats, manual sample variance ($\frac{\sum (x - \bar{x})^2}{n - 1}$) calculation across Before/During/After conditions, and the 4-Step Data Analysis Template.
- **Lesson 6.4: Pattern Recognition & Classic EDA Case Studies** (`Lesson_6.4_Pattern_Recognition_and_Classic_EDA_Case_Studies.md`) — Attendance vs. Language Learning anomaly, NameVoyager (6 visual variables), Data Reduction, Lord Rayleigh's Nitrogen/Argon discovery, and Hick's Law logarithmic modeling.
- **Lesson 6.5: Introduction to `Pandas` & Mastering `Series`** (`Lesson_6.5_Introduction_to_Pandas_and_Mastering_Series.md`) — `Series`, `DataFrame`, and `Panel` overview, creating `Series` from arrays/dicts/scalars, custom index alignment, vectorized operations, `.head()`/`.tail()`, and `.loc[]` vs. `.iloc[]`.
- **Lesson 6.6: Mastering `Pandas` `DataFrame` — Creation, I/O & Structural Manipulation** (`Lesson_6.6_Mastering_Pandas_DataFrame_Creation_IO_and_Manipulation.md`) — Constructing DataFrames, `read_csv()`/`to_csv()`, column selection/addition/deletion/renaming, row slicing, `.drop()`, `.iterrows()`, and Boolean Indexing.
- **Lesson 6.7: DataFrame Arithmetic, Merging, Joining & Advanced EDA** (`Lesson_6.7_DataFrame_Arithmetic_Merging_Joining_and_Advanced_EDA.md`) — Binary DataFrame operations (`.add()`, `.sub()`, `.mul()`, `.div()`), `pd.concat()`, relational joins with `pd.merge()` (Inner, Left, Right, Outer), `.dropna()`/`.fillna()`, `.groupby()`, `.pivot()`, and `.stack()`/`.unstack()`.

#### Module 6 Dependency Lesson Series (`dependencies/`):
1. **`dependencies/Dep_01_Pandas_Zero_to_Hero/`** *(Study before Lesson 6.5 – Lesson 6.7)*
   - `01_Pandas_Core_Architecture_Index_Series_and_DataFrame_Internals.md` — How `Pandas` builds on `NumPy`, immutable `Index` hash tables, automatic index alignment during arithmetic, and inspecting schemas with `.info()`, `.dtypes`, and `.describe()`.
   - `02_Mastering_loc_iloc_Boolean_Masking_and_SettingWithCopyWarning.md` — Deep dive into label-based `.loc[]` vs. integer position-based `.iloc[]`, compound Boolean masks (`&`, `|`, `~`, `.isin()`, `.query()`), and solving the notorious `SettingWithCopyWarning`.
   - `03_Data_Cleaning_Missing_Values_Duplicates_String_and_Datetime_Methods.md` — Detecting/imputing `NaN`/`pd.NA` (`.isna()`, `.dropna()`, `.fillna()`), `.drop_duplicates()`, type casting (`.astype()`, `pd.to_numeric()`), vectorized `.str` methods, and `.dt` datetime accessors.
   - `04_Split_Apply_Combine_GroupBy_Pivot_Tables_Reshaping_and_Relational_Joins.md` — The Split-Apply-Combine paradigm (`.groupby().agg()`), reshaping between Wide and Long formats (`melt()`, `pivot()`, `pivot_table()`, `stack()`, `unstack()`), and relational joins (`pd.merge()`).
2. **`dependencies/Dep_02_Data_Formats_CSV_JSON_Excel_APIs_and_Web_Scraping/`** *(Study before Lesson 6.1 & Lesson 6.6)*
   - `01_Tabular_and_Hierarchical_File_Formats_CSV_TSV_Excel_and_JSON.md` — Delimiters, headers, encodings in CSV/TSV, multi-sheet `.xlsx` workbooks (`openpyxl`), and nested JSON structures (`pd.json_normalize()`).
   - `02_Fetching_External_Data_REST_APIs_HTTP_Requests_and_RSS_Feeds.md` — How HTTP `GET` requests, status codes, query parameters, and headers work using Python's `requests` library, plus parsing JSON API responses and XML/RSS feeds into DataFrames.
   - `03_Web_Scraping_Fundamentals_HTML_DOM_and_BeautifulSoup_to_DataFrame.md` — HTML tags, attributes, and DOM trees, extracting tables and elements with `BeautifulSoup` and `pd.read_html()`, and ethical scraping (`robots.txt`, rate limiting).
