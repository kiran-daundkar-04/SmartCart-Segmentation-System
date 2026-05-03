# SmartCart Segmentation System – Customer Clustering

*A machine learning system to segment customers into meaningful groups using purchasing behavior and engagement data.*

---

## 📌 Table of Contents

* <a href="#overview">Overview</a>
* <a href="#problem-statement">Problem Statement</a>
* <a href="#dataset">Dataset</a>
* <a href="#tools--technologies">Tools & Technologies</a>
* <a href="#project-structure">Project Structure</a>
* <a href="#methods">Methods</a>
* <a href="#key-insights">Key Insights</a>
* <a href="#modeloutput">Model / Output</a>
* <a href="#how-to-run-this-project">How to Run this Project</a>
* <a href="#results--conclusion">Results & Conclusion</a>
* <a href="#future-work">Future Work</a>
* <a href="#author--contact">Author & Contact</a>

---

<h2 id="overview">Overview</h2>

The SmartCart Segmentation System is an unsupervised machine learning project that groups customers into distinct clusters based on their demographics, purchasing behavior, and engagement patterns. This helps businesses understand customer segments and apply targeted marketing strategies.

---

<h2 id="problem-statement">Problem Statement</h2>

SmartCart, an e-commerce platform, currently uses generic marketing strategies for all customers, which leads to:

* Inefficient marketing campaigns
* Poor customer targeting
* Missed opportunities to retain high-value customers
* Difficulty identifying churn-prone users

The goal of this project is to build an intelligent customer segmentation system that can group customers into meaningful clusters using machine learning.

---

<h2 id="dataset">Dataset</h2>

* File: `smartcart_customers.csv` *(not included in repository — added in .gitignore)*
* Total records: 2240
* Features include:

  * Customer demographics (Age, Education, Income)
  * Purchase behavior (spending on various product categories)
  * Purchase frequency (web, store, catalog purchases)
  * Website activity (visits per month)
  * Customer engagement (Recency, Response, Complaint)

---

<h2 id="tools--technologies">Tools & Technologies</h2>

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* Jupyter Notebook
* Git & GitHub

---

<h2 id="project-structure">Project Structure</h2>

```id="j1k8pz"
SmartCartSegmentationSystem/
│
├── SmartCart_Segmentation_System.ipynb   # Main notebook (EDA + clustering)
├── README.md                             # Project documentation
├── .gitignore                            # Contains dataset exclusion
├── smartcart_customers.csv               # Dataset (ignored using .gitignore)
```

---

<h2 id="methods">Methods</h2>

**Data Preprocessing**

* Handled missing values using median imputation
* Cleaned and transformed categorical variables
* Removed irrelevant columns

**Feature Engineering**

* Created new features:

  * Age from Year_Birth
  * Customer tenure from joining date
  * Total spending across categories
  * Total number of children
* Simplified categories (Education, Marital Status)

**Outlier Handling**

* Removed unrealistic values for income and age

**Encoding & Scaling**

* One-Hot Encoding for categorical variables
* Standard Scaling for numerical features

**Dimensionality Reduction**

* Applied PCA (Principal Component Analysis) for visualization

**Clustering Algorithms**

* K-Means Clustering
* Agglomerative Clustering

**Cluster Validation**

* Elbow Method
* Silhouette Score

---

<h2 id="key-insights">Key Insights</h2>

* Customers can be grouped into 4 distinct segments
* High-income customers tend to have higher total spending
* Some clusters show high engagement but low spending
* Customers with fewer children tend to spend more
* Website visits inversely relate to spending in some segments

---

<h2 id="modeloutput">Model / Output</h2>

* Optimal number of clusters: **4** (based on Elbow Method & Silhouette Score)

**Cluster Characteristics:**

* Cluster 0 → Moderate income, moderate spending
* Cluster 1 → High income, high spending (premium customers)
* Cluster 2 → Low income, low spending
* Cluster 3 → High income but varied engagement

Final Output:

* Each customer is assigned to a cluster
* Enables targeted marketing and customer segmentation

---

<h2 id="how-to-run-this-project">How to Run this Project</h2>

1. Clone the repository:

```bash id="z7w8xy"
git clone https://github.com/your-username/SmartCartSegmentationSystem.git
```

2. Navigate to the folder:

```bash id="u2k8df"
cd SmartCartSegmentationSystem
```

3. Install dependencies:

```bash id="n3ls9p"
pip install pandas numpy matplotlib seaborn scikit-learn
```

4. Add dataset:

* Place `smartcart_customers.csv` inside the project folder

5. Run the notebook:

```bash id="k1d0qv"
jupyter notebook
```

6. Open:

```id="m0w9pl"
SmartCart_Segmentation_System.ipynb
```

---

<h2 id="results--conclusion">Results & Conclusion</h2>

The project successfully segments customers into meaningful groups using clustering techniques.
These segments can be used to design personalized marketing strategies and improve customer retention.

The system helps:

* Understand customer behavior patterns
* Improve targeted marketing campaigns
* Identify high-value and low-value customers

---

<h2 id="future-work">Future Work</h2>

* Deploy clustering model for real-time segmentation
* Integrate with recommendation systems
* Use advanced clustering methods like DBSCAN
* Build interactive dashboards for business users

---

<h2 id="author--contact">Author & Contact</h2>

**Kiran Daundkar**
AI/ML & Data Science Enthusiast

📧 Email: kirandaundkar.career@gmail.com
🔗 [LinkedIn](linkedin.com/in/kirandaundkar04)