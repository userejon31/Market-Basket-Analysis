# Homework: Market Basket Analysis with Instacart

## Goal
Apply the Apriori algorithm in Python to identify frequent product-category combinations and association rules from grocery orders. Prepare a reproducible sample, evaluate the resulting rules using support, confidence, and lift, and translate the findings into a justified business recommendation.

## Tasks
Complete the following tasks individually in a Jupyter Notebook. Include the code, relevant outputs, and concise explanations of your decisions and results.

Use the Instacart Online Grocery Basket Analysis Dataset available at: https://www.kaggle.com/datasets/yasserh/instacart-online-grocery-basket-analysis-dataset

Work primarily with `order_products__prior.csv`. Cross this file with `products.csv` and `aisles.csv` using their shared identifiers. For this activity, one transaction is the set of unique aisles represented in one order.

### 1. Data integration and reproducible sampling [2.0 points]
a) Load the required files, identify the relevant columns and keys, and merge them so that each order-product record includes the product name and aisle. [0.7]  
b) Define a reproducible sample of complete orders. Sample unique `order_id` values using an explicit random seed, then retain every product belonging to the selected orders. Report the sample size and seed, and justify the choice according to the available computational resources. [0.8]  
c) Summarize the resulting data by reporting the number of orders, distinct products, distinct aisles, and the average number of aisles per order. [0.5]  

### 2. Transaction construction [1.5 points]
a) Remove duplicate `order_id`-aisle pairs and group the data so that each order is represented by a list of unique aisles. [0.7]  
b) Encode the transactions as a Boolean transaction matrix suitable for Apriori. Use a sparse representation when possible. Report its dimensions and verify the encoding using three sampled orders. [0.8]  

### 3. Frequent itemset mining [2.0 points]
a) Apply the Apriori algorithm at the aisle level using `min_support = 0.01` and `max_len = 3`. Report the number of frequent itemsets of each size and display the ten itemsets with the highest support. [1.0]  
b) Repeat the analysis using a second, higher minimum-support value of your choice. Compare the number and size of the frequent itemsets obtained, then select and justify the threshold that will be used to generate the association rules. [1.0]  

### 4. Association rules and metrics [2.5 points]
Use the following equations:
* $support(A \rightarrow B) = \frac{count(A \cup B)}{|D|}$
* $confidence(A \rightarrow B) = \frac{count(A \cup B)}{count(A)}$
* $lift(A \rightarrow B) = \frac{confidence(A \rightarrow B)}{support(B)}$

a) Generate association rules from the selected frequent itemsets using a minimum confidence of 0.30. Retain rules with lift greater than 1 and report how many rules satisfy these conditions. [0.8]  
b) Select five strong, nonredundant rules. State the criteria used for selection and present the antecedent, consequent, support, confidence, and lift of each rule. The selection must consider the three metrics rather than ranking rules by only one value. [1.0]  
c) For one selected rule, calculate support, confidence, and lift directly from the transaction data using explicit counts. Compare the manual results with the values produced by the library. [0.7]  

### 5. Interpretation and business recommendation [2.0 points]
a) Interpret each selected rule in plain language. Explain what its metrics indicate about the frequency, reliability, and strength of the association. [1.0]  
b) Choose one rule and propose a concrete action such as a bundle, coupon, cross-selling recommendation, or product placement decision. Justify the proposal using the reported metrics and identify one limitation of the analysis. [1.0]
