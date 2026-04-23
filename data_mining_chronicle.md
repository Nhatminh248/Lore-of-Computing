# Chương 1: Introduction — What Is Data Mining?

---

## 1. Data Mining vs. KDD

### Bối cảnh lịch sử & Câu hỏi thúc đẩy

Cuối thập niên 1980, các doanh nghiệp bắt đầu tích lũy dữ liệu giao dịch với tốc độ chưa từng có — Walmart ghi nhận hàng triệu transaction mỗi ngày, các ngân hàng lưu trữ lịch sử tín dụng hàng chục năm. Câu hỏi nảy sinh không phải là _"Làm sao truy vấn dữ liệu?"_ (SQL đã giải quyết tốt) mà là _"Làm sao tự động phát hiện tri thức ẩn mà ta chưa biết mình cần tìm?"_

Năm 1989, tại workshop IJCAI, Fayyad, Piatetsky-Shapiro và Smyth lần đầu hệ thống hóa khái niệm **KDD — Knowledge Discovery in Databases**, đặt Data Mining vào đúng vị trí: một _bước_ trong pipeline lớn hơn, không phải toàn bộ quá trình.

Lý do tách _mining_ khỏi _querying_: SQL trả lời câu hỏi bạn **đã biết cần hỏi**. Data Mining tìm pattern bạn **chưa biết là tồn tại**. Đây là ranh giới giữa _deductive retrieval_ và _inductive discovery_.

### Pipeline KDD — 7 bước theo thứ tự bắt buộc

```
Raw Data
   │
   ▼
[1] Data Cleaning          ← xử lý missing values, noise, inconsistency
   │
   ▼
[2] Data Integration       ← gộp nhiều nguồn, giải quyết schema conflict
   │
   ▼
[3] Data Selection         ← chọn tập dữ liệu liên quan đến task
   │
   ▼
[4] Data Transformation    ← normalization, aggregation, feature construction
   │
   ▼
[5] DATA MINING ◄──────── đây mới là bước "mining" thực sự
   │
   ▼
[6] Pattern Evaluation     ← lọc pattern thực sự thú vị (interestingness)
   │
   ▼
[7] Knowledge Presentation ← visualization, report cho end-user
```

> **Bẫy đề thi #1:** Đề hỏi "KDD gồm mấy bước?" — đáp án là **7 bước**, không phải 5 hay 6. Nhiều tài liệu tóm tắt bỏ sót _Data Selection_ hoặc gộp _Cleaning + Integration_. Sách Han (3rd ed.) liệt kê đủ 7, theo đúng thứ tự trên.

> **Bẫy đề thi #2:** "Data Mining là gì?" — câu trả lời chính xác là _bước thứ 5 trong KDD pipeline_, không phải đồng nghĩa với KDD. Đề thi thường cho 4 phương án trong đó có một phương án nói "Data Mining = KDD" — đó là **sai**.

**Phân biệt nhanh:**

|         | KDD                 | Data Mining               |
| ------- | ------------------- | ------------------------- |
| Phạm vi | Toàn bộ process     | 1 bước trong process      |
| Đầu vào | Raw databases       | Cleaned, transformed data |
| Đầu ra  | Knowledge           | Patterns / Models         |
| Chủ thể | Con người + công cụ | Thuật toán                |

---

## 2. Các loại dữ liệu có thể mine

### Bối cảnh & Trực giác thiết kế

Không có một thuật toán mining "vạn năng" vì mỗi kiểu dữ liệu có **cấu trúc thông tin nền tảng khác nhau** — điều đó buộc phải có phương pháp đặc thù.

### Taxonomy & Đặc trưng ảnh hưởng đến method choice

**Relational Database**

- Cấu trúc: bảng 2D, schema cố định, quan hệ qua foreign key
- Method phù hợp: association rules, classification, clustering trên attribute
- Đặc trưng ảnh hưởng: dữ liệu đã normalized → cần join trước khi mine; volume lớn → cần scalable algorithm

**Data Warehouse / OLAP**

- Cấu trúc: star/snowflake schema, fact table + dimension tables, dữ liệu đã aggregated theo nhiều chiều (cube)
- Method phù hợp: multidimensional mining, generalization, trend analysis
- Đặc trưng ảnh hưởng: dữ liệu tổng hợp theo roll-up/drill-down → mining trên nhiều granularity level

> **OLTP vs OLAP — bẫy đề thi kinh điển:**

|                | OLTP                      | OLAP                          |
| -------------- | ------------------------- | ----------------------------- |
| Mục đích       | Xử lý giao dịch hàng ngày | Phân tích, ra quyết định      |
| Thao tác chính | INSERT, UPDATE, DELETE    | SELECT, aggregation           |
| Dữ liệu        | Current, detailed         | Historical, summarized        |
| Schema         | Normalized (3NF)          | Denormalized (star/snowflake) |
| Ví dụ          | Hệ thống POS, ATM         | Data warehouse, BI dashboard  |
| Query          | Đơn giản, nhanh           | Phức tạp, chậm, nhiều join    |

**Transactional Database**

- Cấu trúc: mỗi record là một giao dịch gồm tập items (TID, {items})
- Method phù hợp: **association rule mining** (Apriori, FP-Growth) — đây là _native format_ của basket analysis
- Đặc trưng ảnh hưởng: không có schema cố định, item set có độ dài biến thiên → cần lattice traversal

**Spatial Data**

- Cấu trúc: tọa độ địa lý, polygon, raster/vector
- Method phù hợt: spatial clustering (DBSCAN phù hợp hơn K-Means vì không cần định nghĩa trước số cluster), spatial association rules
- Đặc trưng ảnh hưởng: _spatial autocorrelation_ (Tobler's law: "gần nhau thì giống nhau") → Euclidean distance không đủ, cần spatial distance function

**Time-Series & Sequence Data**

- Cấu trúc: giá trị theo thứ tự thời gian (time-series) hoặc thứ tự sự kiện (sequence)
- Method phù hợp: trend analysis, seasonality decomposition, sequential pattern mining (PrefixSpan, GSP)
- Đặc trưng ảnh hưởng: **temporal dependency** — các điểm không independent → classical i.i.d. assumption bị vi phạm

**Text & Web Data**

- Cấu trúc: unstructured (text) hoặc semi-structured (HTML, XML, hyperlinks)
- Method phù hợp: text mining (TF-IDF, topic modeling), web content/structure/usage mining
- Đặc trưng ảnh hưởng: high-dimensional sparse vector space → cần dimensionality reduction (LSA, PCA)

**Multimedia Data**

- Cấu trúc: image, audio, video — raw pixel/waveform
- Method phù hợt: feature extraction trước, rồi mine trên feature vector
- Đặc trưng ảnh hưởng: semantic gap giữa low-level features và high-level meaning

**Stream Data**

- Cấu trúc: unbounded, arrives continuously, không thể lưu toàn bộ
- Method phù hợp: one-pass algorithms, sliding window, sketch structures (Count-Min Sketch)
- Đặc trưng ảnh hưởng: **concept drift** — distribution thay đổi theo thời gian → model cần adaptive

---

## 3. Các loại pattern/knowledge được khai phá

### Taxonomy với mapping Data Type → Task

```
Pattern Types
├── Association Rules         → Transactional, Relational
├── Classification Rules      → Relational, Data Warehouse (labeled data)
├── Regression/Prediction     → Relational, Time-Series
├── Clusters                  → Bất kỳ loại nào (unlabeled)
├── Outliers/Anomalies        → Transactional, Stream, Spatial
├── Generalization            → Data Warehouse (drill-up)
└── Sequential Patterns       → Time-Series, Sequence, Web logs
```

**Association Rules** — dạng $X \Rightarrow Y$ với support $s$ và confidence $c$:

$$\text{support}(X \Rightarrow Y) = P(X \cup Y)$$
$$\text{confidence}(X \Rightarrow Y) = P(Y | X) = \frac{P(X \cup Y)}{P(X)}$$

Ví dụ: $\{\text{beer}\} \Rightarrow \{\text{diaper}\}$, support = 2%, confidence = 60%

**Clusters** — nhóm các object tương đồng mà không cần nhãn trước:

- Hard clustering: mỗi điểm thuộc đúng 1 cluster (K-Means)
- Soft clustering: mỗi điểm có xác suất thuộc nhiều cluster (GMM)

**Outliers** — điểm không conform với behavior chung. Quan trọng trong fraud detection, network intrusion.

**Generalization** — từ low-level data lên high-level description. Ví dụ: từ các giao dịch cụ thể → "khách hàng 25–35 tuổi, thu nhập trung bình mua điện tử nhiều vào Q4".

---

## 4. Data Mining Functionalities: Descriptive vs. Predictive

### Trực giác phân biệt

**Descriptive mining** trả lời: _"Dữ liệu trông như thế nào?"_ — không có target variable, không cần nhãn, tập trung mô tả cấu trúc nội tại.

**Predictive mining** trả lời: _"Với input X, output Y là gì?"_ — có target variable, học từ labeled data (supervised) hoặc học cấu trúc để dự báo (time-series).

### Decision Framework

```
Có nhãn (labeled data)?
├── Có → PREDICTIVE
│   ├── Target rời rạc → Classification (Decision Tree, SVM, Neural Net)
│   ├── Target liên tục → Regression (Linear Regression, SVR)
│   └── Target là thứ tự thời gian → Time-Series Forecasting (ARIMA, LSTM)
│
└── Không → DESCRIPTIVE
    ├── Tìm nhóm tự nhiên → Clustering (K-Means, DBSCAN, Hierarchical)
    ├── Tìm co-occurrence → Association Rules (Apriori, FP-Growth)
    ├── Tìm điểm bất thường → Outlier Detection
    └── Tóm tắt dữ liệu → Summarization / Generalization
```

**Bảng mapping nhanh cho đề thi:**

| Task              | Type                   | Có nhãn? | Ví dụ ứng dụng                   |
| ----------------- | ---------------------- | -------- | -------------------------------- |
| Classification    | Predictive             | Có       | Spam detection, churn prediction |
| Regression        | Predictive             | Có       | Dự báo giá nhà                   |
| Clustering        | Descriptive            | Không    | Customer segmentation            |
| Association       | Descriptive            | Không    | Market basket analysis           |
| Outlier detection | Descriptive/Predictive | Tuỳ      | Fraud detection                  |
| Summarization     | Descriptive            | Không    | OLAP reporting                   |
| Time-series       | Predictive             | Có/Không | Stock price forecasting          |

> **Bẫy đề thi #3:** Outlier detection đôi khi là predictive nếu có nhãn (anomaly với ground truth). Đề thi hay hỏi "outlier detection thuộc loại nào?" — câu trả lời phụ thuộc vào **có nhãn hay không**, không phải cố định.

---

## 5. Major Challenges & Research Directions

### Scalability

**Vấn đề:** Thuật toán $O(n^2)$ hoạt động tốt với $n = 10^4$ nhưng thất bại với $n = 10^9$.

**Research direction:**

- Approximate algorithms (sampling, sketching)
- Distributed computing: MapReduce, Spark MLlib
- Incremental/online learning: cập nhật model khi có data mới, không retrain từ đầu
- Database-aware mining: tích hợp mining trực tiếp vào query engine

### High Dimensionality (Curse of Dimensionality)

**Vấn đề:** Khi số chiều $d$ tăng, không gian trở nên cực kỳ thưa thớt. Khoảng cách Euclidean mất ý nghĩa khi $d \to \infty$ (tất cả điểm trở nên "equally distant"):

$$\lim_{d \to \infty} \frac{d_{\max} - d_{\min}}{d_{\min}} \to 0$$

**Research direction:**

- Dimensionality reduction: PCA, t-SNE, UMAP, autoencoders
- Feature selection: filter/wrapper/embedded methods
- Subspace clustering: mine cluster trong subspace, không phải toàn bộ không gian

### Heterogeneous & Incomplete Data

**Vấn đề:** Dữ liệu thực tế missing values (MCAR/MAR/MNAR), mixed types (numerical + categorical + text), schema mismatch khi integrate nhiều nguồn.

**Research direction:**

- Imputation methods: mean/median, KNN imputation, MICE, deep learning imputation
- Schema matching & ontology alignment
- Robust algorithms tolerant to noise (ensemble methods, DBSCAN vs K-Means)

### Data Ownership & Privacy

**Vấn đề:** Mine trên dữ liệu nhạy cảm (y tế, tài chính) có thể vi phạm privacy dù output là pattern tổng hợp.

**Research direction:**

- **Differential Privacy:** thêm calibrated noise vào output, đảm bảo $\epsilon$-privacy:

$$P[\mathcal{M}(D) \in S] \leq e^\epsilon \cdot P[\mathcal{M}(D') \in S]$$

- Federated Learning: train model phân tán, không chia sẻ raw data
- k-Anonymity, l-diversity cho data publishing

### Non-Traditional Data Types

**Vấn đề:** Text, graph, image, XML không fit vào traditional feature vector representation.

**Research direction:**

- Graph mining: frequent subgraph mining (gSpan), Graph Neural Networks
- Deep feature learning: CNN cho image, BERT/Transformers cho text
- Knowledge graph embedding

### Streaming Data & Concept Drift

**Vấn đề:** Distribution $P(X, Y)$ thay đổi theo thời gian — model train trên data cũ trở nên lỗi thời.

**Research direction:**

- Drift detection: ADWIN, Page-Hinkley test
- Sliding window models: chỉ dùng dữ liệu gần nhất
- Ensemble với dynamic weighting (giảm trọng số model cũ)

---

## Checklist ôn thi Chương 1

```
□ Thuộc lòng 7 bước KDD theo đúng thứ tự
□ Phân biệt KDD (process) vs Data Mining (1 bước trong process)
□ Phân biệt OLTP vs OLAP theo 6 tiêu chí
□ Mapping: loại dữ liệu → method phù hợp (ít nhất 5 loại)
□ Descriptive vs Predictive: phân loại đúng 7 task types
□ Biết công thức support/confidence (preview cho Chương 6)
□ 5 challenges + 1 research direction cho mỗi challenge
□ Outlier detection: trả lời đúng khi đề hỏi descriptive hay predictive
```

---

**TL;DR**

KDD là pipeline 7 bước; Data Mining chỉ là bước thứ 5 — đây là bẫy đề thi số 1. OLTP xử lý giao dịch real-time trên schema normalized; OLAP phân tích lịch sử trên star/snowflake schema — không được nhầm. Mỗi loại dữ liệu có đặc trưng cấu trúc riêng buộc phải chọn method khác nhau: transactional → association rules, time-series → sequential/temporal methods, spatial → DBSCAN thay vì K-Means. Descriptive mining không cần nhãn (clustering, association, outlier, summarization); predictive mining cần target variable (classification, regression, forecasting). Năm thách thức lớn — scalability, high dimensionality, incomplete data, privacy, concept drift — mỗi cái đều mở ra một research direction riêng trong ML/database hiện đại.

# Chương 2: Getting to Know Your Data

---

## 1. Data Objects & Attribute Types

### Bối cảnh & Câu hỏi thúc đẩy

Trước khi chọn bất kỳ thuật toán nào, câu hỏi nền tảng là: _dữ liệu này "đo" cái gì, và phép đo đó có ý nghĩa gì về mặt toán học?_ Nhầm attribute type dẫn đến tính distance vô nghĩa (lấy mean của màu sắc?), normalization sai (z-score cho nominal?), hoặc model học pattern ảo.

Stanley Smith Stevens (1946) đề xuất **levels of measurement** — framework vẫn là nền tảng của sách Han đến nay.

### Taxonomy đầy đủ

```
Attribute Types
├── Categorical (Qualitative)
│   ├── Nominal      — chỉ phân loại, không có thứ tự
│   └── Binary       — nominal với 2 giá trị
│       ├── Symmetric    — 2 giá trị ngang nhau về tầm quan trọng
│       └── Asymmetric   — 1 giá trị quan trọng hơn (rare positive)
│   └── Ordinal      — có thứ tự, khoảng cách không đều
│
└── Numeric (Quantitative)
    ├── Interval     — có khoảng cách, không có zero tuyệt đối
    └── Ratio        — có khoảng cách + zero tuyệt đối, phép chia có nghĩa
```

### Chi tiết từng loại

**Nominal**

- Ví dụ: màu sắc {đỏ, xanh, vàng}, mã zip, nghề nghiệp
- Phép toán hợp lệ: $=, \neq$ (chỉ so sánh bằng/khác)
- Distance measure: matching coefficient, không dùng Euclidean
- _Không có mean, không có thứ tự, không có khoảng cách_

**Binary**

_Symmetric binary_: cả 2 state có tầm quan trọng ngang nhau.

- Ví dụ: giới tính {male, female}
- Distance: simple matching coefficient

$$d_{\text{SMC}} = \frac{f_{01} + f_{10}}{f_{00} + f_{01} + f_{10} + f_{11}}$$

_Asymmetric binary_: state positive (1) hiếm và quan trọng hơn negative (0).

- Ví dụ: kết quả xét nghiệm {positive, negative}, mua/không mua
- Distance: **Jaccard coefficient** (bỏ qua 0-0 matches vì chúng không informative)

$$d_J = \frac{f_{01} + f_{10}}{f_{01} + f_{10} + f_{11}}, \quad \text{similarity}_J = \frac{f_{11}}{f_{01} + f_{10} + f_{11}}$$

> **Bẫy đề thi #1:** Đề cho bảng contingency hỏi Jaccard — nhớ **bỏ $f_{00}$ ra khỏi mẫu số**. SMC giữ $f_{00}$; Jaccard bỏ $f_{00}$.

**Ordinal**

- Ví dụ: học lực {kém, trung bình, khá, giỏi, xuất sắc}, size áo {S, M, L, XL}
- Phép toán hợp lệ: $<, \leq, =, \geq, >$ nhưng không có phép trừ có nghĩa
- Xử lý khi tính distance: **rank transformation** — map về $[0, 1]$:

$$z_{if} = \frac{r_{if} - 1}{M_f - 1}$$

với $r_{if}$ là rank của object $i$ trên attribute $f$, $M_f$ là số giá trị của $f$.

**Interval vs. Ratio**

|                    | Interval                    | Ratio                                          |
| ------------------ | --------------------------- | ---------------------------------------------- |
| Zero tuyệt đối     | Không                       | Có                                             |
| Phép trừ có nghĩa  | Có                          | Có                                             |
| Phép chia có nghĩa | **Không**                   | Có                                             |
| Ví dụ              | Nhiệt độ °C, năm dương lịch | Chiều cao, cân nặng, thu nhập, nhiệt độ Kelvin |
| 20°C gấp đôi 10°C? | **Không**                   | 20kg gấp đôi 10kg: **Có**                      |

> **Bẫy đề thi #2:** "Nhiệt độ 0°C = không có nhiệt" — SAI (interval). "0 Kelvin = không có nhiệt" — ĐÚNG (ratio). Năm 2000 không "gấp đôi" năm 1000 — interval.

### Ảnh hưởng đến distance measure & normalization

```
Nominal    → Hamming distance, matching coefficient; KHÔNG normalize
Binary     → SMC hoặc Jaccard tùy symmetric/asymmetric
Ordinal    → Rank transform → rồi dùng numeric distance
Interval   → Euclidean/Manhattan SAU khi normalize (mean có nghĩa)
Ratio      → Euclidean/Manhattan; có thể dùng coefficient of variation
```

---

## 2. Basic Statistical Descriptions

### Central Tendency

**Mean** (trung bình số học):
$$\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i$$

Nhạy với outlier. Dùng khi distribution xấp xỉ symmetric, không có extreme values.

**Weighted mean:**
$$\bar{x}_w = \frac{\sum_{i=1}^{n} w_i x_i}{\sum_{i=1}^{n} w_i}$$

**Trimmed mean:** bỏ $p\%$ hai đầu trước khi tính mean — robust hơn với outlier.

**Median** (trung vị): giá trị giữa khi sắp xếp tăng dần. Robust với outlier. Dùng khi distribution skewed (thu nhập, giá nhà).

Với grouped data (frequency table):
$$\text{median} = L_1 + \frac{n/2 - (\sum f)_{\text{before}}}{f_{\text{median}}} \cdot \text{width}$$

**Mode** (yếu vị): giá trị xuất hiện nhiều nhất. Dùng cho nominal data; distribution có thể unimodal/bimodal/multimodal.

**Midrange:** $\frac{x_{\max} + x_{\min}}{2}$ — đơn giản nhưng cực kỳ nhạy với outlier.

**Quan hệ mean–median–mode theo skewness:**

```
Symmetric:     mean ≈ median ≈ mode
Right-skewed:  mode < median < mean   (đuôi phải kéo mean lên)
Left-skewed:   mean < median < mode   (đuôi trái kéo mean xuống)
```

### Dispersion

**Range:** $x_{\max} - x_{\min}$ — đơn giản, cực nhạy với outlier.

**Quartiles & IQR:**

- $Q_1$ = percentile thứ 25, $Q_3$ = percentile thứ 75
- $\text{IQR} = Q_3 - Q_1$

**Variance & Standard Deviation:**
$$\sigma^2 = \frac{1}{n}\sum_{i=1}^{n}(x_i - \bar{x})^2, \quad \sigma = \sqrt{\sigma^2}$$

_Sample variance_ (unbiased): chia $n-1$ thay vì $n$ (Bessel's correction).

### Boxplot & Outlier Detection — 1.5×IQR Rule

**Five-number summary:** $\{x_{\min},\ Q_1,\ \text{median},\ Q_3,\ x_{\max}\}$

**Outlier fences:**
$$\text{Lower fence} = Q_1 - 1.5 \times \text{IQR}$$
$$\text{Upper fence} = Q_3 + 1.5 \times \text{IQR}$$

Điểm nằm ngoài fence → **outlier** (vẽ bằng dấu `*` riêng biệt trên boxplot).

**Ví dụ tính tay:**

```
Dataset: 3, 7, 8, 5, 12, 14, 21, 13, 18

Sắp xếp: 3, 5, 7, 8, 12, 13, 14, 18, 21
n = 9

Median (Q2) = phần tử thứ 5 = 12
Q1 = median của {3,5,7,8} = (5+7)/2 = 6
Q3 = median của {13,14,18,21} = (14+18)/2 = 16

IQR = 16 - 6 = 10

Lower fence = 6 - 1.5×10 = 6 - 15 = -9
Upper fence = 16 + 1.5×10 = 16 + 15 = 31

Không có outlier (tất cả nằm trong [-9, 31])
```

**Cấu trúc boxplot:**

```
    |----[===|======]----| *
    |    |   |      |    |
   min   Q1  Q2     Q3  max  outlier(*)
         |<-- IQR -->|
```

Whisker kéo đến **giá trị thực xa nhất còn trong fence**, không phải đến fence.

### Histogram vs. Frequency Polygon vs. Scatter Plot

| Chart             | Dùng cho       | Ưu điểm                            | Khi nào chọn                    |
| ----------------- | -------------- | ---------------------------------- | ------------------------------- |
| Histogram         | 1 biến numeric | Thấy distribution shape            | So sánh với normal distribution |
| Frequency polygon | 1 biến numeric | So sánh nhiều distribution         | Overlay nhiều nhóm trên 1 chart |
| Scatter plot      | 2 biến numeric | Thấy correlation, cluster, outlier | Explore quan hệ giữa 2 biến     |

---

## 3. Data Visualization

### Quantile Plot

Plot giá trị $x_i$ theo $f_i$-quantile tương ứng, với:
$$f_i = \frac{i - 0.5}{n}$$

Dùng để thấy toàn bộ distribution của 1 biến mà không mất thông tin như histogram (không phụ thuộc bin size).

### Q-Q Plot (Quantile-Quantile Plot)

**Cơ chế:** Plot quantile của distribution A vs. quantile của distribution B (thường là normal distribution lý thuyết) tại cùng $f$ value.

**Đọc kết quả:**

```
Điểm nằm trên đường thẳng y=x → hai distribution giống nhau
Đường cong → distribution lệch so với reference
S-curve     → heavy tails (leptokurtic)
```

**Q-Q plot hữu dụng hơn histogram khi:**

- Muốn kiểm tra xem data có fit normal distribution không (tiền đề của nhiều parametric test)
- Histogram phụ thuộc vào bin size → có thể misleading; Q-Q plot không có vấn đề này
- So sánh shape của 2 distribution khác nhau về scale

**Ví dụ minh họa:**

```
Normal Q-Q Plot:
  Theoretical quantiles (z-scores)
  -2   -1    0    1    2
   |    |    |    |    |
   *                       ← điểm data
        *
             *
                  *
                       *   ← nếu thẳng hàng = normally distributed
```

### Scatter Plot Matrix

Với $d$ attributes → matrix $d \times d$ scatter plot. Diagonal thường là histogram của từng biến đơn lẻ. Cho phép inspect tất cả pairwise correlation trong 1 view.

---

## 4. Measuring Similarity & Dissimilarity

### Minkowski Distance ($L_p$ norm)

$$d(i,j) = \left(\sum_{f=1}^{n} |x_{if} - x_{jf}|^p\right)^{1/p}$$

Các trường hợp đặc biệt:

| $p$      | Tên                   | Công thức                      | Đặc trưng                         |
| -------- | --------------------- | ------------------------------ | --------------------------------- |
| 1        | Manhattan ($L_1$)     | $\sum\|x_{if} - x_{jf}\|$      | Robust với outlier, "city block"  |
| 2        | Euclidean ($L_2$)     | $\sqrt{\sum(x_{if}-x_{jf})^2}$ | Phổ biến nhất, nhạy với outlier   |
| $\infty$ | Supremum ($L_\infty$) | $\max_f\|x_{if}-x_{jf}\|$      | Chỉ quan tâm chiều khác nhau nhất |

**Ví dụ tính tay** — Điểm $A = (1, 2)$, $B = (4, 6)$:

$$d_1(A,B) = |1-4| + |2-6| = 3 + 4 = 7$$
$$d_2(A,B) = \sqrt{(1-4)^2 + (2-6)^2} = \sqrt{9+16} = \sqrt{25} = 5$$
$$d_\infty(A,B) = \max(3, 4) = 4$$

> **Bẫy đề thi #3:** $d_\infty \leq d_2 \leq d_1$ luôn đúng (với cùng 2 điểm). Đề có thể hỏi so sánh 3 giá trị này — nhớ bất đẳng thức trên.

### Cosine Similarity vs. Euclidean Distance

$$\cos(A,B) = \frac{A \cdot B}{\|A\|\|B\|} = \frac{\sum_f a_f b_f}{\sqrt{\sum_f a_f^2}\sqrt{\sum_f b_f^2}}$$

**Framework quyết định:**

```
Magnitude (độ lớn vector) quan trọng?
├── Có → dùng Euclidean distance
│        (so sánh điểm trong không gian vật lý,
│         feature vector có scale ý nghĩa)
│
└── Không → dùng Cosine similarity
             (document vectors: "AI" xuất hiện 10 lần
              vs 5 lần không quan trọng bằng tỷ lệ;
              text mining, recommendation systems)
```

**Ví dụ minh họa:**

```
Doc1 = [3, 0, 2]   (TF vector)
Doc2 = [6, 0, 4]   (Doc1 nhân đôi)

Euclidean: d(Doc1,Doc2) = √(9+0+4) ≠ 0 → "khác nhau"
Cosine:    cos = 1.0 → "hoàn toàn giống nhau"
```

Cosine đúng trong trường hợp này: Doc2 chỉ là phiên bản dài hơn của Doc1.

### Jaccard Coefficient (nhắc lại từ Phần 1 với ví dụ số)

Cho 2 bệnh nhân với test kết quả (1=positive, 0=negative):

```
Attribute:  A  B  C  D  E  F  G  H  I  J
Patient X:  1  0  0  1  0  0  1  0  0  0
Patient Y:  0  0  1  1  0  1  1  0  0  0
```

```
f11 = 2  (cả hai đều 1: D, G)
f10 = 1  (X=1, Y=0: A)
f01 = 2  (X=0, Y=1: C, F)
f00 = 5  (cả hai đều 0: B,E,H,I,J)

Jaccard similarity = f11/(f01+f10+f11) = 2/(2+1+2) = 2/5 = 0.4
Jaccard distance   = 1 - 0.4 = 0.6
```

---

## 5. Data Preprocessing Pipeline

### 5.1 Data Cleaning

#### Missing Values

**Chiến lược theo tình huống:**

```
Missing value handling
├── Xóa tuple có missing     → chỉ khi % missing nhỏ (<5%) và MCAR
├── Fill bằng giá trị toàn cục (e.g., "Unknown")
│                            → cho nominal, khi missing có ý nghĩa
├── Fill bằng mean/median    → numeric, nhanh nhưng giảm variance
├── Fill bằng mode           → categorical
├── Fill bằng mean/mode của cùng class
│                            → tốt hơn global mean khi có class info
└── Dùng model dự đoán       → Bayesian, regression, KNN imputation
    (most probable value)      tốt nhất nhưng tốn compute
```

> **Bẫy đề thi #4:** Đề hỏi "phương pháp tốt nhất cho missing values?" — không có câu trả lời tuyệt đối; phụ thuộc vào: tỷ lệ missing, loại attribute, và mechanism (MCAR/MAR/MNAR). Nhưng **most probable value** (Bayesian/regression) thường được sách Han đánh giá là "sophisticated" nhất.

#### Noise Handling

**Binning (smoothing by bins):**

```
Data: 4, 8, 9, 15, 21, 21, 24, 25, 26, 28, 29, 34
Bin size = 3

Bin 1: [4, 8, 9]    → mean=7   → [7, 7, 7]      (smooth by mean)
                    → [4, 4, 9] hoặc [4, 9, 9]   (smooth by boundary)
Bin 2: [15, 21, 21] → mean=19  → [19, 19, 19]
...
```

**Regression:** fit linear/polynomial regression, dùng fitted values thay cho noisy raw data.

**Clustering:** xác định cluster rồi flag điểm nằm ngoài cluster là outlier/noise.

### 5.2 Data Integration

**Schema matching:** map attributes từ nhiều nguồn về cùng semantic

- Ví dụ: `cust_id` ↔ `customer_number` ↔ `clientID` → cùng là định danh khách hàng

**Entity resolution (record linkage):** xác định các record khác nhau đề cập cùng 1 thực thể thế giới thực.

**Correlation analysis:**

_Chi-square test_ ($\chi^2$) cho nominal attributes:

$$\chi^2 = \sum_{i,j} \frac{(O_{ij} - E_{ij})^2}{E_{ij}}, \quad E_{ij} = \frac{\text{row}_i \times \text{col}_j}{n}$$

Nếu $\chi^2$ lớn (> giá trị critical) → 2 attributes **không independent** → có thể gây redundancy.

_Covariance & Correlation_ cho numeric attributes:

$$\text{Cov}(A,B) = \frac{\sum_{i=1}^{n}(a_i - \bar{a})(b_i - \bar{b})}{n}$$

$$r_{A,B} = \frac{\text{Cov}(A,B)}{\sigma_A \sigma_B} \in [-1, 1]$$

### 5.3 Data Reduction

#### Dimensionality Reduction: PCA

**Cơ chế:** tìm $k$ orthogonal directions (principal components) giải thích maximum variance trong data.

```
Input: n×d matrix (n samples, d features)
Step 1: Standardize data (mean=0, std=1)
Step 2: Tính covariance matrix Σ (d×d)
Step 3: Eigen decomposition: Σ = VΛV^T
Step 4: Chọn top-k eigenvectors (largest eigenvalues)
Step 5: Project data: X_reduced = X × V_k  →  n×k matrix
```

Giữ lại variance:
$$\text{Explained variance ratio} = \frac{\sum_{i=1}^{k}\lambda_i}{\sum_{i=1}^{d}\lambda_i}$$

#### Numerosity Reduction

| Method     | Cơ chế                      | Dùng khi                 |
| ---------- | --------------------------- | ------------------------ |
| Regression | Fit model, lưu coefficients | Data có tuyến tính rõ    |
| Histogram  | Lưu bin boundaries + count  | Distribution đơn giản    |
| Clustering | Lưu cluster centroids       | Data có cấu trúc cluster |
| Sampling   | Lấy subset ngẫu nhiên       | Volume quá lớn           |

**Sampling strategies:**

- Simple random without replacement (SRSWOR)
- Simple random with replacement (SRSWR)
- Stratified sampling: đảm bảo tỷ lệ từng class → quan trọng khi imbalanced

### 5.4 Data Transformation: Normalization

> **Đây là phần tính tay nhiều nhất trong đề thi.**

**Min-Max Normalization:**
$$x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}} \times (\text{new\_max} - \text{new\_min}) + \text{new\_min}$$

Thường map về $[0, 1]$: $x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$

**Z-Score Normalization (Standardization):**
$$x' = \frac{x - \bar{x}}{\sigma}$$

**Decimal Scaling:**
$$x' = \frac{x}{10^j}, \quad j = \lceil\log_{10}(\max|x|)\rceil$$

**Ví dụ tính tay đầy đủ:**

```
Dataset: 10, 20, 30, 40, 50
mean = 30, std = √200 ≈ 14.14
min = 10, max = 50

Normalize x = 20:

Min-Max → (20-10)/(50-10) = 10/40 = 0.25

Z-score → (20-30)/14.14 = -10/14.14 ≈ -0.707

Decimal scaling: max|x|=50, j=2 → 20/100 = 0.20
```

**Khi nào dùng cái nào:**

```
Min-Max:
  ✓ Biết rõ min/max của domain (e.g., age 0–120, score 0–100)
  ✓ Thuật toán cần input trong [0,1] (neural network, KNN với Euclidean)
  ✗ Nhạy với outlier (outlier co ép toàn bộ data vào dải hẹp)

Z-score:
  ✓ Không biết exact bounds
  ✓ Data có outlier đáng kể
  ✓ Thuật toán giả định Gaussian (SVM, PCA, linear regression)
  ✓ Dùng khi so sánh giữa các features có unit khác nhau

Decimal scaling:
  ✓ Đơn giản, nhanh
  ✓ Khi magnitude khác nhau nhiều
  ✗ Không center về 0
```

> **Bẫy đề thi #5:** Đề cho outlier rõ ràng (e.g., một giá trị = 10000 trong khi các giá trị khác là 1–100) rồi hỏi "nên dùng normalization nào?" → Chọn **z-score** vì min-max sẽ bị outlier làm hỏng scale.

### 5.5 Discretization

**Equal-width binning:** chia range đều nhau. Đơn giản nhưng nhạy với skew.

**Equal-frequency binning:** mỗi bin có số điểm bằng nhau. Tốt hơn cho skewed data.

**Entropy-based discretization:** chọn split point sao cho entropy giảm tối đa — supervised, dùng class label. Phổ biến trong decision tree (ID3, C4.5).

**Concept hierarchy:** map low-level values lên high-level category:

```
{20, 25, 30} → "Young"
{31, 45, 50} → "Middle-aged"
```

---

## Checklist ôn thi Chương 2

```
□ Phân biệt 5 attribute types + phép toán hợp lệ cho mỗi loại
□ Tính Jaccard (nhớ bỏ f00 khỏi mẫu số)
□ Tính tay Q1, Q3, IQR, xác định outlier bằng 1.5×IQR rule
□ Vẽ được boxplot từ five-number summary
□ Tính Euclidean, Manhattan, Supremum cho vector 2–3 chiều
□ Tính min-max, z-score, decimal scaling (ví dụ số cụ thể)
□ Biết khi nào dùng cosine similarity thay Euclidean
□ Biết khi nào dùng z-score thay min-max (có outlier, không biết bounds)
□ Hiểu PCA mechanism ở mức conceptual (không cần tính eigenvalue tay)
□ Phân biệt MCAR/MAR → chiến lược imputation phù hợp
```

---

**TL;DR**

Nhận diện đúng attribute type quyết định toàn bộ pipeline: nominal không có mean/distance, binary asymmetric dùng Jaccard (bỏ $f_{00}$), ordinal cần rank transform trước khi tính distance, interval không có zero tuyệt đối (không chia được). Boxplot dùng IQR×1.5 để flag outlier — tính tay Q1/Q3/IQR là bài tập đề thi bắt buộc. Euclidean dùng khi magnitude quan trọng; Cosine dùng cho text/high-dimensional khi chỉ hướng vector mới có nghĩa. Z-score robust hơn min-max khi có outlier hoặc không biết bounds — đây là bẫy phân biệt phổ biến nhất của chương. PCA giảm chiều bằng cách giữ lại eigenvectors giải thích maximum variance.

# Chương 3: Data Warehousing and Online Analytical Processing

---

## 1. Data Warehouse vs. OLTP Database

### Bối cảnh lịch sử & Câu hỏi thúc đẩy

Cuối thập niên 1980, các công ty lớn đối mặt với nghịch lý: họ có **nhiều dữ liệu hơn bao giờ hết** nhưng lại **ít khả năng ra quyết định hơn**. Hệ thống OLTP (Order Management, POS, ERP) được tối ưu cho throughput giao dịch — INSERT/UPDATE nhanh, schema normalized, index cho lookup đơn lẻ. Nhưng khi analyst muốn hỏi _"Doanh thu theo region, theo quý, theo product category là bao nhiêu trong 3 năm qua?"_ — query đó join hàng chục bảng, scan hàng triệu row, và có thể chạy hàng giờ, làm tê liệt hệ thống production.

**Bill Inmon** — "Father of Data Warehouse" — năm 1990 đưa ra định nghĩa kinh điển trong cuốn _Building the Data Warehouse_: một data warehouse là tập hợp dữ liệu **subject-oriented, integrated, time-variant, non-volatile** phục vụ quản lý ra quyết định.

**Ralph Kimball** (1996, _The Data Warehouse Toolkit_) đưa ra cách tiếp cận thực dụng hơn — **dimensional modeling** với star schema — tập trung vào business process cụ thể thay vì enterprise-wide model.

Hai trường phái này tạo ra cuộc tranh luận kéo dài 30 năm trong ngành, và cả hai vẫn còn ảnh hưởng đến kiến trúc lakehouse hiện đại.

### Tại sao không thể chạy analytical query trực tiếp trên OLTP?

```
OLTP được tối ưu cho:              Analytical query cần:
─────────────────────────────────────────────────────────
Row-oriented storage               Column scan toàn bộ bảng
Normalized schema (3NF)            Denormalized, pre-joined
Index trên primary key             Index trên dimension attributes
Short transactions (ms)            Long-running scans (phút/giờ)
High concurrency writes            Read-heavy, low concurrency
Current state only                 Historical trend over years
```

Chạy analytical query trên OLTP gây ra:

- **Lock contention:** query dài giữ lock, block giao dịch production
- **I/O explosion:** full table scan trên bảng hàng triệu row normalized
- **Schema mismatch:** normalized schema buộc nhiều join phức tạp

### Bốn đặc trưng của Data Warehouse (theo Inmon)

**Subject-oriented:** tổ chức theo chủ đề nghiệp vụ (Sales, Customer, Inventory) thay vì theo ứng dụng (Order System, Billing System). Mọi dữ liệu liên quan đến "Customer" được tích hợp về một nơi, bất kể từ nguồn nào.

**Integrated:** dữ liệu từ nhiều nguồn dị biệt được chuẩn hóa về định dạng, đơn vị, encoding thống nhất.

```
Source A: Gender = "M"/"F"
Source B: Gender = 0/1
Source C: Gender = "Male"/"Female"
DW:       Gender = "M"/"F"  ← unified encoding
```

**Time-variant:** mỗi record có timestamp, DW lưu lịch sử thay đổi theo thời gian. Key trong DW thường bao gồm time element. OLTP chỉ lưu current state; DW lưu snapshot qua các thời điểm.

**Non-volatile:** một khi đã load vào DW, data không bị xóa hay update bởi transaction thường ngày. Chỉ có hai thao tác: **initial load** và **access** (read). Điều này đảm bảo consistency cho analytical query.

### Bảng so sánh đầy đủ OLTP vs. DW

| Tiêu chí         | OLTP                   | Data Warehouse                |
| ---------------- | ---------------------- | ----------------------------- |
| Mục đích         | Xử lý giao dịch        | Hỗ trợ ra quyết định          |
| Orientation      | Application            | Subject                       |
| Data             | Current, detailed      | Historical, summarized        |
| Schema           | Normalized (3NF)       | Denormalized (star/snowflake) |
| Operations       | INSERT/UPDATE/DELETE   | SELECT, aggregation           |
| Query complexity | Simple, indexed lookup | Complex, multi-table join     |
| Response time    | Milliseconds           | Seconds to minutes            |
| Concurrency      | Thousands of users     | Hundreds of analysts          |
| Data size        | GB                     | TB to PB                      |
| Update frequency | Real-time              | Periodic batch (ETL)          |

---

## 2. Data Cube & Multidimensional Model

### Bối cảnh & Trực giác

Khi business analyst nghĩ về doanh thu, họ không nghĩ theo row/column của RDBMS — họ nghĩ theo **chiều**: _"Doanh thu của sản phẩm X, tại region Y, trong tháng Z là bao nhiêu?"_ Multidimensional model ánh xạ trực tiếp tư duy này vào cấu trúc dữ liệu.

### Star Schema — Building Block

```
                    ┌─────────────────┐
                    │  DimTime        │
                    │─────────────────│
                    │ time_key (PK)   │
                    │ day             │
                    │ month           │
                    │ quarter         │
                    │ year            │
                    └────────┬────────┘
                             │
┌──────────────┐    ┌────────▼────────┐    ┌──────────────────┐
│  DimProduct  │    │   FactSales     │    │   DimLocation    │
│──────────────│    │─────────────────│    │──────────────────│
│ prod_key(PK) ├───►│ time_key   (FK) │◄───┤ loc_key    (PK)  │
│ product_name │    │ prod_key   (FK) │    │ city             │
│ category     │    │ loc_key    (FK) │    │ state            │
│ brand        │    │ cust_key   (FK) │    │ country          │
│ price        │    │─────────────────│    └──────────────────┘
└──────────────┘    │ units_sold      │
                    │ revenue         │    ┌──────────────────┐
                    │ profit          │◄───┤  DimCustomer     │
                    └─────────────────┘    │──────────────────│
                                           │ cust_key   (PK)  │
                                           │ name             │
                                           │ segment          │
                                           └──────────────────┘
```

**Fact table:** chứa các **measures** (số liệu định lượng: revenue, units_sold, profit) và **foreign keys** đến các dimension tables. Thường rất lớn (hàng trăm triệu đến tỷ rows).

**Dimension table:** chứa **descriptive attributes** mô tả các chiều phân tích. Nhỏ hơn nhiều so với fact table, nhưng là cơ sở để filter, group, drill.

### Snowflake Schema

Dimension tables được **normalize thêm** — tách thành nhiều bảng liên kết theo hierarchy.

```
Star schema (DimProduct):          Snowflake schema (DimProduct):
──────────────────────────         ──────────────────────────────
prod_key                           prod_key
product_name                       product_name
category         ──normalize──►    category_key (FK) ──► DimCategory
brand                              brand_key    (FK) ──► DimBrand
```

**Trade-off Star vs. Snowflake:**

|                   | Star Schema         | Snowflake Schema      |
| ----------------- | ------------------- | --------------------- |
| Query performance | Nhanh hơn (ít join) | Chậm hơn (nhiều join) |
| Storage           | Redundancy cao hơn  | Tiết kiệm storage     |
| Maintenance       | Dễ hơn              | Phức tạp hơn          |
| Preferred by      | Kimball, MOLAP      | Inmon, ROLAP          |

**Galaxy Schema (Fact Constellation):** nhiều fact tables chia sẻ chung dimension tables. Dùng cho doanh nghiệp lớn có nhiều business process cần tích hợp.

```
FactSales ──────► DimTime ◄────── FactInventory
FactSales ──────► DimProduct ◄─── FactInventory
FactSales ──────► DimLocation
```

### Concept Hierarchies

Hierarchy định nghĩa các **level of abstraction** trên một dimension, cho phép roll-up/drill-down:

```
Time:     second → minute → hour → day → week → month → quarter → year
Location: street → city → state/province → country → continent
Product:  SKU → sub-category → category → department
Customer: individual → household → zip code → city → region
```

Hierarchy có thể:

- **Total order** (linear): mọi level có thứ bậc rõ (time)
- **Partial order** (lattice): có nhánh song song (product: có thể theo brand hoặc category)

### OLAP Operations — Chi tiết với ví dụ

**Data cube 3D ví dụ:**

```
Dimensions: Product (TV, Phone, Laptop)
            Location (HN, HCM, DN)
            Time (Q1, Q2, Q3, Q4)
Measure: Revenue (triệu VND)

Cell (TV, HCM, Q1) = 150
Cell (Phone, HN, Q2) = 200
...
```

**Roll-up:** leo lên hierarchy, tăng granularity, giảm detail

```
Roll-up Time: Q1,Q2,Q3,Q4 → Year
Before: (TV, HCM, Q1)=150, (TV, HCM, Q2)=180, (TV, HCM, Q3)=160, (TV, HCM, Q4)=210
After:  (TV, HCM, Year) = 150+180+160+210 = 700

Roll-up Location: City → Country
(TV, HN, Q1)=100, (TV, HCM, Q1)=150, (TV, DN, Q1)=80
→ (TV, Vietnam, Q1) = 100+150+80 = 330
```

**Drill-down:** xuống hierarchy, giảm granularity, tăng detail

```
Drill-down Time: Year → Quarter
(TV, HCM, 2023) = 700
→ (TV, HCM, Q1)=150, (TV, HCM, Q2)=180, (TV, HCM, Q3)=160, (TV, HCM, Q4)=210
```

**Slice:** cố định **1 dimension** tại 1 giá trị cụ thể → cube giảm 1 chiều

```
Slice: Location = "HCM"
Cube 3D (Product × Location × Time)
→ Matrix 2D (Product × Time) chỉ cho HCM
```

**Dice:** cố định **nhiều dimensions** trong range → sub-cube

```
Dice: Product ∈ {TV, Phone}
      Location ∈ {HN, HCM}
      Time ∈ {Q1, Q2}
→ Sub-cube 2×2×2 = 8 cells
```

**Pivot (Rotate):** xoay trục để thay đổi góc nhìn — không thay đổi data, chỉ thay đổi presentation

```
Before pivot:          After pivot (swap Product↔Location):
         Q1  Q2              HN    HCM   DN
TV/HN   100 120         TV  [100   150   80 ]
TV/HCM  150 180         ...
Phone/HN 90 110
```

> **Bẫy đề thi #1:** Slice vs. Dice — **Slice** cố định 1 dimension tại 1 giá trị đơn → giảm số chiều. **Dice** cố định nhiều dimensions nhưng mỗi dimension có thể có nhiều giá trị → vẫn là sub-cube cùng số chiều. Đề hay cho ví dụ và hỏi operation tên gì.

---

## 3. Data Cube Computation — Iceberg Cube

### Bối cảnh: Vấn đề của Full Cube

Với $n$ dimensions, mỗi dimension có $|D_i|$ giá trị, full cube gồm:

$$\text{Total cells} = \prod_{i=1}^{n}(|D_i| + 1)$$

Cộng $+1$ vì mỗi dimension có thêm giá trị `ALL` (aggregate toàn bộ).

**Ví dụ con số thực tế:**

```
Dimensions: 10
Cardinality mỗi dimension: 100 values

Số cuboids = 2^10 = 1024 cuboids
Tổng cells trong full cube = 101^10 ≈ 1.1 × 10^20

Với 8 bytes/cell → ~880 exabytes
→ KHÔNG THỂ materialized full cube
```

**Lattice of cuboids:** với $n$ dimensions, có $2^n$ cuboids (bao gồm apex `ALL,ALL,...,ALL` và base với tất cả dimensions).

```
n=3 (Time, Location, Product):

            (ALL, ALL, ALL)          ← apex (0-D cuboid)
           /       |        \
    (T,ALL,ALL) (ALL,L,ALL) (ALL,ALL,P)  ← 1-D cuboids
       /  \      /   \      /   \
   (T,L,ALL)(T,ALL,P)(ALL,L,P)          ← 2-D cuboids
          \      |      /
           (T, L, P)                 ← base cuboid (3-D)
```

### Iceberg Cube

**Observation:** trong thực tế, phần lớn cells có measure value rất nhỏ (giao dịch thưa thớt). Chỉ một tỷ lệ nhỏ cells vượt qua ngưỡng "thú vị".

**Iceberg condition:** chỉ tính toán và lưu các cells thỏa mãn:

$$\text{measure}(cell) \geq \text{min\_support}$$

Tương tự tảng băng trôi — phần lớn nằm dưới ngưỡng (không cần thiết), chỉ phần nổi mới quan trọng.

```sql
-- Iceberg cube query (SQL)
SELECT time, location, product, SUM(revenue)
FROM FactSales
CUBE BY time, location, product
HAVING SUM(revenue) >= 1000  -- iceberg condition
```

**Tại sao hiệu quả?** Tính chất **anti-monotone**: nếu một cell không thỏa min_support, thì mọi cell con của nó (finer granularity) cũng không thỏa. Điều này cho phép **pruning** toàn bộ subtree — tương tự Apriori principle.

```
Nếu (TV, ALL, ALL) < min_support
→ Không cần tính (TV, HCM, ALL), (TV, ALL, Q1), (TV, HCM, Q1)
→ Prune toàn bộ subtree
```

### BUC Algorithm (Bottom-Up Computation)

```
BUC(cuboid, partitioned_data):
    for each dimension d not in cuboid:
        for each value v of d:
            compute aggregate for (cuboid + d=v)
            if aggregate >= min_support:
                output cell (cuboid + d=v)
                BUC(cuboid + {d}, data where d=v)
            // else: prune — anti-monotone
```

**Đặc điểm:** duyệt từ **coarser** (ít dimensions) xuống **finer** (nhiều dimensions). Prune sớm khi aggregate không đủ threshold. Hiệu quả nhất khi data sparse (nhiều 0) và min_support cao.

### MultiWay Array Aggregation

Approach khác: dùng multidimensional array trong bộ nhớ, tính toán **bottom-up từ base cuboid** theo từng chunk.

```
Ý tưởng: chia data cube thành chunks nhỏ vừa RAM
Với mỗi chunk: tính partial aggregates
Merge các partial aggregates để ra kết quả cuối

Ưu điểm: tái sử dụng kết quả tính toán trung gian
Phù hợp: dense cube, dimensions có cardinality thấp
```

**So sánh BUC vs. MultiWay:**

|           | BUC                    | MultiWay Array          |
| --------- | ---------------------- | ----------------------- |
| Approach  | Top-down với pruning   | Bottom-up array scan    |
| Best case | Sparse data            | Dense data              |
| Pruning   | Dùng iceberg condition | Không prune             |
| Memory    | Thấp hơn               | Cần array fit in memory |

---

## 4. OLAP Server Architectures

### ROLAP — Relational OLAP

**Cơ chế:** lưu data warehouse trong **RDBMS** thông thường (star/snowflake schema). OLAP queries được translate thành SQL với GROUP BY, ROLLUP, CUBE.

```
Analyst query: "Revenue by Product, Quarter"
→ SQL translation:
   SELECT product, quarter, SUM(revenue)
   FROM FactSales f JOIN DimTime t ON f.time_key=t.time_key
                    JOIN DimProduct p ON f.prod_key=p.prod_key
   GROUP BY ROLLUP(product, quarter)
```

**Trade-offs:**

| Ưu điểm                          | Nhược điểm                            |
| -------------------------------- | ------------------------------------- |
| Scale tốt với large data         | Query chậm hơn MOLAP                  |
| Data luôn fresh                  | SQL translation phức tạp              |
| Tận dụng mature RDBMS technology | Không tối ưu cho multidimensional ops |
| Không giới hạn số dimensions     |                                       |

### MOLAP — Multidimensional OLAP

**Cơ chế:** lưu data trong **proprietary multidimensional array** (sparse array, compressed). Query engine trực tiếp trên array structure.

```
Cube stored as:
  [TV][HCM][Q1] = 150
  [TV][HCM][Q2] = 180
  [Phone][HN][Q1] = 90
  ...
  (sparse representation: chỉ lưu non-zero cells)
```

**Trade-offs:**

| Ưu điểm                           | Nhược điểm                                 |
| --------------------------------- | ------------------------------------------ |
| Query cực nhanh                   | Scalability giới hạn (cube size explosion) |
| Tối ưu cho drill-down/roll-up     | Data stale (cần rebuild cube)              |
| Pre-computation tất cả aggregates | Storage tốn kém cho dense cube             |

### HOLAP — Hybrid OLAP

**Cơ chế:** kết hợp cả hai — **detailed data** trong RDBMS (ROLAP), **aggregates/summary** trong multidimensional store (MOLAP).

```
HOLAP layering:
  Multidimensional store: pre-computed aggregates (fast access)
          ↑ drill-up
  Relational store: detailed transaction data (fresh, scalable)
          ↓ drill-down
```

### Decision Framework

```
Data volume rất lớn (TB+), freshness quan trọng → ROLAP
Query performance tối đa, data không quá lớn  → MOLAP
Balance giữa performance và scale             → HOLAP
```

---

## 5. Data Warehouse Design & ETL

### Top-Down (Inmon) vs. Bottom-Up (Kimball)

```
Inmon — Enterprise Data Warehouse (EDW) first:

  Multiple Source Systems
         ↓ ETL
  ┌─────────────────────┐
  │  Enterprise DW      │  ← normalized, 3NF, subject-oriented
  │  (single source      │     built first, takes years
  │   of truth)         │
  └─────────────────────┘
         ↓ ETL
  ┌──────┐ ┌──────┐ ┌──────┐
  │Sales │ │HR    │ │Finance  ← department-specific data marts
  │Mart  │ │Mart  │ │Mart  │     derived from EDW
  └──────┘ └──────┘ └──────┘

Kimball — Data Mart first (Conformed Dimensions):

  Source Systems
       ↓ ETL
  ┌──────┐ ┌──────┐ ┌──────┐
  │Sales │ │HR    │ │Finance  ← build marts first, faster delivery
  │Mart  │ │Mart  │ │Mart  │
  └──────┘ └──────┘ └──────┘
       ↓ integrate via conformed dimensions
  ┌─────────────────────┐
  │  Virtual DW         │  ← emerges bottom-up over time
  │  (fact constellation)│
  └─────────────────────┘
```

**Conformed dimensions** (Kimball): dimension tables được reuse across multiple data marts với _same definition_ — ví dụ DimTime giống hệt nhau trong Sales Mart và Inventory Mart, cho phép drill-across queries.

### ETL Pipeline

```
EXTRACT:
  ├── Full extraction: copy toàn bộ từ source (lần đầu)
  ├── Incremental: chỉ lấy data thay đổi từ lần ETL trước
  │   ├── Timestamp-based: WHERE updated_at > last_etl_run
  │   ├── CDC (Change Data Capture): read database log
  │   └── Diff-based: so sánh snapshot
  └── Real-time streaming: Kafka, Debezium

TRANSFORM:
  ├── Data cleaning (missing, inconsistency)
  ├── Schema mapping & type conversion
  ├── Business rule application
  │   (e.g., revenue = units × price × (1-discount))
  ├── Surrogate key generation
  │   (replace natural key với integer PK cho DW)
  ├── Slowly Changing Dimension (SCD) handling
  └── Aggregation / pre-computation

LOAD:
  ├── Initial load: bulk insert toàn bộ
  ├── Incremental load: INSERT new + UPDATE changed
  └── Full refresh: truncate + reload (cho nhỏ)
```

**Slowly Changing Dimension (SCD)** — quan trọng trong thiết kế DW:

```
Type 1 — Overwrite: không lưu lịch sử
  Customer địa chỉ: HN → HCM
  DimCustomer: update address = "HCM" trực tiếp
  ✗ Mất lịch sử

Type 2 — Add new row: lưu toàn bộ lịch sử
  Add new row với address="HCM", effective_date, current_flag
  Old row: current_flag = FALSE
  ✓ Full history, nhưng dimension table lớn lên

Type 3 — Add column: lưu previous value
  Add column "previous_address"
  ✓ Đơn giản, chỉ lưu 1 lịch sử trước
```

### Kiến trúc hiện đại: Lakehouse

```
Traditional Architecture:        Lakehouse Architecture:
─────────────────────────        ─────────────────────────
Data Lake (raw, cheap)           Data Lake (raw files: Parquet/ORC)
    ↓ ETL                             ↓ metadata layer
Data Warehouse (structured)      ┌─────────────────────┐
    ↓ serve                      │ Delta Lake /         │
BI Tools / Analytics             │ Apache Iceberg /     │
                                 │ Apache Hudi          │
                                 └─────────────────────┘
                                 ACID transactions trên data lake
                                 Schema enforcement + evolution
                                 Time travel (version history)
                                      ↓ unified serve
                                 BI + ML + Ad-hoc query
```

**Kế thừa từ DW truyền thống:**

- **ACID transactions:** Delta Lake/Iceberg mang ACID guarantees (vốn là đặc quyền của RDBMS) vào object storage
- **Schema enforcement:** prevent garbage data — inherited từ DW integration discipline
- **Time travel:** tương đương time-variant property của Inmon — có thể query data tại bất kỳ thời điểm nào trong quá khứ
- **Partition pruning:** tương đương dimension-based filtering trong star schema
- **Slowly Changing Dimension:** vẫn là design pattern quan trọng trong lakehouse

---

## Bài tập thiết kế Star Schema — Ví dụ đề thi

**Đề bài:** _Một chuỗi siêu thị muốn phân tích doanh số theo thời gian, sản phẩm, cửa hàng, và khách hàng. Hãy thiết kế star schema._

**Bước 1 — Xác định Business Process & Grain:**

- Business process: bán lẻ tại điểm bán
- Grain (độ chi tiết nhỏ nhất): 1 dòng = 1 line item trong 1 giao dịch

**Bước 2 — Xác định Dimensions:**

```
DimTime:      time_key, date, day_of_week, month, quarter, year, is_holiday
DimProduct:   prod_key, product_name, SKU, category, sub_category, brand, unit_price
DimStore:     store_key, store_name, city, district, province, region, store_type
DimCustomer:  cust_key, cust_name, segment, age_group, loyalty_tier
DimPromotion: promo_key, promo_name, promo_type, discount_rate
```

**Bước 3 — Xác định Fact Table & Measures:**

```
FactSales:
  time_key     (FK → DimTime)
  prod_key     (FK → DimProduct)
  store_key    (FK → DimStore)
  cust_key     (FK → DimCustomer)
  promo_key    (FK → DimPromotion)
  ─────────────────────────────── measures:
  quantity_sold     (additive)
  unit_price        (semi-additive — không SUM qua product)
  revenue           (additive: quantity × price × discount)
  cost              (additive)
  profit            (additive)
  discount_amount   (additive)
```

**Bước 4 — Thực hiện OLAP operations trên schema này:**

```
Q: Tổng revenue theo province và quarter?
→ Roll-up Location: city → province
→ Roll-up Time: month → quarter
SQL:
  SELECT province, quarter, SUM(revenue)
  FROM FactSales f
  JOIN DimStore s ON f.store_key=s.store_key
  JOIN DimTime t ON f.time_key=t.time_key
  GROUP BY ROLLUP(province, quarter)

Q: Chỉ xem dữ liệu của category = "Electronics"?
→ Slice: DimProduct.category = "Electronics"

Q: So sánh Q1 vs Q2, Electronics vs FMCG?
→ Dice: quarter ∈ {Q1,Q2}, category ∈ {Electronics, FMCG}
```

> **Bẫy đề thi #2:** Đề cho business case và yêu cầu "vẽ star schema" — bước hay bị bỏ sót là **xác định grain** trước khi xác định measures. Grain sai → measures sai. Ví dụ nếu grain là "transaction level" thì unit_price là fact; nếu grain là "daily summary" thì unit_price không có nghĩa để SUM.

> **Bẫy đề thi #3:** Phân biệt **additive, semi-additive, non-additive measures**:
>
> - Additive: có thể SUM theo mọi dimension (revenue, quantity)
> - Semi-additive: SUM theo một số dimension nhưng không phải tất cả (account balance — không SUM theo time)
> - Non-additive: không SUM được (ratio, percentage, unit price)

---

## Checklist ôn thi Chương 3

```
□ Thuộc 4 đặc trưng DW của Inmon (subject/integrated/time-variant/non-volatile)
□ Vẽ star schema từ business requirement: fact + dimension + measures
□ Phân biệt star vs. snowflake schema (khi nào dùng cái nào)
□ Thực hiện đúng 5 OLAP operations: roll-up/drill-down/slice/dice/pivot
□ Biết slice ≠ dice (1 dim fixed vs multiple dims filtered)
□ Tính số cuboids: 2^n với n dimensions
□ Iceberg cube: anti-monotone property → pruning mechanism
□ ROLAP vs MOLAP vs HOLAP: trade-off query speed/storage/freshness
□ ETL: Extract (full/incremental/CDC) → Transform → Load
□ SCD Type 1/2/3: biết khi nào dùng loại nào
□ Phân biệt additive/semi-additive/non-additive measures
```

---

**TL;DR**

DW khác OLTP ở 4 đặc trưng Inmon: subject-oriented, integrated, time-variant, non-volatile — OLTP không thể chạy analytical query vì lock contention và schema normalized. Star schema = 1 fact table (measures + FK) + nhiều dimension tables (descriptive attributes); snowflake normalize thêm dimension. OLAP operations: roll-up (leo hierarchy), drill-down (xuống hierarchy), slice (cố định 1 dim), dice (sub-cube nhiều dim), pivot (xoay trục). Full cube với $n$ dimensions tạo $2^n$ cuboids — quá tốn bộ nhớ; iceberg cube prune bằng anti-monotone property (cell < min_support thì prune toàn subtree). ROLAP scale tốt nhưng chậm; MOLAP nhanh nhưng giới hạn size; HOLAP hybrid cả hai. Lakehouse kế thừa ACID, schema enforcement, time travel từ DW truyền thống nhưng chạy trên object storage (Delta Lake, Apache Iceberg).

# Chương 6: Mining Frequent Patterns, Association and Correlations

---

## 1. Market Basket Analysis & Apriori Algorithm

### Bối cảnh lịch sử & Câu hỏi thúc đẩy

Năm 1992, các siêu thị lớn tại Mỹ bắt đầu thu thập dữ liệu POS (Point-of-Sale) ở quy mô chưa từng có — hàng triệu giao dịch mỗi tuần. Câu hỏi kinh doanh đặt ra: _"Khách hàng thường mua gì cùng nhau?"_ Không phải để thỏa mãn sự tò mò, mà để đặt beer cạnh diaper, xếp shelf layout tối ưu, và thiết kế cross-selling campaign.

**Rakesh Agrawal và Ramakrishnan Srikant** tại IBM Almaden Research Center năm 1993 công bố paper _"Mining Association Rules between Sets of Items in Large Databases"_ — định nghĩa bài toán association rule mining và đề xuất thuật toán **Apriori**. Đây là một trong những paper được trích dẫn nhiều nhất trong lịch sử data mining (~20,000 citations).

Bài toán thực tiễn thúc đẩy: với $n$ items, không gian itemset có $2^n$ tập hợp. Với $n = 1000$ items trong siêu thị, brute force enumeration là không tưởng. Cần một nguyên lý để **prune** không gian tìm kiếm.

### Định nghĩa hình thức

**Transaction database:**

```
TID  Items
───────────────────────
T1   {A, B, C}
T2   {A, C}
T3   {A, B}
T4   {B, C, D}
T5   {A, B, C, D}
```

**Support** của itemset $X$:
$$\text{support}(X) = \frac{|\{t \in T : X \subseteq t\}|}{|T|}$$

**Frequent itemset:** $X$ là frequent nếu $\text{support}(X) \geq \text{min\_support}$.

**Association rule** $X \Rightarrow Y$ (với $X \cap Y = \emptyset$):
$$\text{confidence}(X \Rightarrow Y) = \frac{\text{support}(X \cup Y)}{\text{support}(X)} = P(Y|X)$$

Rule được chấp nhận nếu thỏa cả $\text{min\_support}$ **và** $\text{min\_confidence}$.

### Apriori Property — Anti-Monotonicity

> **Nguyên lý cốt lõi:** Nếu một itemset $X$ là **không frequent**, thì mọi **superset** $Y \supseteq X$ cũng **không frequent**.

$$\text{support}(X) < \text{min\_sup} \Rightarrow \forall Y \supset X: \text{support}(Y) < \text{min\_sup}$$

Hệ quả ngược (dùng trong thuật toán): nếu $X$ là frequent thì **mọi subset** của $X$ cũng frequent.

Phép loại suy: _nếu tập {beer, diaper, wine} xuất hiện ít, thì {beer, diaper, wine, chips} chắc chắn còn ít hơn — không cần kiểm tra._

### Cơ chế vận hành Apriori

```
INPUT:  Transaction database D, min_support threshold
OUTPUT: Tất cả frequent itemsets

Algorithm Apriori(D, min_sup):
    L1 = {frequent 1-itemsets}          // scan DB lần 1
    k = 2
    while L(k-1) ≠ ∅:
        Ck = AprioriGen(L(k-1))         // candidate generation
        for each transaction t ∈ D:     // scan DB lần k
            Ct = subset(Ck, t)          // candidates in t
            for each c ∈ Ct:
                c.count++
        Lk = {c ∈ Ck | c.count/|D| ≥ min_sup}
        k++
    return ∪k Lk
```

**AprioriGen — hai bước:**

_Join step:_ ghép 2 frequent $(k-1)$-itemsets có chung $(k-2)$ items đầu tiên:

```
L3 = {ABC, ABD, ACD, BCD}

Join: ABC ⋈ ABD → ABCD  (chung prefix AB)
      ACD ⋈ BCD → ??    (không chung prefix 2 items đầu → không join)
```

_Prune step:_ loại bỏ candidate $c$ nếu bất kỳ $(k-1)$-subset nào của $c$ không có trong $L_{k-1}$:

```
Candidate ABCD:
  Kiểm tra tất cả 3-subsets: ABC✓ ABD✓ ACD✓ BCD✓
  → ABCD kept

Nếu candidate ABCE mà ACE ∉ L3:
  → ABCE pruned ngay, không cần scan DB
```

### Ví dụ tính tay đầy đủ

**Dataset** (min_support = 60% = 3/5 transactions):

```
TID  Items
T1   {A, B, C}
T2   {A, C}
T3   {A, B}
T4   {B, C, D}
T5   {A, B, C, D}
```

**Scan 1 — Count 1-itemsets:**

```
Item  Count  Support
A       4      80%  ✓
B       4      80%  ✓
C       4      80%  ✓
D       2      40%  ✗ (pruned)

L1 = {A, B, C}
```

**Generate C2 — Join L1:**

```
C2 = {AB, AC, BC}  (tất cả pairs từ {A,B,C})
```

**Scan 2 — Count 2-itemsets:**

```
Itemset  T1  T2  T3  T4  T5  Count  Support
AB        ✓   ✗   ✓   ✗   ✓    3     60%   ✓
AC        ✓   ✓   ✗   ✗   ✓    3     60%   ✓
BC        ✓   ✗   ✗   ✓   ✓    3     60%   ✓

L2 = {AB, AC, BC}
```

**Generate C3 — Join L2:**

```
Join: AB ⋈ AC → ABC  (chung prefix A)
Prune check ABC: subsets AB✓ AC✓ BC✓ → kept

C3 = {ABC}
```

**Scan 3 — Count 3-itemsets:**

```
Itemset  T1  T2  T3  T4  T5  Count  Support
ABC       ✓   ✗   ✗   ✗   ✓    2     40%   ✗

L3 = ∅  → STOP

Frequent itemsets: {A, B, C, AB, AC, BC}
```

**Lattice of frequent itemsets:**

```
             {}
          /   |   \
         A    B    C          ← L1: A(80%) B(80%) C(80%)
        /|\ /|\ /|\
       AB AC BC              ← L2: AB(60%) AC(60%) BC(60%)
          \ | /
           ABC               ← L3: ABC(40%) ✗ NOT frequent
                                   (pruned, dưới min_sup)
```

### Bottleneck của Apriori

**Vấn đề 1 — Số lần scan database:**
Cần $k+1$ lần scan với $k$ là độ dài frequent itemset dài nhất. Với min_support thấp, $k$ có thể lớn → $I/O$ dominated.

**Vấn đề 2 — Candidate generation explosion:**
Với $|L_{k-1}|$ large, $|C_k|$ có thể rất lớn. Ví dụ:

$$|L_1| = 10^4 \text{ frequent 1-items} \Rightarrow |C_2| = \binom{10^4}{2} \approx 5 \times 10^7 \text{ candidates}$$

**Vấn đề 3 — Subset checking cost:**
Với mỗi transaction, phải kiểm tra xem transaction contain candidate nào — tốn kém khi transaction dài và $|C_k|$ lớn.

---

## 2. FP-Growth Algorithm

### Bối cảnh & Câu hỏi thúc đẩy

Năm 2000, **Jiawei Han, Jian Pei và Yiwen Yin** (Simon Fraser University) công bố _"Mining Frequent Patterns without Candidate Generation"_. Insight cốt lõi: _tại sao phải generate candidates rồi verify? Có thể encode toàn bộ database vào một cấu trúc compact và mine trực tiếp trên đó không?_

FP-Growth giải quyết cả 3 bottleneck của Apriori:

- Chỉ **2 lần scan** database (bất kể độ dài pattern)
- **Không generate candidates**
- Mining trên **FP-Tree** trong memory thay vì scan lại DB

### Cấu trúc FP-Tree

FP-Tree là một **prefix tree** (trie) nén toàn bộ transaction database, với:

- Mỗi node: `(item, count, node-link)`
- Node-link: con trỏ đến node cùng item ở nhánh khác → tạo thành **linked list** cho mỗi item
- Header table: điểm vào cho mỗi item's linked list

**Xây dựng FP-Tree — ví dụ với dataset trên:**

_Scan 1: đếm frequent items và sắp xếp theo frequency giảm dần:_

```
Frequent items (min_sup=3): A:4, B:4, C:4
Ordering: A > B > C  (hoặc B > A > C — tie-break tùy implement)
```

_Scan 2: insert từng transaction vào tree (đã sort items theo frequency order):_

```
T1: {A,B,C} → sort → A,B,C
T2: {A,C}   → sort → A,C
T3: {A,B}   → sort → A,B
T4: {B,C,D} → D không frequent → B,C
T5: {A,B,C,D} → D drop → A,B,C
```

_Xây tree từng bước:_

```
Insert T1 {A,B,C}:
  root → A:1 → B:1 → C:1

Insert T2 {A,C}:
  root → A:2 → B:1 → C:1
              → C:1          (new branch)

Insert T3 {A,B}:
  root → A:3 → B:2 → C:1
              → C:1

Insert T4 {B,C}:
  root → A:3 → B:2 → C:1
              → C:1
       → B:1 → C:1          (new branch from root)

Insert T5 {A,B,C}:
  root → A:4 → B:3 → C:2   (A,B,C path: counts tăng)
              → C:1
       → B:1 → C:1

FP-Tree cuối cùng:
          root
         /    \
       A:4    B:1
       / \      \
     B:3  C:1   C:1
      |
     C:2

Header Table:
  A → [A:4]
  B → [B:3] → [B:1]
  C → [C:2] → [C:1] → [C:1]
```

### Mining FP-Tree — Conditional Pattern Base

**Thuật toán:** mine theo thứ tự **ngược** frequency (ít frequent nhất trước = bottom-up theo header table).

**Định nghĩa:**

- **Conditional pattern base** của item $x$: tập các prefix paths dẫn đến các node $x$ trong FP-Tree (bỏ node $x$, giữ count của $x$)
- **Conditional FP-Tree** của $x$: FP-Tree xây từ conditional pattern base của $x$

**Mine item C:**

```
Các node C trong FP-Tree:
  Path 1: root→A:4→B:3→C:2  → prefix path: {A:2, B:2}
  Path 2: root→A:4→C:1      → prefix path: {A:1}
  Path 3: root→B:1→C:1      → prefix path: {B:1}

Conditional pattern base của C:
  {A,B}: 2
  {A}:   1
  {B}:   1

Count trong conditional pattern base:
  A: 2+1 = 3  ≥ min_sup=3  ✓
  B: 2+1 = 3  ≥ min_sup=3  ✓

Conditional FP-Tree của C:
  root → A:3 → B:2

Mine conditional FP-Tree của C:
  Item B trong cond. tree của C:
    Prefix path: {A:2}
    → {A,B,C}: support=2 ✗ (< min_sup=3, nếu min_sup=3)
    → {B,C}: support=3 ✓
  Item A trong cond. tree của C:
    → {A,C}: support=3 ✓

Frequent itemsets involving C:
  {C}: 4    {A,C}: 3    {B,C}: 3
  {A,B,C}: 2 ✗
```

**Tổng kết tất cả frequent itemsets:**

```
{A}:4  {B}:4  {C}:4
{A,B}:3  {A,C}:3  {B,C}:3
→ Kết quả giống hệt Apriori, nhưng chỉ 2 lần scan DB
```

### Pseudocode FP-Growth

```
FP-Growth(FP-Tree T, prefix α):
    if T chỉ có 1 đường đi P:
        output mọi combination của nodes trong P ∪ α (với support = min count)
    else:
        for each item i trong header table (bottom-up):
            β = α ∪ {i}  với support = i.support
            output β
            CPB = conditional_pattern_base(i, T)
            Cond_Tree = build_FP_tree(CPB, min_sup)
            if Cond_Tree ≠ ∅:
                FP-Growth(Cond_Tree, β)
```

### Trade-off FP-Growth vs. Apriori

| Tiêu chí             | Apriori                   | FP-Growth              |
| -------------------- | ------------------------- | ---------------------- |
| Số lần scan DB       | $k+1$ lần                 | **2 lần**              |
| Candidate generation | Có (có thể explosive)     | **Không**              |
| Memory               | Thấp (chỉ lưu candidates) | Cao hơn (FP-Tree)      |
| Dense data           | Chậm                      | Có thể chậm (tree lớn) |
| Sparse data          | OK                        | **Nhanh hơn nhiều**    |
| Parallelization      | Dễ                        | Khó hơn (tree shared)  |
| Low min_support      | Bottleneck nặng           | **Vẫn ổn**             |

> **Khi FP-Tree không fit RAM:** dùng partitioned FP-Growth — chia DB thành partitions, mine từng partition, merge kết quả.

---

## 3. Association Rule Generation

### Từ Frequent Itemsets → Rules

Với mỗi frequent itemset $L$, sinh tất cả rules $X \Rightarrow (L - X)$ với $X \subset L$, và giữ những rule có confidence $\geq$ min_conf.

**Ví dụ** với $L = \{A, B, C\}$, support({A,B,C}) = 2/5 = 40%:

```
Rules và confidence:
A,B → C: sup(ABC)/sup(AB) = 2/3 = 67%
A,C → B: sup(ABC)/sup(AC) = 2/3 = 67%
B,C → A: sup(ABC)/sup(BC) = 2/3 = 67%
A   → B,C: sup(ABC)/sup(A) = 2/4 = 50%
B   → A,C: sup(ABC)/sup(B) = 2/4 = 50%
C   → A,B: sup(ABC)/sup(C) = 2/4 = 50%
```

**Anti-monotone property cho confidence** (để prune):

$$\text{conf}(X \Rightarrow Y) \geq \text{conf}(X' \Rightarrow Y')$$
nếu $X \subseteq X'$ (consequent nhỏ hơn → confidence không giảm)

Nghĩa là: nếu $AB \Rightarrow C$ không đủ confidence, thì $A \Rightarrow BC$ cũng không đủ (consequent lớn hơn, antecedent nhỏ hơn → confidence không tăng).

### Các Độ Đo: Support, Confidence, Lift, $\chi^2$

**Lift** — đo mức độ A và B xuất hiện cùng nhau _hơn mức ngẫu nhiên_:

$$\text{lift}(A \Rightarrow B) = \frac{P(A \cup B)}{P(A) \cdot P(B)} = \frac{\text{conf}(A \Rightarrow B)}{P(B)}$$

| Giá trị Lift | Ý nghĩa                                                             |
| ------------ | ------------------------------------------------------------------- |
| $> 1$        | A và B positively correlated                                        |
| $= 1$        | A và B independent                                                  |
| $< 1$        | A và B **negatively correlated** (xuất hiện cùng ít hơn ngẫu nhiên) |

**Ví dụ tính lift:**

```
Dataset 5 transactions:
sup(A) = 4/5 = 0.8
sup(B) = 4/5 = 0.8
sup(AB) = 3/5 = 0.6

lift(A→B) = 0.6 / (0.8 × 0.8) = 0.6/0.64 = 0.9375 < 1
→ A và B NEGATIVE correlation!
   (Mặc dù conf(A→B) = 0.6/0.8 = 75% — trông cao nhưng misleading)
```

> **Bẫy đề thi #1:** Confidence cao không có nghĩa là rule thú vị. Nếu $P(B)$ đã cao sẵn (B xuất hiện rất thường xuyên), thì conf cao chỉ phản ánh popularity của B, không phải mối quan hệ thật.

**$\chi^2$ test for independence:**

$$\chi^2 = \sum_{i,j} \frac{(O_{ij} - E_{ij})^2}{E_{ij}}$$

Với contingency table $2 \times 2$ cho items A và B:

```
           B=1        B=0
A=1    |  O11=3   |  O10=1  |  row=4
A=0    |  O01=1   |  O00=0  |  row=1
       |  col=4   |  col=1  |  n=5

E11 = 4×4/5 = 3.2
E10 = 4×1/5 = 0.8
E01 = 1×4/5 = 0.8
E00 = 1×1/5 = 0.2

χ² = (3-3.2)²/3.2 + (1-0.8)²/0.8 + (1-0.8)²/0.8 + (0-0.2)²/0.2
   = 0.0125 + 0.05 + 0.05 + 0.2 = 0.3125

Critical value χ²(1, α=0.05) = 3.84
0.3125 < 3.84 → KHÔNG reject H0 → A và B independent
```

---

## 4. Interesting Pattern Measures & Correlation Analysis

### Null-Invariance Problem

**Vấn đề:** Với database cực lớn, số lượng transactions **không chứa cả A lẫn B** ($f_{00}$) có thể rất lớn, làm distort các measure phụ thuộc vào $f_{00}$.

**Ví dụ minh họa (bẫy kinh điển):**

```
Database: 10,000 transactions tại siêu thị

             mua Coke    không Coke
mua Coffee     150          650        total: 800
không Coffee  1820         7380        total: 9200
total         1970         8030        N=10000
```

Tính lift:

```
P(Coke)   = 1970/10000 = 0.197
P(Coffee) = 800/10000  = 0.08
P(Coke∩Coffee) = 150/10000 = 0.015

lift = 0.015/(0.197×0.08) = 0.015/0.01576 = 0.951 < 1
→ Negative correlation: uống cà phê thì ít mua Coke hơn
   (reasonable — đồ uống thay thế nhau)
```

Nhưng Jaccard:

```
Jaccard = f11/(f11+f10+f01) = 150/(150+650+1820) = 150/2620 ≈ 0.057
→ Thấp — cũng phản ánh ít co-occurrence
```

**Null-invariant measures** là những measure **không thay đổi khi $f_{00}$ thay đổi** — quan trọng khi database lớn và most pairs của items hiếm gặp cùng nhau.

### Cosine Measure

$$\text{cosine}(A, B) = \frac{P(A \cup B)}{\sqrt{P(A) \cdot P(B)}} = \frac{f_{11}}{\sqrt{(f_{11}+f_{10})(f_{11}+f_{01})}}$$

**Null-invariant:** $f_{00}$ không xuất hiện trong công thức. Range: $[0, 1]$.

### Kulczynski Measure

$$\text{Kulc}(A, B) = \frac{1}{2}\left(\frac{P(A \cup B)}{P(A)} + \frac{P(A \cup B)}{P(B)}\right) = \frac{1}{2}(\text{conf}(A \Rightarrow B) + \text{conf}(B \Rightarrow A))$$

**Trung bình của hai confidence chiều** — symmetric, null-invariant, range $[0,1]$.

```
Kulc(Coke, Coffee) = (150/1970 + 150/800)/2
                   = (0.0762 + 0.1875)/2 = 0.132
→ Thấp → quan hệ yếu, consistent với lift < 1
```

### Imbalance Ratio

$$\text{IR}(A, B) = \frac{|P(A) - P(B)|}{P(A) + P(B) - P(A \cup B)}$$

IR cao → A và B có support rất chênh lệch → Kulc có thể misleading ngay cả khi cao.

**Framework dùng Kulc + IR cùng nhau:**

```
Kulc cao + IR thấp  → strongly positive correlation (balanced)
Kulc cao + IR cao   → misleading (one item dominates)
Kulc thấp + IR thấp → neutral/negative
Kulc thấp + IR cao  → negative + imbalanced
```

### Tại sao Confidence và Lift Misleading?

**Confidence misleading:**

```
Rule: "mua bất cứ gì → mua bánh mì"  (bánh mì sup = 90%)
conf = 90% — cao! Nhưng vô nghĩa vì P(bánh mì) đã = 90% rồi
→ Rule không có giá trị predictive
```

**Lift misleading khi support thấp:**

```
Rule: X → Y, sup=0.001%, conf=100%, lift=500
→ Chỉ xảy ra trong 1 transaction
→ Statistically insignificant, có thể là noise
```

> **Bẫy đề thi #2:** Đề cho rule có lift lớn nhưng support rất nhỏ — phải nhận ra đây là **statistically unreliable pattern**. Lift cần được kết hợp với support threshold để có ý nghĩa thực tiễn.

**Bảng so sánh các measures:**

| Measure    | Null-invariant | Symmetric | Range         | Dùng khi                |
| ---------- | -------------- | --------- | ------------- | ----------------------- |
| Support    | Không          | Có        | $[0,1]$       | Filter spurious rules   |
| Confidence | Không          | Không     | $[0,1]$       | Directional strength    |
| Lift       | Không          | Có        | $[0,+\infty)$ | Detect correlation      |
| $\chi^2$   | Không          | Có        | $[0,+\infty)$ | Statistical test        |
| Cosine     | **Có**         | Có        | $[0,1]$       | Large sparse DB         |
| Kulczynski | **Có**         | Có        | $[0,1]$       | **Recommended default** |

---

## 5. Extensions & Modern Directions

### Multilevel Association Rules

Khai phá association rules **trên nhiều abstraction levels** nhờ concept hierarchy.

```
Concept hierarchy:
  "2% milk" → "milk" → "dairy" → "food"

Level 1 (abstract): dairy → bread       sup=10%
Level 2 (specific): 2% milk → white bread  sup=2%
```

**Chiến lược mining:**

_Uniform min_support:_ dùng cùng threshold cho mọi level. Vấn đề: items ở level cụ thể thường rare → bị prune sớm dù có ý nghĩa.

_Reduced min_support at lower levels:_ level thấp hơn (cụ thể hơn) dùng min_support thấp hơn — phản ánh thực tế items specific thường ít frequent hơn.

**Redundancy filtering:** rule ở level cụ thể là redundant nếu rule cha đã tồn tại với support/confidence tương đương:

```
Rule "milk → bread" sup=10%, conf=70%
Rule "2% milk → bread" sup=3%, conf=72%
→ Rule thứ 2 expected (70% ≈ 72%) → có thể là redundant
→ Only keep nếu conf khác biệt đáng kể
```

### Multidimensional Association Rules

**Single-dimension rules:**
$$\text{buys}(X, \text{"milk"}) \Rightarrow \text{buys}(X, \text{"bread"})$$

**Inter-dimension rules** (mỗi attribute xuất hiện 1 lần):
$$\text{age}(X, \text{"25-34"}) \wedge \text{income}(X, \text{"high"}) \Rightarrow \text{buys}(X, \text{"MacBook"})$$

**Hybrid-dimension rules** (attribute lặp lại):
$$\text{age}(X, \text{"25-34"}) \wedge \text{buys}(X, \text{"phone"}) \Rightarrow \text{buys}(X, \text{"phone case"})$$

### Quantitative Association Rules

Attribute numeric cần **discretize** trước:

```
age: continuous → bins: [20-30), [30-40), [40-50)
income: → [low, medium, high]

Rule: age ∈ [30,40) ∧ income = "high" → buys = "laptop"
```

Thách thức **sharp boundary problem**: người 29 và 31 tuổi bị phân vào bin khác nhau dù gần nhau.

Giải pháp: fuzzy set membership — một người có thể thuộc về nhiều bin với degree khác nhau.

### Sequential Pattern Mining — PrefixSpan

**Bài toán:** tìm subsequence patterns thường xuyên trong sequence database.

```
Sequence database:
  Cust 1: (phone) → (case, screen_protector) → (charger)
  Cust 2: (phone) → (charger) → (power_bank)
  Cust 3: (phone) → (case) → (charger)

Sequential pattern (sup≥2):
  (phone) → (charger): support=3
  (phone) → (case): support=2
```

**PrefixSpan (Han et al., 2001):** thay vì generate candidates, dùng prefix projection — chia database thành projected databases cho từng prefix, mine recursively.

```
PrefixSpan(prefix α, projected DB Dα):
    for each frequent item i trong Dα:
        output sequential pattern α ∪ <i>
        Dα∪{i} = project Dα with prefix α∪{i}
        PrefixSpan(α∪{i}, Dα∪{i})
```

Hiệu quả hơn GSP (Generalized Sequential Patterns — Apriori-based) vì không cần candidate generation.

### Graph Pattern Mining — gSpan

**Bài toán:** tìm frequent subgraphs trong graph database (ứng dụng: chemical compounds, protein interaction networks, social networks).

```
Graph database: tập các molecular graphs
Frequent subgraph: substructure xuất hiện ≥ min_sup graphs

gSpan (Yan & Han, 2002):
  - DFS lexicographic ordering của graphs → canonical label
  - Build DFS code tree, mine theo Apriori-like anti-monotone
  - Anti-monotone: subset graph của non-frequent graph cũng phải non-frequent
```

### Modern Integration

```
Spark MLlib: FP-Growth distributed
  val fpg = new FPGrowth().setMinSupport(0.2)
  val model = fpg.run(transactions)

scikit-learn: không có native (dùng mlxtend)
  from mlxtend.frequent_patterns import fpgrowth, association_rules
  frequent_itemsets = fpgrowth(df, min_support=0.6)
  rules = association_rules(frequent_itemsets, metric="lift", min_threshold=1.0)

LLM-augmented mining:
  - Dùng LLM để interpret và explain association rules trong ngôn ngữ tự nhiên
  - LLM suggest meaningful min_support/confidence thresholds dựa trên domain
  - Post-processing: filter rules dựa trên domain knowledge từ LLM
```

---

## Bài tập tổng hợp — Xây FP-Tree và Mine

**Đề:** Cho database sau với min_support = 50% (3/6):

```
TID  Items (original)
T1   f, a, c, d, g, i, m, p
T2   a, b, c, f, l, m, o
T3   b, f, h, j, o
T4   b, c, k, s, p
T5   a, f, c, e, l, p, m, n
T6   f, b, j

(Simplified — chỉ lấy frequent items)
```

Sau scan 1:

```
Item  Count
f       4
c       4
a       3
b       3
m       3
p       3

Order: f(4) > c(4) > a(3) > b(3) > m(3) > p(3)
(tie-break: alphabetical)
```

Sau filter và sort mỗi transaction:

```
T1: f,c,a,m,p
T2: f,c,a,b,m
T3: f,b
T4: c,b,p
T5: f,c,a,m,p
T6: f,b
```

FP-Tree (xây từng bước):

```
After T1 (f,c,a,m,p):
  root→f:1→c:1→a:1→m:1→p:1

After T2 (f,c,a,b,m):
  root→f:2→c:2→a:2→m:1→p:1
                    →b:1→m:1

After T3 (f,b):
  root→f:3→c:2→a:2→m:1→p:1
                    →b:1→m:1
            →b:1

After T4 (c,b,p):
  root→f:3→...
       →c:1→b:1→p:1   (new branch)

After T5 (f,c,a,m,p): same path as T1 → counts++
  root→f:4→c:3→a:3→m:2→p:2
                    →b:1→m:1
            →b:1
       →c:1→b:1→p:1

After T6 (f,b): f branch count++, new b under f
  root→f:4→c:3→a:3→m:2→p:2
                    →b:1→m:1
            →b:2
       →c:1→b:1→p:1
```

**Mine item p (least frequent, bottom-up):**

```
Conditional pattern base của p:
  Node p:2 dưới m:2→a:3→c:3→f:4 → prefix: {f:2,c:2,a:2,m:2}
  Node p:1 dưới b:1→c:1          → prefix: {c:1,b:1}

Count trong CPB:
  f: 2  c: 2+1=3  a: 2  m: 2  b: 1

Frequent trong CPB (min_sup=3): chỉ c:3 ✓

Conditional FP-Tree của p: root→c:3

Frequent itemsets with p:
  {p}:3   {c,p}:3
```

---

## Checklist ôn thi Chương 6

```
□ Apriori property: anti-monotone — phát biểu chính xác
□ Join step + prune step — thực hiện đúng với ví dụ nhỏ
□ Tính support/confidence/lift từ transaction DB (tính tay)
□ Lift < 1 = negative correlation; lift = 1 = independent
□ Xây FP-Tree đúng thứ tự: sort items theo freq DESC trong mỗi transaction
□ Mine conditional pattern base cho 1 item cụ thể
□ Null-invariance: Cosine và Kulc là null-invariant; Support/Confidence/Lift KHÔNG
□ Phân biệt Jaccard SMC (giữ f00) vs. Jaccard (bỏ f00)
□ Confidence cao ≠ rule thú vị (kiểm tra P(B) baseline)
□ Lift cao + support thấp → statistically unreliable
□ Multilevel: reduced min_sup ở lower levels
□ Sequential vs. Graph: PrefixSpan (sequence) vs. gSpan (graph)
```

---

**TL;DR**

Apriori dùng anti-monotone property để prune: frequent itemset thì mọi subset cũng frequent — generate candidates bằng join+prune, rồi scan DB $k+1$ lần. Bottleneck ở min*support thấp vì $|C_k|$ bùng nổ. FP-Growth giải quyết bằng cách nén DB vào FP-Tree (chỉ 2 lần scan, không generate candidates), mine qua conditional pattern base từ bottom-up. Lift $< 1$ là negative correlation, $= 1$ là independent — confidence cao một mình không đủ (phải so với $P(B)$ baseline). Null-invariance là vấn đề quan trọng với large sparse DB: Cosine và Kulczynski không bị distort bởi $f*{00}$ khổng lồ; Lift và Confidence thì có. Bẫy số 1: lift cao nhưng support thấp → statistically unreliable. Bẫy số 2: xây FP-Tree phải sort items theo frequency DESC trong từng transaction trước khi insert.

# Chương 8–9: Classification — Basic & Advanced Concepts

---

## 1. Decision Tree Induction

### Bối cảnh lịch sử & Câu hỏi thúc đẩy

Cuối thập niên 1970, **Ross Quinlan** tại University of Sydney đặt câu hỏi: _có thể tự động học một cây phân loại từ ví dụ không, thay vì human expert viết tay rules?_ Năm 1979 ông công bố **ID3** (Iterative Dichotomiser 3), sau đó phát triển thành **C4.5** (1993) để giải quyết các giới hạn của ID3. Song song, **Breiman et al.** (1984) phát triển **CART** (Classification and Regression Trees) tại Stanford với Gini Index thay cho entropy.

Decision tree hấp dẫn vì một lý do nền tảng: con người ra quyết định tự nhiên theo dạng cây điều kiện (_"Nếu thu nhập > 50K VÀ có tài sản thế chấp → cho vay"_). DT **interpretable** theo nghĩa đen — có thể đọc được như một flowchart.

### Entropy & Information Gain (ID3)

**Entropy** đo độ không thuần khiết (impurity) của tập dữ liệu $D$:

$$\text{Info}(D) = H(D) = -\sum_{i=1}^{m} p_i \log_2 p_i$$

với $p_i$ là tỷ lệ của class $i$ trong $D$. Convention: $0 \log_2 0 = 0$.

**Cực trị entropy:**

```
D toàn 1 class:      H = -1·log₂1 = 0          (pure, không cần split)
D chia đều 2 class:  H = -0.5·log₂0.5×2 = 1    (maximum uncertainty)
D chia đều m class:  H = log₂m                  (maximum entropy)
```

**Information Gain** của attribute $A$ với $v$ distinct values:

$$\text{Info}_A(D) = \sum_{j=1}^{v} \frac{|D_j|}{|D|} \cdot \text{Info}(D_j)$$

$$\text{Gain}(A) = \text{Info}(D) - \text{Info}_A(D)$$

Chọn attribute có **Gain cao nhất** để split.

### Ví dụ tính tay đầy đủ

**Dataset** — Dự đoán có nên chơi tennis không (14 records):

```
Day  Outlook   Temp  Humidity  Wind    Play?
─────────────────────────────────────────────
1    Sunny     Hot   High      Weak    No
2    Sunny     Hot   High      Strong  No
3    Overcast  Hot   High      Weak    Yes
4    Rain      Mild  High      Weak    Yes
5    Rain      Cool  Normal    Weak    Yes
6    Rain      Cool  Normal    Strong  No
7    Overcast  Cool  Normal    Strong  Yes
8    Sunny     Mild  High      Weak    No
9    Sunny     Cool  Normal    Weak    Yes
10   Rain      Mild  Normal    Weak    Yes
11   Sunny     Mild  Normal    Strong  Yes
12   Overcast  Mild  High      Strong  Yes
13   Overcast  Hot   Normal    Weak    Yes
14   Rain      Mild  High      Strong  No
```

**Bước 1 — Tính Info(D):**

```
Yes: 9, No: 5, Total: 14
Info(D) = -(9/14)log₂(9/14) - (5/14)log₂(5/14)
        = -(0.643)(-0.637) - (0.357)(-1.485)
        = 0.410 + 0.530
        = 0.940 bits
```

**Bước 2 — Tính Gain(Outlook):**

```
Outlook = Sunny:    5 records → Yes:2, No:3
  Info = -(2/5)log₂(2/5) - (3/5)log₂(3/5)
       = 0.971 bits

Outlook = Overcast: 4 records → Yes:4, No:0
  Info = 0 bits  (pure!)

Outlook = Rain:     5 records → Yes:3, No:2
  Info = -(3/5)log₂(3/5) - (2/5)log₂(2/5)
       = 0.971 bits

Info_Outlook(D) = (5/14)×0.971 + (4/14)×0 + (5/14)×0.971
               = 0.347 + 0 + 0.347
               = 0.694 bits

Gain(Outlook) = 0.940 - 0.694 = 0.246 bits
```

**Tương tự cho các attributes khác:**

```
Gain(Temperature) = 0.940 - 0.911 = 0.029 bits
Gain(Humidity)    = 0.940 - 0.788 = 0.152 bits
Gain(Wind)        = 0.940 - 0.892 = 0.048 bits

→ Outlook có Gain cao nhất → chọn làm root node
```

**Cây sau bước 1:**

```
              Outlook
           /     |      \
        Sunny  Overcast  Rain
          ?      YES!      ?
               (pure)
```

**Đệ quy cho nhánh Sunny** (5 records: D2, No:3, Yes:2):

```
Info(Sunny_subset) = 0.971 bits

Gain(Humidity|Sunny):
  High(3): Yes:0, No:3 → Info=0
  Normal(2): Yes:2, No:0 → Info=0
  Info_Humidity = (3/5)×0 + (2/5)×0 = 0
  Gain = 0.971 - 0 = 0.971 bits ← maximum!

→ Split Sunny bằng Humidity
  Humidity=High → No (pure)
  Humidity=Normal → Yes (pure)
```

**Cây hoàn chỉnh:**

```
                Outlook
           /       |        \
        Sunny   Overcast    Rain
          |       YES        |
       Humidity            Wind
       /     \            /    \
    High   Normal      Strong  Weak
     NO      YES         NO    YES
```

### Gain Ratio — C4.5 (khắc phục bias của ID3)

**Vấn đề của IG:** attribute có nhiều distinct values (như ID, Date) luôn có IG cao vì split thành nhiều nhánh nhỏ — mỗi nhánh gần pure. Nhưng split theo ID vô nghĩa cho prediction.

**Split Information** đo độ rộng của split:

$$\text{SplitInfo}_A(D) = -\sum_{j=1}^{v} \frac{|D_j|}{|D|} \log_2 \frac{|D_j|}{|D|}$$

$$\text{GainRatio}(A) = \frac{\text{Gain}(A)}{\text{SplitInfo}_A(D)}$$

Attribute có nhiều values → SplitInfo lớn → GainRatio bị penalize. Attribute chia đều → SplitInfo lớn nhất.

**Ví dụ:**

```
Attribute "Day" (14 unique values):
  IG cao (mỗi leaf pure) nhưng SplitInfo = log₂14 = 3.807
  GainRatio → rất nhỏ → không được chọn ✓

Attribute "Outlook" (3 values, chia không đều):
  SplitInfo = -(5/14)log₂(5/14)-(4/14)log₂(4/14)-(5/14)log₂(5/14)
            = 1.577
  GainRatio = 0.246/1.577 = 0.156
```

> **Bẫy đề thi #1:** C4.5 dùng **Gain Ratio**, không phải Gain. Đề cho attribute có nhiều values và hỏi tại sao không chọn nó — trả lời: IG bias, Gain Ratio penalize SplitInfo lớn.

### Gini Index — CART

$$\text{Gini}(D) = 1 - \sum_{i=1}^{m} p_i^2$$

Với binary split tại attribute $A$ thành $D_1, D_2$:

$$\text{Gini}_A(D) = \frac{|D_1|}{|D|}\text{Gini}(D_1) + \frac{|D_2|}{|D|}\text{Gini}(D_2)$$

$$\Delta\text{Gini}(A) = \text{Gini}(D) - \text{Gini}_A(D)$$

Chọn attribute có **Gini nhỏ nhất** (hoặc $\Delta$Gini lớn nhất).

**Tính tay ví dụ:**

```
D: Yes=9, No=5, N=14
Gini(D) = 1 - (9/14)² - (5/14)²
        = 1 - 0.413 - 0.128
        = 0.459

Split Humidity = High/Normal:
  High(7): Yes=3, No=4
    Gini = 1-(3/7)²-(4/7)² = 1-0.184-0.327 = 0.489
  Normal(7): Yes=6, No=1
    Gini = 1-(6/7)²-(1/7)² = 1-0.735-0.020 = 0.245

Gini_Humidity = (7/14)×0.489 + (7/14)×0.245 = 0.367

ΔGini(Humidity) = 0.459 - 0.367 = 0.092
```

**So sánh ID3 vs. C4.5 vs. CART:**

|                 | ID3              | C4.5           | CART                            |
| --------------- | ---------------- | -------------- | ------------------------------- |
| Split criterion | Information Gain | Gain Ratio     | Gini Index                      |
| Split type      | Multi-way        | Multi-way      | **Binary only**                 |
| Missing values  | Không handle     | Có handle      | Có handle                       |
| Continuous attr | Không            | Discretize     | Native binary split             |
| Pruning         | Không            | Post-pruning   | Cost-complexity                 |
| Output          | Classification   | Classification | Classification + **Regression** |

### Tree Pruning

**Prepruning (early stopping):** dừng phát triển cây sớm khi:

- Số samples trong node $<$ threshold
- IG/GainRatio $<$ threshold (chi-square test không significant)
- Depth $>$ max_depth

Ưu điểm: nhanh. Nhược điểm: có thể dừng quá sớm (myopic — không thấy được IG lớn ở level sau).

**Postpruning:** phát triển cây đầy đủ rồi prune ngược từ lá:

_Reduced Error Pruning:_ dùng validation set. Replace subtree bằng leaf nếu accuracy không giảm.

_Cost-Complexity Pruning (CART):_ minimize $\text{Cost}(T) = \text{Error}(T) + \alpha \cdot |T|$ với $\alpha$ là complexity parameter — sweep qua nhiều $\alpha$ để tìm optimal tree size.

```
Postpruning procedure:
  for each internal node n (bottom-up):
    compute accuracy_with_subtree(n) on validation set
    compute accuracy_if_pruned(n) = majority class of n
    if accuracy_if_pruned ≥ accuracy_with_subtree:
      prune subtree → replace with leaf
```

---

## 2. Bayesian Classification

### Bối cảnh & Inductive Bias

**Thomas Bayes** (1763, posthumous) đặt nền móng. Ứng dụng vào ML: **Naïve Bayes** là classifier đơn giản nhất dựa trên Bayes' theorem — "naïve" vì giả định **conditional independence** cực kỳ mạnh.

### Naïve Bayes

**Bayes' theorem:**

$$P(C_i | \mathbf{x}) = \frac{P(\mathbf{x} | C_i) \cdot P(C_i)}{P(\mathbf{x})}$$

Classify $\mathbf{x}$ vào class $C_i$ maximize posterior:

$$\hat{C} = \arg\max_{C_i} P(C_i | \mathbf{x}) = \arg\max_{C_i} P(\mathbf{x} | C_i) \cdot P(C_i)$$

**Conditional independence assumption (naïve):**

$$P(\mathbf{x} | C_i) = \prod_{k=1}^{n} P(x_k | C_i)$$

Giả định này **sai trong thực tế** (humidity và temperature correlated) nhưng classifier vẫn surprisingly effective vì:

- Chỉ cần ranking chính xác (không cần exact probability)
- Với nhiều features, errors có xu hướng cancel nhau
- Training cực nhanh: chỉ cần đếm frequencies

### Ví dụ tính Naïve Bayes

**Classify:** Outlook=Sunny, Temperature=Cool, Humidity=High, Wind=Strong → Play?

**Tính priors từ dataset (Yes=9, No=5, N=14):**

```
P(Yes) = 9/14 = 0.643
P(No)  = 5/14 = 0.357
```

**Tính conditional probabilities:**

```
P(Sunny  | Yes) = 2/9       P(Sunny  | No) = 3/5
P(Cool   | Yes) = 3/9       P(Cool   | No) = 1/5
P(High   | Yes) = 3/9       P(High   | No) = 4/5
P(Strong | Yes) = 3/9       P(Strong | No) = 3/5
```

**Tính posteriors:**

```
P(Yes|x) ∝ P(Yes) × P(Sunny|Yes) × P(Cool|Yes) × P(High|Yes) × P(Strong|Yes)
          = 0.643 × (2/9) × (3/9) × (3/9) × (3/9)
          = 0.643 × 0.222 × 0.333 × 0.333 × 0.333
          = 0.643 × 0.00823
          = 0.00529

P(No|x)  ∝ P(No) × P(Sunny|No) × P(Cool|No) × P(High|No) × P(Strong|No)
          = 0.357 × (3/5) × (1/5) × (4/5) × (3/5)
          = 0.357 × 0.6 × 0.2 × 0.8 × 0.6
          = 0.357 × 0.0576
          = 0.02056

P(No|x) > P(Yes|x) → Predict: NO
```

### Laplacian Correction

**Vấn đề zero probability:**

```
P(attribute=value | Class) = 0/N = 0
→ Toàn bộ posterior = 0 (bị "killed" bởi 1 zero factor)
```

**Laplace smoothing** (add-1 smoothing):

$$P(x_k = v | C_i) = \frac{N_{x_k=v, C_i} + 1}{N_{C_i} + |\text{values}(x_k)|}$$

```
Ví dụ: P(Fog | Yes) = 0/9 (Fog chưa xuất hiện với Yes)
Sau Laplace: P(Fog | Yes) = (0+1)/(9+4) = 1/13
  (4 = số distinct values của Outlook: Sunny, Overcast, Rain, Fog)
```

> **Bẫy đề thi #2:** Không áp dụng Laplace → một term = 0 → toàn bộ product = 0 → prediction sai. Đề hay cho attribute value chưa xuất hiện trong training data → **phải dùng Laplace correction**.

### Bayesian Belief Networks

**Relaxation of independence:** BBN dùng **DAG** (Directed Acyclic Graph) để encode conditional dependencies giữa variables. Chỉ các nodes có edge trực tiếp mới conditional dependent.

```
DAG ví dụ (medical diagnosis):
  FamilyHistory → LungCancer
  Smoking       → LungCancer
  LungCancer    → PositiveXray
  LungCancer    → Dyspnea

CPT (Conditional Probability Table) cho LungCancer:
  P(LC | FH=yes, Smoke=yes) = 0.8
  P(LC | FH=yes, Smoke=no)  = 0.5
  P(LC | FH=no,  Smoke=yes) = 0.3
  P(LC | FH=no,  Smoke=no)  = 0.1
```

Inference: $P(LC | PositiveXray=yes) = ?$ → propagate evidence qua graph.

---

## 3. Rule-Based Classification

### Sequential Covering Algorithm

**Khác với DT:** Decision tree tạo ra một tập rules đồng thời (mỗi path từ root đến leaf là 1 rule). Rule-based classifier học **1 rule tại một thời điểm**, theo sequential covering:

```
Sequential_Covering(classes, training_set, min_accuracy):
    rule_list = []
    for each class c (ordered by priority):
        while training_set không empty:
            r = Learn_One_Rule(training_set, c)
            if accuracy(r) < min_accuracy: break
            rule_list.append(r)
            training_set = training_set - covered_by(r)
    rule_list.append(default_rule)  // catch-all
    return rule_list
```

**Learn_One_Rule** dùng **beam search** — bắt đầu từ empty rule, thêm condition từng bước theo heuristic (FOIL information gain):

$$\text{FOIL\_Gain}(R') = p' \left(\log_2 \frac{p'}{p'+n'} - \log_2 \frac{p}{p+n}\right)$$

với $p, n$ = số positive/negative examples covered bởi rule $R$; $p', n'$ sau khi thêm condition.

### Conflict Resolution

Khi nhiều rules fire cho cùng 1 instance:

**Size ordering:** rule specific hơn (nhiều conditions hơn) → ưu tiên cao hơn.

**Class-based ordering:** sắp xếp classes theo prevalence (majority first) hoặc cost (high-cost misclassification first).

**Rule ordering (decision list):** rules được sắp xếp theo priority; rule đầu tiên fire → win. Dễ interpret nhưng fragile với ordering.

### DT vs. Rule-Based

|                    | Decision Tree          | Rule-Based                     |
| ------------------ | ---------------------- | ------------------------------ |
| Rule interactions  | Rules share subtrees   | Rules độc lập                  |
| Interpretability   | Tốt với tree nhỏ       | Tốt hơn với complex rules      |
| Replicated subtree | Có (XOR problem)       | Không                          |
| Missing values     | Cần strategy           | Rule simply không fire         |
| Khi nào tốt hơn    | Globally optimal split | Asymmetric class distributions |

**Rule-based tốt hơn khi:** rules tự nhiên của domain không có hierarchical structure — ví dụ medical diagnosis: _"IF symptom A AND symptom B THEN disease X"_ không cần tree structure.

---

## 4. Model Evaluation & Selection

### Evaluation Strategies

**Holdout:** split ngẫu nhiên train/test (thường 70/30 hoặc 80/20). Nhanh nhưng estimate có variance cao — phụ thuộc vào random split.

**k-Fold Cross-Validation:**

```
Chia D thành k folds bằng nhau:
  For i = 1 to k:
    Train trên k-1 folds
    Test trên fold i
    Ghi lại accuracy_i
  Final accuracy = mean(accuracy_1, ..., accuracy_k)
```

Thường dùng $k = 10$. Mọi sample đều được test đúng 1 lần. Estimate ít bias hơn holdout.

**Stratified k-Fold:** đảm bảo mỗi fold có cùng tỷ lệ class với toàn bộ dataset — quan trọng với imbalanced data.

**Bootstrap (0.632 method):**

```
Lấy n samples với replacement từ D (n = |D|)
→ ~63.2% unique samples trong bootstrap sample (train)
→ ~36.8% không được chọn → test set (out-of-bag)

Acc_bootstrap = 0.632 × Acc_test + 0.368 × Acc_train
```

### Confusion Matrix & Metrics

**Confusion matrix** cho binary classification:

```
                  Predicted
                  Pos    Neg
Actual  Pos   [ TP  |  FN ]   ← Positive class
        Neg   [ FP  |  TN ]   ← Negative class
```

**Metrics:**

$$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$

$$\text{Precision} = \frac{TP}{TP + FP} \quad \text{(trong số predicted positive, bao nhiêu đúng)}$$

$$\text{Recall (Sensitivity)} = \frac{TP}{TP + FN} \quad \text{(trong số actual positive, bao nhiêu detect được)}$$

$$\text{F1} = \frac{2 \times \text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}} = \frac{2TP}{2TP + FP + FN}$$

$$\text{Specificity} = \frac{TN}{TN + FP} \quad \text{(true negative rate)}$$

**Ví dụ tính tay:**

```
Confusion Matrix:
                Pred Pos  Pred Neg
Actual Pos   [   50    |    10  ]
Actual Neg   [    5    |   200  ]

TP=50, FN=10, FP=5, TN=200, N=265

Accuracy  = (50+200)/265 = 94.3%
Precision = 50/(50+5)   = 90.9%
Recall    = 50/(50+10)  = 83.3%
F1        = 2×0.909×0.833/(0.909+0.833) = 87.0%
Specificity = 200/(200+5) = 97.6%
```

> **Bẫy đề thi #3:** Accuracy misleading với imbalanced data. Ví dụ: 95% negative class → predict tất cả là negative → accuracy = 95% nhưng recall = 0%. **Luôn dùng F1 hoặc AUC với imbalanced data.**

### ROC Curve & AUC

**ROC (Receiver Operating Characteristic):** plot **TPR (Recall)** vs. **FPR** ($= FP/(FP+TN)$) tại nhiều threshold khác nhau.

```
TPR ↑
1.0 |         *----*
    |       *       \
    |     *           \
    |   *               \
    | *                   \
0.0 *─────────────────────→ FPR
    0.0                  1.0

AUC = Area Under Curve
  AUC = 1.0: perfect classifier
  AUC = 0.5: random classifier (diagonal)
  AUC < 0.5: worse than random (flip predictions)
```

**AUC** — tóm tắt performance qua tất cả threshold thành 1 số. Không phụ thuộc vào threshold choice. **Threshold-independent** → phù hợp so sánh models.

### Class Imbalance Problem

**Bối cảnh:** fraud detection (0.1% fraud), medical diagnosis (rare disease). Classifier học majority class, bỏ qua minority.

**Oversampling — SMOTE (Synthetic Minority Oversampling Technique):**

```
Với mỗi minority sample x:
  Tìm k nearest neighbors trong minority class
  Chọn ngẫu nhiên 1 neighbor x'
  Tạo synthetic sample: x_new = x + λ·(x'-x), λ ~ Uniform(0,1)
  → Interpolate trong feature space, không duplicate
```

**Undersampling:** loại bỏ ngẫu nhiên majority samples. Nhanh nhưng mất information.

**Cost-sensitive learning:** gán misclassification cost $C(i|j)$ — cost của predict class $i$ khi actual là $j$. Với fraud: $C(\text{Normal}|\text{Fraud}) \gg C(\text{Fraud}|\text{Normal})$.

```
Expected cost = C(+|-) × FN_rate + C(-|+) × FP_rate
Minimize expected cost thay vì minimize error rate
```

---

## 5. Advanced Classification

### SVM — Support Vector Machine

**Bối cảnh:** Vapnik & Cortes (1995) tại Bell Labs. Nền tảng lý thuyết: **VC dimension** và **structural risk minimization** — không chỉ minimize training error mà còn minimize model complexity.

**Maximum Margin Hyperplane:**

Với linearly separable data, có vô số hyperplane phân tách. SVM chọn hyperplane **tối đa hóa margin** (khoảng cách đến support vectors gần nhất).

```
Hyperplane: w·x + b = 0

Support vectors: điểm gần hyperplane nhất
  Class +1: w·x + b = +1
  Class -1: w·x + b = -1

Margin = 2/||w||

Maximize margin ↔ Minimize ||w||²/2
Subject to: yᵢ(w·xᵢ + b) ≥ 1  ∀i
```

**Soft margin SVM** (cho non-separable data): cho phép vi phạm constraint với penalty $C$:

$$\min \frac{||w||^2}{2} + C\sum_i \xi_i \quad \text{s.t.} \quad y_i(w \cdot x_i + b) \geq 1 - \xi_i$$

$C$ lớn → ít tolerance với misclassification (overfit); $C$ nhỏ → nhiều tolerance (underfit).

**Kernel Trick:**

SVM chỉ cần tính **dot product** $\langle x_i, x_j \rangle$ → có thể replace bằng **kernel function** $K(x_i, x_j) = \phi(x_i) \cdot \phi(x_j)$ mà không cần explicit feature map $\phi$.

| Kernel       | Formula                           | Dùng khi                          |
| ------------ | --------------------------------- | --------------------------------- |
| Linear       | $x_i \cdot x_j$                   | Linearly separable, high-dim text |
| Polynomial   | $(x_i \cdot x_j + c)^d$           | Image, feature interactions       |
| RBF/Gaussian | $\exp(-\gamma\|x_i-x_j\|^2)$      | **Default choice**, non-linear    |
| Sigmoid      | $\tanh(\alpha x_i \cdot x_j + c)$ | Neural net analog                 |

```
RBF intuition: γ nhỏ → smooth boundary (underfit)
               γ lớn → wiggly boundary (overfit)
               → tune với cross-validation
```

### Ensemble Methods

**Bias-Variance Tradeoff framework:**

$$\text{Expected Error} = \text{Bias}^2 + \text{Variance} + \text{Irreducible Noise}$$

```
High Bias (underfitting):   model quá đơn giản, miss patterns
High Variance (overfitting): model quá phức tạp, nhạy với training noise

Ensemble strategies:
  Bagging  → giảm Variance (dùng high-variance base learners: deep trees)
  Boosting → giảm Bias (dùng weak/high-bias base learners: stumps)
```

**Bagging (Bootstrap Aggregating — Breiman, 1996):**

```
for i = 1 to T:
    Dᵢ = bootstrap sample của D (n samples với replacement)
    hᵢ = train base learner trên Dᵢ
Final prediction:
    Classification: majority vote h₁(x), ..., hT(x)
    Regression: average
```

Hiệu quả vì: các bootstrap samples khác nhau → base learners ít correlated → averaging giảm variance mà không tăng bias.

**Random Forest (Breiman, 2001):**

Bagging + thêm **random feature selection** tại mỗi split:

- Tại mỗi node, chỉ xem xét $m = \sqrt{d}$ features ngẫu nhiên (classification) hoặc $d/3$ (regression)
- Giảm correlation giữa trees nhiều hơn bagging thuần túy

```
Hyperparameters:
  n_estimators: số trees (lớn hơn = tốt hơn, đến điểm plateau)
  max_features: m (thường √d)
  max_depth: None (fully grown) hoặc giới hạn
```

**AdaBoost (Adaptive Boosting — Freund & Schapire, 1997):**

```
Initialize: w₁ᵢ = 1/N  ∀i
for t = 1 to T:
    hₜ = weak learner trained với weights wₜ
    εₜ = weighted error = Σwₜᵢ·𝟙[hₜ(xᵢ) ≠ yᵢ]
    αₜ = 0.5·ln((1-εₜ)/εₜ)    // learner weight
    Update sample weights:
        wₜ₊₁ᵢ ∝ wₜᵢ·exp(-αₜ·yᵢ·hₜ(xᵢ))
        // tăng weight samples bị misclassified
        // giảm weight samples được classified đúng
        Normalize wₜ₊₁ thành distribution

Final: H(x) = sign(Σ αₜ·hₜ(x))
```

Intuition: **focus on hard examples** — mỗi iteration tăng trọng số samples bị misclassify trước đó, buộc learner tiếp theo tập trung vào chúng.

**Gradient Boosting (modern standard):**

Generalization của boosting: fit $h_t$ để minimize **residual** của model hiện tại theo gradient descent trong function space.

```
XGBoost advantages over AdaBoost:
  - Regularization (L1/L2 trên leaf weights)
  - Parallel tree construction
  - Approximate split finding (histograms)
  - Sparsity-aware (missing values native)
  - Cache-aware computation

LightGBM innovations:
  - Leaf-wise growth (vs level-wise) → deeper trees faster
  - GOSS: gradient-based one-side sampling
  - EFB: exclusive feature bundling (reduce features)
```

**So sánh Bagging vs. Boosting:**

|                   | Bagging                | Boosting                |
| ----------------- | ---------------------- | ----------------------- |
| Base learners     | Parallel (independent) | Sequential (dependent)  |
| Giảm              | Variance               | Bias                    |
| Base learner type | Strong (deep tree)     | Weak (shallow stump)    |
| Overfit risk      | Thấp                   | **Cao hơn** (nếu T lớn) |
| Noise sensitivity | Robust                 | Nhạy với noise/outliers |
| Interpretability  | Thấp                   | Thấp                    |

### kNN — Lazy Learner

**Cơ chế:** không build model — lưu toàn bộ training data. Khi classify $x$: tìm $k$ training points gần nhất, majority vote.

```
kNN(x, k):
    neighbors = k closest points to x (by Euclidean distance)
    return majority_class(neighbors)

k=1: overfit (boundary phức tạp)
k=N: underfit (predict majority class luôn)
Optimal k: odd number, tuned by CV
```

**Curse of Dimensionality với kNN:**

```
Trong d chiều, để capture p% của data, cần edge length:
  e = p^(1/d)

d=2,  p=1%: e = 0.1    (10% của mỗi chiều)
d=10, p=1%: e = 0.63   (63% của mỗi chiều!)
d=100,p=1%: e = 0.955  (95.5%!)

→ "Nearest" neighbors trở thành gần như toàn bộ không gian
→ Distance mất ý nghĩa phân biệt
```

Giải pháp: normalize features, reduce dimensions (PCA), dùng approximate NN (LSH — Locality Sensitive Hashing).

### Modern Landscape

```
Task/Data type          → Recommended model (2024)
─────────────────────────────────────────────────────
Tabular, structured     → XGBoost / LightGBM / CatBoost
Tabular + AutoML        → AutoGluon, H2O AutoML
Image classification    → CNN (ResNet, EfficientNet), ViT
Text classification     → Fine-tuned BERT/RoBERTa
Interpretability needed → Decision Tree, Linear/Logistic Reg
Small dataset           → SVM (RBF), Naïve Bayes, kNN
Large dataset, online   → SGD-based, mini-batch methods
```

---

## Bài tập tổng hợp — Tính tay Decision Tree

**Dataset nhỏ** (8 records, 2 classes):

```
ID  Age     Income  Student  Credit  Buys_PC
1   young   high    no       fair    no
2   young   high    no       excellent no
3   middle  high    no       fair    yes
4   senior  medium  no       fair    yes
5   senior  low     yes      fair    yes
6   senior  low     yes      excellent no
7   middle  low     yes      excellent yes
8   young   medium  no       fair    no
```

**Info(D):** Yes=4, No=4, N=8:

```
Info(D) = -(4/8)log₂(4/8) - (4/8)log₂(4/8) = 1.0 bits
```

**Gain(Age):**

```
young(3):  Yes=0, No=3 → Info = 0 bits (all No)

  Tính kỹ: -(0/3)log(0/3) - (3/3)log(3/3) = 0 - 0 = 0

middle(2): Yes=2, No=0 → Info = 0 bits (all Yes)

senior(3): Yes=2, No=1 → Info = -(2/3)log₂(2/3) - (1/3)log₂(1/3)
                              = 0.918 bits

Info_Age = (3/8)×0 + (2/8)×0 + (3/8)×0.918
         = 0 + 0 + 0.344 = 0.344 bits

Gain(Age) = 1.0 - 0.344 = 0.656 bits
```

**Gain(Income):**

```
high(3):   Yes=1, No=2 → -(1/3)log(1/3)-(2/3)log(2/3) = 0.918
medium(2): Yes=1, No=1 → 1.0
low(3):    Yes=2, No=1 → 0.918

Info_Income = (3/8)×0.918 + (2/8)×1.0 + (3/8)×0.918
            = 0.344 + 0.25 + 0.344 = 0.938

Gain(Income) = 1.0 - 0.938 = 0.062 bits
```

```
Gain(Student): [tính tương tự] ≈ 0.151 bits
Gain(Credit):  [tính tương tự] ≈ 0.048 bits

Winner: Age (Gain = 0.656) → Root node
```

**Cây:**

```
            Age
          /   |   \
       young middle senior
        NO    YES    ?
                   Credit
                  /      \
               fair    excellent
               YES        NO
```

---

## Checklist ôn thi Chương 8–9

```
□ Công thức Entropy và Information Gain — tính tay chính xác
□ Gain Ratio = Gain/SplitInfo — biết khi nào cần dùng thay IG
□ Gini Index — tính tay, chọn split attribute (minimize Gini)
□ Prepruning vs Postpruning — ưu nhược điểm
□ Naïve Bayes — tính posterior P(C|x) với Laplace correction
□ Confusion matrix → tính Accuracy, Precision, Recall, F1
□ AUC: 1.0=perfect, 0.5=random; threshold-independent
□ Class imbalance: SMOTE tạo synthetic samples (không duplicate)
□ SVM: maximize margin, kernel trick (RBF là default)
□ Bagging giảm Variance; Boosting giảm Bias
□ Random Forest = Bagging + random feature selection
□ AdaBoost: tăng weight misclassified samples mỗi iteration
□ kNN: curse of dimensionality — distance mất nghĩa ở high-d
□ XGBoost: regularization + histogram-based splits
```

---

**TL;DR**

Decision tree chọn split attribute bằng Information Gain (ID3) hoặc Gain Ratio (C4.5, khắc phục bias với many-valued attr) hoặc Gini (CART, binary split). Naïve Bayes giả định conditional independence — sai trong thực tế nhưng effective; Laplace correction là bắt buộc khi có zero count. Confusion matrix → Precision/Recall/F1 là bộ ba bắt buộc với imbalanced data; accuracy một mình không đủ. SVM tìm maximum margin hyperplane; kernel trick chiếu data lên high-dim space mà không explicit compute. Bagging giảm variance (Random Forest = Bagging + random features); Boosting giảm bias bằng cách focus vào hard examples (AdaBoost tăng weight misclassified; XGBoost là standard hiện đại). kNN bị curse of dimensionality — distance mất ý nghĩa khi $d$ lớn. Bẫy số 1: chọn attribute theo Gain thay vì Gain Ratio khi có attr với nhiều values. Bẫy số 2: quên Laplace khi tính Naïve Bayes.

# Chương 10: Cluster Analysis — Basic Concepts and Methods

---

## 1. Partitioning Methods — K-Means & K-Medoids

### Bối cảnh lịch sử & Câu hỏi thúc đẩy

Bài toán clustering xuất hiện độc lập trong nhiều ngành: taxonomy học sinh vật (1950s), signal quantization trong kỹ thuật viễn thông, và customer segmentation trong marketing. **Stuart Lloyd** tại Bell Labs phát triển thuật toán K-Means năm 1957 (cho signal quantization), nhưng không được publish rộng rãi đến 1982. **James MacQueen** (1967) đặt tên "K-Means" và formalize bài toán.

Câu hỏi thúc đẩy: _Cho $n$ điểm dữ liệu, tìm $k$ nhóm sao cho các điểm trong cùng nhóm giống nhau nhất và khác nhóm khác nhau nhất — mà không có nhãn trước?_

Đây là bài toán **NP-hard** với không gian tìm kiếm $k^n$ partitions. K-Means là heuristic tìm local optimum bằng iterative refinement — không đảm bảo global optimum nhưng nhanh và scalable.

### K-Means Algorithm

**Objective function (SSE — Sum of Squared Errors):**

$$SSE = \sum_{i=1}^{k} \sum_{x \in C_i} \|x - \mu_i\|^2$$

với $\mu_i = \frac{1}{|C_i|}\sum_{x \in C_i} x$ là centroid của cluster $i$.

**Algorithm:**

```
K-Means(D, k):
    1. Khởi tạo k centroids μ₁,...,μₖ (random hoặc K-Means++)
    2. repeat:
         // Assignment step
         for each point x ∈ D:
             C(x) = argmin_i ||x - μᵢ||²

         // Update step
         for each cluster i:
             μᵢ = mean của tất cả x trong cluster i

    3. until centroids không thay đổi (hoặc SSE giảm < ε)
    return {C₁,...,Cₖ}, {μ₁,...,μₖ}
```

**Convergence:** SSE **không bao giờ tăng** qua mỗi iteration (monotonically decreasing) → đảm bảo hội tụ. Tuy nhiên có thể hội tụ về local minimum, không phải global.

### Ví dụ tính tay đầy đủ

**Dataset 2D** (6 điểm), $k=2$:

```
Point   x    y
  A     1    1
  B     2    1
  C     4    3
  D     5    4
  E     1    2
  F     4    4
```

**Iteration 1:**

_Khởi tạo centroids:_ $\mu_1 = A = (1,1)$, $\mu_2 = D = (5,4)$

_Assignment step — tính distance mỗi điểm đến 2 centroids:_

```
        d(·,μ₁=(1,1))        d(·,μ₂=(5,4))      Assign
A(1,1): √((1-1)²+(1-1)²)=0   √((1-5)²+(1-4)²)=5   C₁
B(2,1): √((2-1)²+(1-1)²)=1   √((2-5)²+(1-4)²)=√18≈4.24  C₁
C(4,3): √((4-1)²+(3-1)²)=√13≈3.61  √((4-5)²+(3-4)²)=√2≈1.41  C₂
D(5,4): √((5-1)²+(4-1)²)=5   √((5-5)²+(4-4)²)=0   C₂
E(1,2): √((1-1)²+(2-1)²)=1   √((1-5)²+(2-4)²)=√20≈4.47  C₁
F(4,4): √((4-1)²+(4-1)²)=√18≈4.24  √((4-5)²+(4-4)²)=1  C₂

C₁ = {A, B, E},   C₂ = {C, D, F}
```

_Update step — tính centroids mới:_

```
μ₁ = mean({A,B,E}) = ((1+2+1)/3, (1+1+2)/3) = (4/3, 4/3) ≈ (1.33, 1.33)
μ₂ = mean({C,D,F}) = ((4+5+4)/3, (3+4+4)/3) = (13/3, 11/3) ≈ (4.33, 3.67)
```

**Iteration 2:**

_Assignment step với centroids mới:_

```
        d(·,μ₁=(1.33,1.33))   d(·,μ₂=(4.33,3.67))   Assign
A(1,1): √(0.11+0.11)=0.47     √(10.9+6.94)=4.22       C₁
B(2,1): √(0.44+0.11)=0.75     √(5.43+6.94)=3.52       C₁
C(4,3): √(7.11+2.78)=3.14     √(0.11+0.45)=0.75       C₂
D(5,4): √(13.4+6.94)=4.51     √(0.45+0.11)=0.75       C₂
E(1,2): √(0.11+0.44)=0.75     √(10.9+2.78)=3.70       C₁
F(4,4): √(7.11+6.94)=3.75     √(0.11+0.11)=0.47       C₂

C₁ = {A, B, E},  C₂ = {C, D, F}  ← Không thay đổi → CONVERGED
```

**Tính SSE cuối:**

```
SSE₁ = ||A-μ₁||² + ||B-μ₁||² + ||E-μ₁||²
     = (0.11+0.11) + (0.44+0.11) + (0.11+0.44)
     = 0.22 + 0.55 + 0.55 = 1.32

SSE₂ = ||C-μ₂||² + ||D-μ₂||² + ||F-μ₂||²
     = (0.11+0.45) + (0.45+0.11) + (0.11+0.11)
     = 0.56 + 0.56 + 0.22 = 1.34

Total SSE = 1.32 + 1.34 = 2.66
```

### K-Means++ Initialization

**Vấn đề của random init:** có thể chọn 2 centroids gần nhau → poor convergence, high SSE.

**K-Means++ (Arthur & Vassilvitskii, 2007):**

```
1. Chọn μ₁ ngẫu nhiên từ D
2. for i = 2 to k:
     Tính D(x) = min distance từ x đến centroid đã chọn gần nhất
     Chọn μᵢ = x với probability ∝ D(x)²
     // điểm xa centroids hiện tại hơn → được chọn nhiều hơn
3. Proceed với K-Means thông thường
```

Đảm bảo centroids ban đầu **trải đều** trong data space. Về lý thuyết: expected SSE $\leq O(\log k) \cdot$ optimal SSE.

### Tại sao K-Means không phù hợp với non-convex clusters?

K-Means phân cluster bằng Voronoi diagram (ranh giới là đường thẳng vuông góc giữa các centroids) → **luôn tạo ra convex boundaries**.

```
Non-convex shapes K-Means fails:
  ● Two moons:    )(   ← K-Means tạo 2 nửa thẳng đứng (sai)
  ● Rings:        ◎   ← K-Means không tách được vòng trong/ngoài
  ● Long thin:    ~~~ ← Centroid không đại diện được cho shape dài
```

**Giải pháp:** DBSCAN (density-based), Spectral Clustering (graph Laplacian).

### K-Medoids — PAM

**Vấn đề K-Means:** centroid là điểm trung bình có thể **không phải actual data point** và bị kéo bởi outliers.

**K-Medoids:** centroid phải là **actual data point** (medoid). Dùng thuật toán **PAM (Partitioning Around Medoids)**:

```
PAM(D, k):
    1. Chọn k medoids ngẫu nhiên
    2. repeat:
         Assign each non-medoid to nearest medoid cluster
         for each medoid m, non-medoid o:
             Tính cost nếu swap m ↔ o
             (cost = tổng distance các points đến medoid mới)
             if cost giảm: thực hiện swap
    3. until không có swap nào giảm cost
```

**So sánh K-Means vs. K-Medoids:**

|                     | K-Means                     | K-Medoids (PAM)                  |
| ------------------- | --------------------------- | -------------------------------- |
| Centroid            | Mean (có thể không thuộc D) | Actual data point                |
| Outlier sensitivity | **Cao**                     | **Thấp**                         |
| Complexity          | $O(nkt)$                    | $O(k(n-k)^2)$ per iter           |
| Scalability         | Tốt                         | Kém với $n$ lớn                  |
| Attribute types     | Numeric only                | **Bất kỳ** (với distance metric) |

---

## 2. Hierarchical Clustering

### Bối cảnh & Trực giác

Hierarchical clustering không cần specify $k$ trước — thay vào đó tạo ra một **cây phân cấp (dendrogram)** toàn bộ, sau đó cắt tại level mong muốn. Tiếp cận này có nguồn gốc từ **taxonomy học sinh vật học** (Ward, 1963; Sneath & Sokal, 1973).

**Hai hướng:**

- **Agglomerative (bottom-up):** bắt đầu với $n$ clusters (mỗi điểm 1 cluster), merge dần → 1 cluster
- **Divisive (top-down):** bắt đầu với 1 cluster, split dần → $n$ clusters (DIANA algorithm)

Agglomerative phổ biến hơn trong thực tế.

### Agglomerative Algorithm

```
Agglomerative(D):
    Khởi tạo: n clusters {x₁},{x₂},...,{xₙ}
    Tính distance matrix M (n×n)
    repeat n-1 lần:
        Tìm cặp clusters (Cᵢ, Cⱼ) có distance nhỏ nhất trong M
        Merge Cᵢ và Cⱼ thành cluster mới Cₙₑw
        Cập nhật M: xóa rows/cols của Cᵢ, Cⱼ; thêm row/col của Cₙₑw
        Ghi nhận merge này trong dendrogram (tại height = distance)
    return dendrogram
```

### Linkage Criteria

**Single-link (MIN):** distance giữa 2 clusters = distance của cặp điểm **gần nhất**:

$$d(C_i, C_j) = \min_{x \in C_i, y \in C_j} d(x, y)$$

- Hiệu ứng: **chain effect** — merge clusters nối tiếp thành chuỗi dài
- Tốt với: elongated clusters, non-convex shapes
- Nhạy với: noise và outliers (1 noise point có thể bridge 2 clusters)

**Complete-link (MAX):** distance = cặp điểm **xa nhất**:

$$d(C_i, C_j) = \max_{x \in C_i, y \in C_j} d(x, y)$$

- Hiệu ứng: tạo **compact, roughly equal-sized** clusters
- Nhạy với: outliers (outlier làm tăng max distance)

**Average-link (AVG):** distance = trung bình tất cả cặp:

$$d(C_i, C_j) = \frac{1}{|C_i||C_j|}\sum_{x \in C_i}\sum_{y \in C_j} d(x, y)$$

- Compromise giữa single và complete link
- Ít nhạy với outliers hơn cả hai

**Ward's method:** minimize SSE tăng thêm khi merge:

$$\Delta SSE = \frac{|C_i||C_j|}{|C_i|+|C_j|}\|\mu_i - \mu_j\|^2$$

- Tạo clusters **compact và equal-size** nhất
- Phổ biến nhất trong practice
- Equivalent với complete-link trên centroids nhưng weight theo size

### Ví dụ vẽ Dendrogram

**5 điểm 1D:** $A=1, B=2, C=5, D=8, E=9$

**Distance matrix ban đầu:**

```
    A   B   C   D   E
A   0   1   4   7   8
B   1   0   3   6   7
C   4   3   0   3   4
D   7   6   3   0   1
E   8   7   4   1   0
```

**Single-link agglomerative:**

```
Step 1: min distance = 1 (A-B hoặc D-E)
        Merge A,B → {A,B}
        Distance {A,B} to others: min(dA,dB)
          {A,B}→C: min(4,3)=3
          {A,B}→D: min(7,6)=6
          {A,B}→E: min(8,7)=7

Updated matrix:
       {A,B}   C    D    E
{A,B}    0     3    6    7
C        3     0    3    4
D        6     3    0    1
E        7     4    1    0

Step 2: min distance = 1 (D-E)
        Merge D,E → {D,E}
          {D,E}→{A,B}: min(6,7)=6
          {D,E}→C:     min(3,4)=3

Updated matrix:
       {A,B}   C   {D,E}
{A,B}    0     3     6
C        3     0     3
{D,E}    6     3     0

Step 3: min distance = 3 ({A,B}-C hoặc C-{D,E})
        Merge {A,B},C → {A,B,C}
          {A,B,C}→{D,E}: min(6,3)=3

Updated matrix:
       {A,B,C}  {D,E}
{A,B,C}   0       3
{D,E}     3       0

Step 4: Merge {A,B,C},{D,E} at distance 3
```

**Dendrogram:**

```
Height
  6 |                 ┌──────────────┐
    |                 │              │
  3 |      ┌──────────┐         ┌───┘
    |       │          │         │
  1 |   ┌──┘    C    ┌┘    ┌───┘
    |   │             │    │
  0 |   A    B        D    E

      A    B    C    D    E
```

**Cutting dendrogram:**

```
Cut at height = 3.5 → 2 clusters: {A,B,C} và {D,E}
Cut at height = 1.5 → 3 clusters: {A,B}, {C}, {D,E}
Cut at height = 0.5 → 4 clusters: {A,B}, {C}, {D}, {E}
```

> **Bẫy đề thi #1:** Single-link vs Complete-link tạo ra dendrogram khác nhau từ **cùng data**. Đề hay cho distance matrix và yêu cầu vẽ dendrogram với linkage cụ thể — phải áp dụng đúng min/max/avg rule khi update matrix.

### BIRCH — Scalable Hierarchical Clustering

**Vấn đề:** Agglomerative $O(n^2)$ memory cho distance matrix — không scale với $n$ lớn.

**BIRCH (Balanced Iterative Reducing and Clustering using Hierarchies — Zhang et al., 1996):** dùng **CF-tree** (Clustering Feature tree) — tóm tắt dữ liệu thành các **CF-vectors** compact.

**CF-vector:** mỗi cluster được tóm tắt bởi bộ ba:

$$CF = (N, \overrightarrow{LS}, SS)$$

- $N$: số điểm trong cluster
- $\overrightarrow{LS}$: linear sum $= \sum_{i=1}^{N} \vec{x_i}$
- $SS$: sum of squares $= \sum_{i=1}^{N} \|\vec{x_i}\|^2$

**Tính chất additive:** khi merge 2 clusters $CF_1 + CF_2$:

$$CF_{merged} = (N_1+N_2,\ \overrightarrow{LS_1}+\overrightarrow{LS_2},\ SS_1+SS_2)$$

Từ CF-vector có thể tính centroid, variance, diameter mà không cần giữ raw data:

$$\mu = \frac{\overrightarrow{LS}}{N}, \quad \sigma^2 = \frac{SS}{N} - \left\|\frac{\overrightarrow{LS}}{N}\right\|^2$$

---

## 3. Density-Based Clustering — DBSCAN

### Bối cảnh & Câu hỏi thúc đẩy

**Ester, Kriegel, Sander, Xu** (KDD 1996) đặt câu hỏi: _"Nếu clusters có hình dạng bất kỳ và data có noise, K-Means sẽ thất bại — có thể định nghĩa cluster dựa trên density thay vì distance đến centroid không?"_

DBSCAN (Density-Based Spatial Clustering of Applications with Noise) — ý tưởng cốt lõi: **cluster là vùng có density cao**, ngăn cách nhau bởi vùng density thấp. Điểm không thuộc vùng density cao nào → noise.

### Định nghĩa DBSCAN

**Parameters:** $\epsilon$ (radius), MinPts (minimum points)

**$\epsilon$-neighborhood của điểm $p$:**
$$N_\epsilon(p) = \{q \in D : d(p,q) \leq \epsilon\}$$

**Core point:** $p$ là core point nếu $|N_\epsilon(p)| \geq \text{MinPts}$

**Border point:** không phải core point nhưng nằm trong $\epsilon$-neighborhood của ít nhất 1 core point

**Noise point:** không phải core point và không nằm trong neighborhood của bất kỳ core point nào

**Directly density-reachable:** $q$ directly density-reachable từ $p$ nếu:

1. $p$ là core point
2. $q \in N_\epsilon(p)$

**Density-reachable:** chuỗi directly density-reachable từ $p$ đến $q$

**Density-connected:** $p$ và $q$ đều density-reachable từ 1 điểm $o$

**Cluster:** tập maximum các điểm density-connected với nhau.

### Ví dụ xác định Core/Border/Noise

```
Dataset 2D, ε=2, MinPts=3:

Points: A(1,1), B(1,2), C(2,2), D(3,2), E(5,5), F(5,6), G(6,5), H(9,9)

Tính |N_ε| cho mỗi điểm:

N_ε(A): d(A,B)=1✓, d(A,C)=√2≈1.41✓, d(A,D)=√5≈2.24✗
  → N_ε(A) = {A,B,C}, |N_ε(A)| = 3 ≥ 3 → CORE ✓

N_ε(B): d(B,A)=1✓, d(B,C)=1✓, d(B,D)=2✓
  → N_ε(B) = {A,B,C,D}, |N_ε(B)| = 4 ≥ 3 → CORE ✓

N_ε(C): d(C,A)=√2✓, d(C,B)=1✓, d(C,D)=1✓
  → N_ε(C) = {A,B,C,D}, |N_ε(C)| = 4 ≥ 3 → CORE ✓

N_ε(D): d(D,B)=2✓, d(D,C)=1✓, d(D,A)=√5✗
  → N_ε(D) = {B,C,D}, |N_ε(D)| = 3 ≥ 3 → CORE ✓

N_ε(E): d(E,F)=1✓, d(E,G)=√2✓
  → N_ε(E) = {E,F,G}, |N_ε(E)| = 3 ≥ 3 → CORE ✓

N_ε(F): d(F,E)=1✓, d(F,G)=√2✓
  → N_ε(F) = {E,F,G}, |N_ε(F)| = 3 ≥ 3 → CORE ✓

N_ε(G): d(G,E)=√2✓, d(G,F)=√2✓
  → N_ε(G) = {E,F,G}, |N_ε(G)| = 3 ≥ 3 → CORE ✓

N_ε(H): không có điểm nào trong ε=2
  → |N_ε(H)| = 1 < 3, không nằm trong N_ε của core point
  → NOISE ✗

Clusters:
  C₁ = {A, B, C, D}  (density-connected qua chain)
  C₂ = {E, F, G}
  Noise = {H}
```

### DBSCAN Algorithm

```
DBSCAN(D, ε, MinPts):
    label tất cả điểm là UNVISITED
    cluster_id = 0
    for each unvisited point p:
        mark p as VISITED
        N = N_ε(p)
        if |N| < MinPts:
            label p as NOISE  // có thể relabel sau
        else:
            cluster_id++
            ExpandCluster(p, N, cluster_id, ε, MinPts)

ExpandCluster(p, N, id, ε, MinPts):
    add p to cluster id
    for each point q in N:
        if q is UNVISITED:
            mark q as VISITED
            N' = N_ε(q)
            if |N'| ≥ MinPts:
                N = N ∪ N'        // expand neighborhood
        if q not yet in any cluster:
            add q to cluster id   // q có thể là border point
```

**Complexity:** $O(n \log n)$ với spatial index (R-tree, k-d tree); $O(n^2)$ không có index.

### DBSCAN vs. K-Means

```
DBSCAN tốt hơn khi:
  ✓ Clusters có hình dạng bất kỳ (non-convex, elongated)
  ✓ Số clusters k không biết trước
  ✓ Data có noise/outliers đáng kể
  ✓ Density tương đối đồng đều

K-Means tốt hơn khi:
  ✓ Clusters gần spherical/convex
  ✓ k biết trước hoặc dễ estimate
  ✓ Data sạch, ít noise
  ✓ Cần scalability cao (rất nhiều data)
  ✓ High-dimensional data (DBSCAN: curse of dimensionality)
```

### Chọn ε và MinPts

**Heuristic k-distance graph:**

```
Với mỗi điểm, tính distance đến k-th nearest neighbor (k = MinPts-1)
Sắp xếp giảm dần → plot
"Elbow" trong graph → chọn ε tại đó

MinPts: thường = 2×dim (chiều dữ liệu) hoặc tối thiểu 4
        MinPts lớn hơn → robust hơn với noise nhưng bỏ sót clusters nhỏ
```

### Hạn chế DBSCAN & OPTICS

**Hạn chế:** varying density — nếu clusters có density khác nhau, 1 cặp $(\epsilon, \text{MinPts})$ không thể phù hợp cả hai.

```
Cluster dày đặc:  cần ε nhỏ để phân tách
Cluster thưa:     cần ε lớn để connect

→ 1 global ε không work
```

**OPTICS (Ordering Points To Identify the Clustering Structure):**

OPTICS không tạo ra clustering trực tiếp mà tạo ra **reachability plot** — augmented ordering của data points encode clustering structure với **mọi** density level.

```
Khái niệm thêm:
  Core distance(p) = distance đến MinPts-th nearest neighbor
  Reachability distance(p,q) = max(core_distance(q), d(p,q))

Reachability plot: x-axis = ordered points, y-axis = reachability distance
  Valley thấp → cluster dày đặc
  Peak cao → cluster boundary hoặc noise
  → Cắt tại nhiều level để extract clusters ở nhiều density
```

---

## 4. Grid-Based & Model-Based Clustering

### Grid-Based Clustering

**Ý tưởng:** thay vì operate trên individual data points ($O(n)$ hoặc $O(n^2)$), partition không gian thành grid cells và operate trên cells ($O(\text{cells})$, độc lập với $n$).

**STING (Statistical Information Grid):**

```
Chia không gian thành hierarchical grid (như quadtree):
  Mỗi cell lưu: count, mean, std, min, max, distribution type
  Query clustering: top-down traverse grid
    - Level cao: filter cells không thỏa condition
    - Level thấp: refine candidate cells

Complexity: O(K) với K = số grid cells << n
Weakness: kết quả phụ thuộc vào grid orientation (boundary artifacts)
```

**WaveCluster:** dùng wavelet transform để identify density peaks trong nhiều resolution → không phụ thuộc grid orientation.

### EM Algorithm & Gaussian Mixture Models

**Bối cảnh:** K-Means là **hard assignment** — mỗi điểm thuộc đúng 1 cluster. Nhưng thực tế một khách hàng có thể thuộc "vừa young adults vừa budget-conscious" với mức độ khác nhau. **Soft assignment** phù hợp hơn.

**GMM (Gaussian Mixture Model):** giả định data được generate từ hỗn hợp $k$ Gaussian distributions:

$$P(x) = \sum_{j=1}^{k} \pi_j \cdot \mathcal{N}(x | \mu_j, \Sigma_j)$$

với $\pi_j$ là mixing coefficient ($\sum \pi_j = 1$), $\mu_j$ là mean, $\Sigma_j$ là covariance matrix của component $j$.

**EM Algorithm:**

```
Initialize: μⱼ, Σⱼ, πⱼ  (thường dùng K-Means init)

repeat:
  // E-step (Expectation): tính soft assignment
  for each point xᵢ, component j:
    γᵢⱼ = P(component j | xᵢ)
         = πⱼ·N(xᵢ|μⱼ,Σⱼ) / Σₗ πₗ·N(xᵢ|μₗ,Σₗ)
    // γᵢⱼ = "responsibility" của component j cho điểm i

  // M-step (Maximization): update parameters
  Nⱼ = Σᵢ γᵢⱼ           // effective number of points in j

  μⱼ = (1/Nⱼ) Σᵢ γᵢⱼ·xᵢ

  Σⱼ = (1/Nⱼ) Σᵢ γᵢⱼ·(xᵢ-μⱼ)(xᵢ-μⱼ)ᵀ

  πⱼ = Nⱼ/N

until log-likelihood không tăng đáng kể:
  L = Σᵢ log(Σⱼ πⱼ·N(xᵢ|μⱼ,Σⱼ))
```

**K-Means là trường hợp giới hạn của GMM** khi $\Sigma_j = \sigma^2 I$ (isotropic) và $\sigma \to 0$ (hard assignment).

### GMM tốt hơn K-Means khi nào?

```
GMM tốt hơn:
  ✓ Clusters có hình dạng elliptical (covariance không diagonal)
  ✓ Clusters overlap nhau (soft boundary)
  ✓ Cần probability estimate P(cluster | point), không chỉ hard label
  ✓ Clusters có kích thước và density khác nhau

K-Means tốt hơn:
  ✓ Clusters spherical và well-separated
  ✓ Cần tốc độ (GMM chậm hơn, cần invert Σ)
  ✓ Very large n (K-Means scalable hơn)
  ✓ Khi k-d mismatch: d lớn, Σⱼ ill-conditioned
```

**Visualizing GMM vs K-Means:**

```
Data: 2 overlapping elliptical clusters

K-Means:    boundary thẳng đứng ở giữa (sai)
GMM:        boundary cong theo shape của Gaussians (đúng)
            điểm gần boundary → γᵢⱼ ≈ 0.5 (uncertain)
            điểm xa boundary → γᵢⱼ ≈ 1.0 (confident)
```

---

## 5. Cluster Evaluation

### External Evaluation (so với ground truth labels)

**Jaccard Coefficient:**

$$J = \frac{TP}{TP + FP + FN}$$

với TP = cặp điểm cùng cluster trong cả predicted và ground truth; FP = cùng cluster trong predicted nhưng khác trong truth; FN = ngược lại.

**Rand Index:**

$$RI = \frac{TP + TN}{TP + TN + FP + FN}$$

TN = cặp điểm khác cluster trong cả predicted lẫn truth. Range $[0,1]$, cao hơn = tốt hơn.

**Adjusted Rand Index (ARI):** correct Rand Index for chance (expected value với random clustering):

$$ARI = \frac{RI - E[RI]}{\max(RI) - E[RI]}$$

Range $[-1, 1]$; ARI = 0 → random clustering; ARI = 1 → perfect.

**NMI (Normalized Mutual Information):**

$$NMI = \frac{2 \cdot I(C; K)}{H(C) + H(K)}$$

với $I$ là mutual information, $H$ là entropy. Range $[0,1]$, robust với số clusters khác nhau.

### Internal Evaluation (không cần ground truth)

**SSE (Within-cluster sum of squares):** đã định nghĩa ở trên. Dùng cho **Elbow method**.

**Silhouette Coefficient:**

Với mỗi điểm $i$:

$$a(i) = \frac{1}{|C_i|-1}\sum_{j \in C_i, j \neq i} d(i,j) \quad \text{(mean intra-cluster distance)}$$

$$b(i) = \min_{k \neq C_i} \frac{1}{|C_k|}\sum_{j \in C_k} d(i,j) \quad \text{(mean distance to nearest other cluster)}$$

$$s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))}$$

**Đọc kết quả:**

```
s(i) ≈ +1: điểm nằm sâu trong cluster đúng (a << b)
s(i) ≈  0: điểm nằm ở biên giữa 2 clusters
s(i) ≈ -1: điểm có thể bị assign sai cluster (a >> b)

Mean silhouette score của toàn bộ clustering:
  > 0.7: strong structure
  > 0.5: reasonable structure
  > 0.25: weak structure
  < 0.25: may be artificial
```

**Ví dụ tính silhouette:**

```
Clusters: C₁={A,B,C}, C₂={D,E}
Distances:
  a(A) = mean(d(A,B), d(A,C)) = mean(1, √2) = mean(1, 1.41) = 1.21
  b(A) = mean distance từ A đến C₂ = mean(d(A,D), d(A,E))
       = mean(√13, √20) = mean(3.61, 4.47) = 4.04
  s(A) = (4.04 - 1.21)/max(4.04, 1.21) = 2.83/4.04 = 0.70
```

**Davies-Bouldin Index:**

$$DB = \frac{1}{k}\sum_{i=1}^{k} \max_{j \neq i} \frac{\sigma_i + \sigma_j}{d(\mu_i, \mu_j)}$$

với $\sigma_i$ là average distance từ các điểm trong $C_i$ đến centroid $\mu_i$. **Thấp hơn = tốt hơn** (clusters compact và separated).

### Chọn K — Elbow Method & Gap Statistic

**Elbow Method:**

```
Plot SSE vs. k:

SSE ↓
     *
       *
         *
           *  ← elbow
               * * * * *  (diminishing returns)
     ──────────────────→ k
     1  2  3  4  5  6  7

Chọn k tại "elbow" — điểm SSE giảm đột ngột hơn bắt đầu giảm chậm
Vấn đề: elbow không phải lúc nào cũng rõ ràng
```

**Gap Statistic (Tibshirani et al., 2001):**

$$\text{Gap}(k) = E^*[\log SSE_{\text{random}}(k)] - \log SSE_{\text{data}}(k)$$

So sánh SSE của data với SSE của random (uniform) data tại cùng $k$. Chọn $k$ nhỏ nhất sao cho $\text{Gap}(k) \geq \text{Gap}(k+1) - s_{k+1}$ (với $s$ là standard error).

### Modern Clustering Methods

**HDBSCAN (Hierarchical DBSCAN):**

```
Improvements over DBSCAN:
  1. Định nghĩa mutual reachability distance:
     d_mreach(p,q) = max(core_dist(p), core_dist(q), d(p,q))
  2. Xây minimum spanning tree trên mutual reachability graph
  3. Extract hierarchy bằng cách loại bỏ edges từ lớn → nhỏ
  4. Condense hierarchy → chọn clusters bền vững (persistent)

→ Handle varying density tốt hơn DBSCAN
→ Chỉ 1 parameter: min_cluster_size
→ Soft clustering (probability membership)
```

**Spectral Clustering:**

```
Ý tưởng: transform data sang không gian graph Laplacian
  1. Xây similarity graph W (Gaussian kernel giữa mọi cặp điểm)
  2. Tính normalized Laplacian L = D⁻¹/²(D-W)D⁻¹/²
  3. Tính k eigenvectors nhỏ nhất của L → embedding
  4. Chạy K-Means trên embedding

→ Phát hiện clusters non-convex (two moons, rings)
→ Tốt khi clusters có structure graph rõ ràng
→ Expensive: O(n³) cho eigendecomposition
```

**Deep Clustering:**

```
DEC (Deep Embedded Clustering, 2016):
  1. Pretrain autoencoder để học low-dim representation
  2. Initialize clusters bằng K-Means trong latent space
  3. Jointly optimize: reconstruction loss + clustering loss
     → representation dần "cluster-friendly"

SCAN (2020): self-supervised + contrastive clustering
→ State-of-the-art trên image clustering benchmarks
```

---

## Bài tập tổng hợp — K-Means + Silhouette

**Đề:** Cho 6 điểm 1D: $\{1, 2, 4, 5, 8, 9\}$, $k=2$, init $\mu_1=1, \mu_2=9$.

**Iteration 1:**

```
Assign:
  d(1,μ₁=1)=0, d(1,μ₂=9)=8 → C₁
  d(2,μ₁=1)=1, d(2,μ₂=9)=7 → C₁
  d(4,μ₁=1)=3, d(4,μ₂=9)=5 → C₁
  d(5,μ₁=1)=4, d(5,μ₂=9)=4 → tie → C₁ (hoặc C₂, tùy convention)
  d(8,μ₁=1)=7, d(8,μ₂=9)=1 → C₂
  d(9,μ₁=1)=8, d(9,μ₂=9)=0 → C₂

C₁={1,2,4,5}, C₂={8,9}

Update:
  μ₁ = (1+2+4+5)/4 = 3.0
  μ₂ = (8+9)/2 = 8.5
```

**Iteration 2:**

```
Assign:
  d(1,3.0)=2, d(1,8.5)=7.5 → C₁
  d(2,3.0)=1, d(2,8.5)=6.5 → C₁
  d(4,3.0)=1, d(4,8.5)=4.5 → C₁
  d(5,3.0)=2, d(5,8.5)=3.5 → C₁
  d(8,3.0)=5, d(8,8.5)=0.5 → C₂
  d(9,3.0)=6, d(9,8.5)=0.5 → C₂

C₁={1,2,4,5}, C₂={8,9} ← không thay đổi → CONVERGED

μ₁=3.0, μ₂=8.5

SSE₁ = (1-3)²+(2-3)²+(4-3)²+(5-3)² = 4+1+1+4 = 10
SSE₂ = (8-8.5)²+(9-8.5)² = 0.25+0.25 = 0.5
Total SSE = 10.5
```

**Tính Silhouette cho điểm $x=5$:**

```
C₁={1,2,4,5}: a(5) = mean(|5-1|,|5-2|,|5-4|) = mean(4,3,1) = 2.67

C₂={8,9}: b(5) = mean(|5-8|,|5-9|) = mean(3,4) = 3.5

s(5) = (3.5 - 2.67)/max(3.5, 2.67) = 0.83/3.5 = 0.237
→ Điểm 5 gần boundary (silhouette thấp — có thể xem xét đưa sang C₂)
```

---

## Checklist ôn thi Chương 10

```
□ K-Means: assign → update centroid → repeat; hội tụ khi SSE không giảm
□ Tính SSE tay sau mỗi iteration
□ K-Medoids: medoid phải là actual data point; robust với outlier
□ Vẽ dendrogram với single/complete/average linkage từ distance matrix
□ Single-link: dùng MIN; Complete-link: dùng MAX khi update matrix
□ DBSCAN: phân loại đúng core/border/noise với ε và MinPts cho trước
□ Border point: không phải core nhưng trong N_ε của core point
□ DBSCAN tốt với non-convex; K-Means tốt với spherical, k đã biết
□ EM/GMM: E-step tính γᵢⱼ (soft assignment); M-step update μ,Σ,π
□ Silhouette: s(i) = (b-a)/max(a,b); +1=tốt, 0=boundary, -1=sai cluster
□ Elbow method: plot SSE vs k, chọn điểm "gãy"
□ External metrics: Rand Index, ARI, NMI (cần ground truth)
□ Internal metrics: SSE, Silhouette, Davies-Bouldin (không cần ground truth)
□ HDBSCAN: giải quyết varying density của DBSCAN
```

---

**TL;DR**

K-Means minimize SSE bằng assign–update iteration, hội tụ guaranteed nhưng chỉ local optimum — nhạy với init (K-Means++ fix) và outliers (K-Medoids fix), không work với non-convex clusters. Hierarchical clustering tạo dendrogram không cần specify $k$; single-link dùng MIN distance (chain effect), complete-link dùng MAX (compact clusters), Ward minimize SSE tăng thêm. DBSCAN định nghĩa cluster qua density: core point có $\geq$ MinPts neighbors trong $\epsilon$, border point nằm trong neighborhood của core, còn lại là noise — tốt với arbitrary shapes nhưng fail với varying density (HDBSCAN giải quyết). GMM + EM là soft-assignment generalization của K-Means: E-step tính responsibility $\gamma_{ij}$, M-step update $\mu, \Sigma, \pi$ — tốt hơn K-Means với elliptical/overlapping clusters. Silhouette $s(i) = (b-a)/\max(a,b)$: gần $+1$ = assigned đúng cluster, gần $-1$ = có thể assigned sai — là internal metric không cần ground truth. Elbow method chọn $k$ tại điểm SSE bắt đầu giảm chậm.

# Chương 12: Outlier Detection

---

## 1. Statistical Approaches

### Bối cảnh lịch sử & Câu hỏi thúc đẩy

Outlier detection có lịch sử lâu dài nhất trong tất cả các nhánh data mining — **Francis Galton** và **Karl Pearson** cuối thế kỷ 19 đã nhận ra rằng một số quan sát "bất thường" trong dữ liệu sinh học có thể là lỗi đo đạc hoặc hiện tượng thực sự hiếm gặp. Câu hỏi nền tảng: _làm sao phân biệt "điểm dữ liệu thú vị và hiếm" với "lỗi đo đạc"?_

Ứng dụng thúc đẩy research hiện đại:

- **1990s:** credit card fraud detection tại ngân hàng lớn — cần real-time detection
- **2000s:** network intrusion detection (DARPA KDD Cup 1999)
- **2010s:** predictive maintenance trong công nghiệp, anomaly detection trong SCADA/ICS

Ba paradigm chính: _"Outlier là điểm nằm xa distribution thống kê" (statistical) → "Outlier là điểm xa hàng xóm nhất" (distance-based) → "Outlier là điểm trong vùng thưa thớt hơn hàng xóm" (density-based)"._

### Univariate Statistical Methods

**Z-score (Standard Score):**

$$z_i = \frac{x_i - \bar{x}}{\sigma}$$

Ngưỡng thông thường: $|z| > 3$ → outlier (với Gaussian distribution, $P(|z|>3) \approx 0.3\%$).

```
Dataset: 2, 3, 4, 5, 6, 7, 8, 100
mean = 16.875, σ = 33.08

z(100) = (100 - 16.875)/33.08 = 2.51  → borderline
z(2)   = (2 - 16.875)/33.08  = -0.45  → inlier

Vấn đề: outlier 100 kéo mean lên, phình σ → z(100) = 2.51 < 3
→ Outlier "che giấu" chính nó bằng cách distort mean/σ
```

**IQR method** (robust hơn z-score, đã trình bày Chương 2):

$$\text{Outlier nếu } x < Q_1 - 1.5 \cdot IQR \text{ hoặc } x > Q_3 + 1.5 \cdot IQR$$

IQR không bị distort bởi outlier vì Q1/Q3 là order statistics.

**Grubbs Test** (cho single outlier trong Gaussian distribution):

$$G = \frac{\max_i |x_i - \bar{x}|}{s}$$

So sánh $G$ với critical value $G_{\text{crit}}(n, \alpha)$ từ bảng. Chỉ detect **1 outlier tại một thời điểm** — phải apply iteratively nếu muốn detect nhiều outliers.

### Multivariate: Mahalanobis Distance

**Vấn đề của Euclidean với multivariate data:** Euclidean distance không tính đến correlation giữa features hay scale khác nhau của các chiều.

**Mahalanobis distance:**

$$d_{\text{Maha}}(x, \mu) = \sqrt{(x-\mu)^T \Sigma^{-1} (x-\mu)}$$

với $\mu$ là mean vector, $\Sigma$ là covariance matrix của dataset.

**Tại sao Mahalanobis tốt hơn Euclidean cho outlier detection:**

```
Feature 1 (income): range [20K, 200K]  → std = 50K
Feature 2 (age):    range [18, 80]     → std = 15

Euclidean: income dominated distance (large scale)
Mahalanobis: normalize theo Σ → scale-invariant

Thêm: nếu income và age correlated (người lớn tuổi → thu nhập cao)
  Euclidean: (age=60, income=200K) có thể trông xa
  Mahalanobis: (age=60, income=200K) bình thường vì follow correlation
               (age=20, income=200K) là outlier vì break correlation
```

**Geometric intuition:** Mahalanobis distance = Euclidean distance sau khi transform data thành **unit sphere** (whitening transform $\Sigma^{-1/2}(x-\mu)$).

**Ví dụ tính tay:**

```
Data 2D: 3 điểm {(1,1), (2,3), (5,2)}
μ = (8/3, 2) = (2.67, 2)

Covariance matrix Σ:
  Σ₁₁ = var(x) = [(1-2.67)²+(2-2.67)²+(5-2.67)²]/3
               = [2.79+0.45+5.43]/3 = 2.89
  Σ₂₂ = var(y) = [(1-2)²+(3-2)²+(2-2)²]/3 = 0.67
  Σ₁₂ = cov(x,y) = [(1-2.67)(1-2)+(2-2.67)(3-2)+(5-2.67)(2-2)]/3
                  = [1.67-0.67+0]/3 = 0.33

Σ = [[2.89, 0.33],
     [0.33, 0.67]]

Σ⁻¹ ≈ [[0.358, -0.176],
        [-0.176, 1.544]]

d_Maha((5,2), μ=(2.67,2)):
  diff = (5-2.67, 2-2) = (2.33, 0)
  d² = [2.33, 0] × Σ⁻¹ × [2.33, 0]ᵀ
     = [2.33×0.358 + 0×(-0.176), 2.33×(-0.176) + 0×1.544] · [2.33, 0]ᵀ
     = [0.834, -0.410] · [2.33, 0]ᵀ
     = 0.834×2.33 + (-0.410)×0 = 1.943
  d_Maha = √1.943 ≈ 1.39
```

### Masking & Swamping Effects

**Masking effect:** nhiều outliers cùng tồn tại → chúng kéo mean/σ về phía mình → mỗi outlier đơn lẻ trông ít extreme hơn → outliers "che giấu" lẫn nhau.

```
Ví dụ: normal data ~ N(0,1), thêm 3 outliers tại {50, 51, 52}
mean dịch về phía outliers, σ tăng lớn
→ z(50) = (50 - mean_distorted)/σ_distorted  nhỏ hơn ngưỡng 3
→ Outliers bị MASKED
```

**Swamping effect:** outliers kéo mean/σ xa data thực → một số inliers (điểm bình thường) trông extreme so với distribution ước tính → falsely flagged là outlier.

```
Giải pháp cho cả hai: dùng ROBUST estimators
  - Median thay vì mean
  - MAD (Median Absolute Deviation) thay vì σ
    MAD = median(|xᵢ - median(x)|)
  - Modified z-score: Mz = 0.6745·(xᵢ - median)/MAD
  - Minimum Covariance Determinant (MCD) thay vì Σ
```

> **Bẫy đề thi #1:** Đề cho dataset có nhiều outliers và hỏi tại sao z-score không detect được — trả lời: **masking effect** làm distort mean và σ. Giải pháp: dùng robust statistics (median, MAD) hoặc chuyển sang distance/density-based methods.

### Parametric vs. Non-parametric

|             | Parametric                          | Non-parametric                    |
| ----------- | ----------------------------------- | --------------------------------- |
| Assumption  | Gaussian (hoặc distribution cụ thể) | Không assume distribution         |
| Methods     | z-score, Grubbs, Mahalanobis        | IQR, KDE, rank-based              |
| Khi nào tốt | Data thực sự Gaussian               | Distribution unknown/non-Gaussian |
| Hạn chế     | Fail với heavy-tailed, multimodal   | Cần nhiều data hơn                |

---

## 2. Distance-Based Outlier Detection

### Bối cảnh & Định nghĩa

**Knorr & Ng (1998)** tại UBC đề xuất framework distance-based outlier detection — tổng quát hơn statistical approaches vì không cần assume distribution.

**$DB(p, D)$-outlier:** điểm $o$ là outlier nếu ít nhất tỷ lệ $p$ số điểm trong dataset cách $o$ một khoảng $> D$:

$$|\{x \in D : d(o, x) \leq D\}| < (1-p) \cdot |D|$$

Tương đương: $o$ là outlier nếu **ít hơn $(1-p) \cdot n$ điểm** nằm trong neighborhood bán kính $D$ của $o$.

**Ví dụ:** $DB(0.99, 100\text{m})$-outlier nghĩa là ít hơn 1% số điểm nằm trong vòng 100m của $o$ — tức 99% điểm còn lại đều xa hơn 100m.

### Algorithms

**Naive Nested-Loop:** $O(n^2)$

```
for each point o ∈ D:
    count = 0
    for each point x ∈ D, x ≠ o:
        if d(o, x) ≤ D:
            count++
    if count < (1-p)·n:
        output o as outlier
```

**Index-based algorithm:** dùng spatial index (R-tree, k-d tree) để query $N_D(o)$ nhanh hơn → $O(n \cdot k)$ với $k$ = kích thước trung bình của neighborhood.

**Cell-based algorithm:** chia không gian thành grid cells với edge $= D/\sqrt{d}$ (đảm bảo 2 điểm cùng cell thì $d < D$):

```
Cell property: nếu total count trong cell và các cells lân cận (2 layers) < (1-p)·n
→ tất cả điểm trong cell đều là outlier (prune cả cell, không kiểm tra từng điểm)

Complexity: O(n) average case (với uniform distribution)
Weakness: curse of dimensionality — số cells tăng theo d^dimension
```

### Hạn chế của Distance-Based

**Global threshold vấn đề:**

```
Dataset có 2 vùng mật độ khác nhau:
  Cluster dày đặc: 1000 điểm trong không gian nhỏ
  Cluster thưa:    20 điểm trong không gian lớn

Với D cố định:
  - D nhỏ: điểm biên của cluster thưa bị flagged là outlier (false positive)
  - D lớn: outlier thực sự trong cluster dày đặc không bị detect (false negative)

→ Không có 1 ngưỡng D nào phù hợp cho cả hai vùng
→ Cần so sánh LOCAL density → LOF
```

---

## 3. Density-Based: LOF

### Bối cảnh & Câu hỏi thúc đẩy

**Breunig, Kriegel, Ng, Sander (SIGMOD 2000)** nhận ra rằng "outlier" là khái niệm **relative to local context**: một điểm có thể bình thường trong vùng thưa thớt nhưng là outlier trong vùng dày đặc. LOF (Local Outlier Factor) đo mức độ bất thường của một điểm **so với hàng xóm của nó**, không phải so với toàn bộ dataset.

### Định nghĩa từng bước

**$k$-distance của điểm $p$:** distance từ $p$ đến điểm hàng xóm thứ $k$ (k-th nearest neighbor):

$$k\text{-dist}(p) = d(p, o_k)$$

với $o_k$ là điểm thứ $k$ xa nhất trong số $k$ nearest neighbors của $p$.

**$k$-neighborhood $N_k(p)$:** tập các điểm trong $k$-distance của $p$ — **có thể có nhiều hơn $k$ điểm** nếu có tie (nhiều điểm cùng distance):

$$N_k(p) = \{o : d(p,o) \leq k\text{-dist}(p)\}$$

**Reachability distance** (tránh statistical instability khi 2 điểm quá gần nhau):

$$\text{reach-dist}_k(p, o) = \max(k\text{-dist}(o),\ d(p, o))$$

Nếu $p$ nằm trong $k$-neighborhood của $o$ → dùng $k\text{-dist}(o)$ thay vì distance thực (smooth out noise với điểm rất gần nhau).

**Local Reachability Density (lrd):** nghịch đảo của mean reachability distance từ $p$ đến các hàng xóm:

$$\text{lrd}_k(p) = \frac{|N_k(p)|}{\sum_{o \in N_k(p)} \text{reach-dist}_k(p, o)}$$

$\text{lrd}$ cao → $p$ nằm trong vùng dày đặc (neighbors gần). $\text{lrd}$ thấp → $p$ nằm trong vùng thưa.

**LOF score:**

$$\text{LOF}_k(p) = \frac{\sum_{o \in N_k(p)} \frac{\text{lrd}_k(o)}{\text{lrd}_k(p)}}{|N_k(p)|} = \frac{\overline{\text{lrd}_k(N_k(p))}}{\text{lrd}_k(p)}$$

**Đọc kết quả:**

```
LOF(p) ≈ 1:  lrd(p) ≈ lrd(neighbors) → p normal, tương tự density với hàng xóm
LOF(p) >> 1: lrd(p) << lrd(neighbors) → p ở vùng thưa hơn hàng xóm → OUTLIER
LOF(p) < 1:  lrd(p) > lrd(neighbors) → p ở vùng dày đặc hơn hàng xóm → inlier
```

### Ví dụ tính LOF tay đầy đủ ($k=2$)

**Dataset 1D:** $A=1,\ B=2,\ C=3,\ D=10,\ E=11$

**Bước 1 — Tính $k$-distance ($k=2$):**

```
2-dist(A): 2 nearest neighbors = B(d=1), C(d=2) → 2-dist(A) = 2
2-dist(B): 2 nearest = A(d=1), C(d=1) → 2-dist(B) = 1
2-dist(C): 2 nearest = B(d=1), A(d=2) hoặc B(d=1),D(d=7)
           → sorted: B(1), A(2) → 2-dist(C) = 2
           N₂(C) = {B, A}  (chọn 2 nearest)
2-dist(D): 2 nearest = E(d=1), C(d=7) → 2-dist(D) = 7
2-dist(E): 2 nearest = D(d=1), C(d=8) → 2-dist(E) = 8
```

**Bước 2 — Tính $N_k(p)$:**

```
N₂(A) = {B, C}   (2 nearest: B@1, C@2)
N₂(B) = {A, C}   (tie: A@1, C@1 — cả hai trong 2-dist=1)
N₂(C) = {B, A}   (B@1, A@2) — chú ý: D@7 xa hơn
N₂(D) = {E, C}   (E@1, C@7)
N₂(E) = {D, C}   (D@1, C@8)
```

**Bước 3 — Tính reach-dist:**

```
reach-dist₂(A, B) = max(2-dist(B), d(A,B)) = max(1, 1) = 1
reach-dist₂(A, C) = max(2-dist(C), d(A,C)) = max(2, 2) = 2

reach-dist₂(B, A) = max(2-dist(A), d(B,A)) = max(2, 1) = 2
reach-dist₂(B, C) = max(2-dist(C), d(B,C)) = max(2, 1) = 2

reach-dist₂(C, B) = max(2-dist(B), d(C,B)) = max(1, 1) = 1
reach-dist₂(C, A) = max(2-dist(A), d(C,A)) = max(2, 2) = 2

reach-dist₂(D, E) = max(2-dist(E), d(D,E)) = max(8, 1) = 8
reach-dist₂(D, C) = max(2-dist(C), d(D,C)) = max(2, 7) = 7

reach-dist₂(E, D) = max(2-dist(D), d(E,D)) = max(7, 1) = 7
reach-dist₂(E, C) = max(2-dist(C), d(E,C)) = max(2, 8) = 8
```

**Bước 4 — Tính lrd:**

```
lrd₂(A) = |N₂(A)| / Σ reach-dist₂(A, o)
         = 2 / (reach-dist(A,B) + reach-dist(A,C))
         = 2 / (1 + 2) = 2/3 ≈ 0.667

lrd₂(B) = 2 / (reach-dist(B,A) + reach-dist(B,C))
         = 2 / (2 + 2) = 2/4 = 0.5

lrd₂(C) = 2 / (reach-dist(C,B) + reach-dist(C,A))
         = 2 / (1 + 2) = 2/3 ≈ 0.667

lrd₂(D) = 2 / (reach-dist(D,E) + reach-dist(D,C))
         = 2 / (8 + 7) = 2/15 ≈ 0.133

lrd₂(E) = 2 / (reach-dist(E,D) + reach-dist(E,C))
         = 2 / (7 + 8) = 2/15 ≈ 0.133
```

**Bước 5 — Tính LOF:**

```
LOF₂(A) = [lrd(B)/lrd(A) + lrd(C)/lrd(A)] / 2
         = [(0.5/0.667) + (0.667/0.667)] / 2
         = [0.75 + 1.0] / 2 = 0.875
         → LOF < 1: A ở vùng dày hơn hàng xóm → inlier ✓

LOF₂(B) = [lrd(A)/lrd(B) + lrd(C)/lrd(B)] / 2
         = [(0.667/0.5) + (0.667/0.5)] / 2
         = [1.333 + 1.333] / 2 = 1.333
         → LOF > 1 nhưng không quá cao → borderline

LOF₂(C) = [lrd(B)/lrd(C) + lrd(A)/lrd(C)] / 2
         = [(0.5/0.667) + (0.667/0.667)] / 2
         = [0.75 + 1.0] / 2 = 0.875
         → Inlier ✓

LOF₂(D) = [lrd(E)/lrd(D) + lrd(C)/lrd(D)] / 2
         = [(0.133/0.133) + (0.667/0.133)] / 2
         = [1.0 + 5.01] / 2 = 3.005
         → LOF >> 1: D ở vùng thưa hơn hàng xóm → OUTLIER ✓

LOF₂(E) = [lrd(D)/lrd(E) + lrd(C)/lrd(E)] / 2
         = [(0.133/0.133) + (0.667/0.133)] / 2
         = [1.0 + 5.01] / 2 = 3.005
         → OUTLIER ✓
```

**Nhận xét:** D và E là outlier (LOF ≈ 3) vì mặc dù D và E gần nhau (cluster nhỏ 2 điểm), nhưng lrd của neighbor C (thuộc cluster dày ABC) cao hơn nhiều lrd của D và E.

### Tại sao LOF tốt hơn global distance-based với varying density?

```
Global distance threshold D:
          ●●●●●●●         ●  ●
          dense           sparse
  ←D→

  D nhỏ: outlier ● xa cluster thưa không bị detect
  D lớn: biên cluster dày bị false positive

LOF: so sánh LOCAL:
  Điểm trong cluster dày: lrd cao, hàng xóm cũng lrd cao → LOF ≈ 1
  Điểm trong cluster thưa: lrd thấp, nhưng hàng xóm cũng lrd thấp → LOF ≈ 1
  Điểm cô lập thực sự: lrd rất thấp, nhưng neighbors (từ cluster dày) có lrd cao → LOF >> 1
```

---

## 4. Classification-Based & Clustering-Based

### One-Class SVM

**Bối cảnh:** trong nhiều ứng dụng, chỉ có dữ liệu "normal" (positive class), không có labeled anomalies. One-class SVM (Schölkopf et al., 2001) train **chỉ trên normal data** để học boundary bao quanh vùng normal.

**Ý tưởng:** tìm hyperplane trong feature space (qua kernel) tách tối đa dữ liệu normal khỏi origin:

$$\min_{w, \xi, \rho} \frac{1}{2}\|w\|^2 + \frac{1}{\nu n}\sum_i \xi_i - \rho$$
$$\text{s.t. } w \cdot \phi(x_i) \geq \rho - \xi_i, \quad \xi_i \geq 0$$

$\nu \in (0,1)$: upper bound trên fraction of outliers trong training data (hyperparameter).

```
Decision function: f(x) = sign(w·φ(x) - ρ)
  f(x) = +1 → normal (inside boundary)
  f(x) = -1 → outlier (outside boundary)

Kernel trick: dùng RBF kernel thường xuyên nhất
  K(x,x') = exp(-γ||x-x'||²)
```

**Hạn chế:** cần tune $\nu$ và kernel hyperparameter; không interpretable; chậm với $n$ lớn.

### Isolation Forest

**Liu, Ting & Zhou (2008)** — ý tưởng brilliant và counterintuitive: thay vì _đo_ outlier là điểm xa nhất, hỏi _"điểm nào dễ bị isolate nhất?"_

**Nguyên lý:**

```
Outlier: ít, khác biệt, nằm ở vùng thưa
→ Cần ÍT random splits để isolate chúng

Inlier: nhiều, tương đồng, nằm ở vùng dày đặc
→ Cần NHIỀU random splits để isolate chúng
```

**Algorithm:**

```
Build Isolation Forest:
  for t = 1 to T:   // T = số trees (thường 100)
    sample ψ điểm ngẫu nhiên từ D (subsampling, thường ψ=256)
    iTree_t = build_isolation_tree(sample, height_limit=log₂ψ)

Build one Isolation Tree:
  IsolationTree(X, height_limit):
    if |X| = 1 hoặc height = height_limit:
        return leaf với size |X|
    q = random feature (attribute)
    p = random split value trong [min(X_q), max(X_q)]
    X_left  = {x ∈ X : x_q < p}
    X_right = {x ∈ X : x_q ≥ p}
    return Node(q, p, IsolationTree(X_left), IsolationTree(X_right))

Score điểm x:
  h(x) = mean path length qua T trees (từ root đến leaf của x)
  c(n) = 2·H(n-1) - 2(n-1)/n   // expected path length với BST size n
  s(x, n) = 2^(-E[h(x)]/c(n))

  s → 1:   path ngắn → isolated nhanh → OUTLIER
  s → 0.5: average → normal
  s → 0:   path dài → khó isolate → strong inlier
```

**Ví dụ minh họa:**

```
1D data: {1, 2, 3, 4, 5, 50}

Random split attempts để isolate điểm 50:
  Split 1: p=25 → {1..5} vs {50} ← isolated ngay lần 1!
  Path length = 1

Random split attempts để isolate điểm 3:
  Split 1: p=30 → {1..5,3} không isolate 3
  Split 2: p=2 → {1,2} vs {3,4,5}
  Split 3: p=3.5 → {3} vs {4,5}
  Path length = 3

→ 50 isolated với path=1 << 3=normal → 50 là outlier ✓
```

**Ưu điểm Isolation Forest:**

- $O(n \log n)$ training, $O(\log n)$ scoring — **rất nhanh**
- Không cần distance computation
- Hiệu quả với high-dimensional data
- Không cần assume distribution
- Subsampling thực ra giúp: $\psi = 256$ thường đủ, training nhỏ gọn

### Clustering-Based Outlier Detection

**Approach 1 — Điểm xa centroid:**

```
for each cluster Cᵢ:
    μᵢ = centroid
    σᵢ = std deviation (intra-cluster distances)
    for each point x ∈ Cᵢ:
        if d(x, μᵢ) > threshold × σᵢ:
            flag x as outlier
```

**Approach 2 — Cluster quá nhỏ:**

```
Sau khi chạy K-Means hoặc DBSCAN:
  if |Cᵢ| < min_cluster_size:
      tất cả điểm trong Cᵢ → outlier candidates

Cụ thể với DBSCAN: noise points (không thuộc cluster nào) → outlier
```

**Approach 3 — Thay đổi cluster structure khi xóa điểm:**

Nếu xóa điểm $x$ làm SSE giảm nhiều → $x$ là outlier (nó kéo centroid xa dữ liệu còn lại).

**So sánh 4 paradigms:**

| Method           | Assumption             | Complexity        | Varying density | Interpretability |
| ---------------- | ---------------------- | ----------------- | --------------- | ---------------- |
| Statistical      | Known distribution     | $O(n)$            | Kém             | Tốt (z-score)    |
| Distance-based   | Global threshold D     | $O(n^2)$          | Kém             | Tốt              |
| LOF              | Local density          | $O(n \cdot k)$    | **Tốt**         | Trung bình       |
| Isolation Forest | Isolatability          | $O(n \log n)$     | Tốt             | Kém              |
| One-class SVM    | Margin in kernel space | $O(n^2)$–$O(n^3)$ | Tốt             | Kém              |
| Clustering-based | Cluster structure      | $O(nk)$           | Trung bình      | Tốt              |

---

## 5. Contextual, Collective & High-Dimensional Outliers

### Contextual Outliers

**Định nghĩa:** điểm bình thường trong một context nhưng bất thường trong context hiện tại.

```
Cấu trúc: mỗi điểm dữ liệu có:
  - Contextual attributes: định nghĩa context (time, location, user)
  - Behavioral attributes: giá trị cần evaluate

Ví dụ 1 — Nhiệt độ:
  x = 25°C
  Context: tháng 7 (mùa hè Hà Nội) → BÌNH THƯỜNG
  Context: tháng 1 (mùa đông Hà Nội) → OUTLIER

Ví dụ 2 — Giao dịch ngân hàng:
  x = rút 50 triệu VND
  Context: chủ tài khoản là doanh nghiệp → BÌNH THƯỜNG
  Context: tài khoản cá nhân thu nhập trung bình → OUTLIER

Ví dụ 3 — Network traffic:
  x = 10GB download
  Context: data center server → BÌNH THƯỜNG
  Context: laptop cá nhân, 2 giờ sáng → OUTLIER
```

**Detection approach:**

```
1. Xác định contextual attributes (time, location, user_type)
2. Group data theo context
3. Apply outlier detection WITHIN each context group
   thay vì toàn bộ dataset

Hoặc: học mô hình P(behavioral | contextual)
      x là outlier nếu behavioral value bất thường
      given contextual attributes
```

### Collective Outliers

**Định nghĩa:** nhóm các điểm cùng nhau là outlier, mặc dù từng điểm riêng lẻ là bình thường.

```
Ví dụ 1 — ECG time series:
  Từng heartbeat bình thường (shape OK)
  Nhưng chuỗi 10 beats liên tiếp với interval ngắn bất thường
  → Collective outlier: arrhythmia episode

Ví dụ 2 — Network intrusion:
  Mỗi packet HTTP request trông bình thường
  Nhưng 10,000 requests/second từ cùng IP → DDoS attack
  → Collective outlier cần temporal/spatial aggregation

Ví dụ 3 — Fraud ring:
  Từng giao dịch nhỏ (dưới ngưỡng alert)
  Nhưng nhiều tài khoản liên quan mua hàng coordinated trong 1 giờ
  → Cần graph-based detection
```

**Detection:** không thể detect bằng point-wise methods. Cần:

- Temporal pattern: sliding window + sequence analysis
- Spatial pattern: cluster analysis trên region
- Graph-based: community detection cho fraud rings

### High-Dimensional Outlier Detection

**Curse of dimensionality cho outlier detection:**

```
Khi d lớn:
  - Mọi điểm đều "xa nhau" → distance mất discriminative power
  - Mọi điểm trở thành outlier theo global distance
  - LOF: k-distance lớn, tất cả lrd tương tự nhau
  - Isolation Forest: splits random → khó capture structure

Ví dụ: d=1000, n=1000
  Average distance ≈ √d × unit → tất cả gần nhau như nhau
  Ratio max/min distance → 1 khi d → ∞
```

**Subspace Outlier Detection:**

```
Ý tưởng: outlier có thể chỉ bất thường trong một SUBSPACE features
  (không phải toàn bộ d dimensions)

Ví dụ: bệnh nhân bình thường về height/weight
       nhưng bất thường về (blood_pressure, cholesterol) subspace

Approaches:
  1. Feature selection: chọn relevant subspace trước
  2. Grid-based subspace outlier (SOD):
     - Project data lên all 2D subspaces
     - Detect outlier trong từng projection
     - Combine across projections
  3. HiCS (High-Contrast Subspaces):
     tìm subspaces có statistical contrast cao nhất
```

### Autoencoder-Based Anomaly Detection

**Kiến trúc:**

```
Input x (d-dim)
    ↓ Encoder
    z (bottleneck, k-dim, k << d)
    ↓ Decoder
    x̂ (reconstruction, d-dim)

Train: minimize reconstruction error ||x - x̂||² trên NORMAL data

Anomaly score = reconstruction error:
  Normal point:  autoencoder đã học pattern → x̂ ≈ x → error nhỏ
  Anomaly:       pattern lạ, encoder/decoder không represent được
                 → x̂ ≠ x → error LỚN → outlier flagged
```

**Ưu điểm:**

- Học complex non-linear patterns
- Work với image, time-series, text (với appropriate architecture)
- Không cần labeled anomalies

**Variants:**

```
VAE (Variational Autoencoder):
  Latent space z ~ N(0,I)
  Anomaly score = reconstruction loss + KL divergence
  → Probabilistic outlier score

LSTM Autoencoder (time-series):
  Encoder/Decoder là LSTM → capture temporal dependencies
  Tốt cho: sensor data, ECG, network traffic time-series

[Relevant với thesis của bạn về SWaT dataset!]
```

### SHAP-Explained Outliers

```
Vấn đề: Isolation Forest, Autoencoder cho outlier score nhưng
         không giải thích TẠI SAO điểm đó là outlier

SHAP (SHapley Additive exPlanations) áp dụng cho outlier:
  For outlier point x với score S(x):
    φᵢ = SHAP value của feature i
    S(x) = baseline + Σᵢ φᵢ

    φᵢ lớn dương → feature i đóng góp nhiều vào outlier score
    φᵢ ≈ 0       → feature i không relevant

Ví dụ output:
  Point x là outlier (score=0.95)
  SHAP explanation:
    pressure: +0.4    ← feature này bất thường nhất
    temperature: +0.3
    flow_rate: +0.2
    pH: +0.05

→ Giải thích được: điểm này outlier vì pressure VÀ temperature
  bất thường đồng thời — collective feature outlier
```

---

## So sánh tổng hợp các phương pháp

**Khi nào dùng gì:**

```
Biết distribution của data:
  → Statistical (z-score, Mahalanobis)
  → Nếu Gaussian: z-score; non-Gaussian: IQR/MAD

Data có varying density (clusters dày thưa khác nhau):
  → LOF hoặc HDBSCAN

Data rất lớn, cần tốc độ:
  → Isolation Forest (O(n log n), parallelizable)

Chỉ có normal data, không có labeled anomalies:
  → One-class SVM (medium n)
  → Autoencoder (large n, complex patterns)

Cần interpretability (giải thích được tại sao):
  → Statistical + z-score
  → Isolation Forest + SHAP
  → Clustering-based (điểm xa centroid)

High-dimensional (d > 50):
  → Isolation Forest (robust hơn LOF)
  → Subspace methods
  → Autoencoder (dimensionality reduction implicit)

Time-series / Contextual:
  → LSTM Autoencoder
  → Context-specific statistical methods

Graph/Network data:
  → Graph-based: community outlier detection
  → GNN-based anomaly detection
```

---

## Checklist ôn thi Chương 12

```
□ Z-score: công thức, ngưỡng |z|>3; nhược điểm masking/swamping
□ Mahalanobis: tại sao tốt hơn Euclidean (scale + correlation)
□ DB(p,D)-outlier: định nghĩa chính xác; naive O(n²)
□ LOF: 5 bước tính theo thứ tự:
    k-dist → N_k → reach-dist → lrd → LOF
□ LOF > 1 = outlier; LOF ≈ 1 = inlier; LOF < 1 = dense core
□ LOF tốt hơn distance-based khi varying density — biết giải thích
□ Isolation Forest: outlier bị isolate nhanh hơn (path ngắn hơn)
□ Score Isolation Forest: s → 1 = outlier; s → 0.5 = normal
□ Contextual outlier: cần contextual attributes + behavioral attributes
□ Collective outlier: từng điểm OK nhưng nhóm bất thường
□ Autoencoder: anomaly score = reconstruction error
□ Masking effect: nhiều outliers che giấu nhau → distort mean/σ
□ Swamping effect: outliers kéo phân phối → inliers bị false flag
```

---

**TL;DR**

Statistical methods (z-score, Mahalanobis) nhanh và interpretable nhưng fail khi có masking/swamping effects và không phù hợp với varying density. Distance-based $DB(p,D)$ dùng global threshold — fail khi clusters có density khác nhau, naive $O(n^2)$. LOF giải quyết varying density bằng cách so sánh **local reachability density** của điểm với hàng xóm: tính theo thứ tự $k\text{-dist} \to N_k \to \text{reach-dist} \to \text{lrd} \to \text{LOF}$; LOF $\gg 1$ là outlier. Isolation Forest khai thác nguyên lý outlier dễ isolate hơn: path ngắn $\to$ score $\to 1$ = outlier, $O(n\log n)$ và hiệu quả với high-dimensional data. Ba loại outlier cần phân biệt: **global** (xa tất cả), **contextual** (bất thường trong context cụ thể — nhiệt độ 25°C mùa đông), **collective** (nhóm điểm cùng nhau bất thường — DDoS, arrhythmia). Autoencoder-based detection dùng reconstruction error làm anomaly score — tốt nhất cho time-series và high-dimensional data phức tạp.
