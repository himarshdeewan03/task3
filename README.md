Iris Dataset Analysis
AI/ML Task 3 
Himarsh Deewan 
26UCS207


Can petal length alone tell us which species an Iris flower belongs to? I compared three species to find out.
What I found
Setosa was easy to spot in this dataset. Its longest petal measured 1.9 cm, while the shortest petal among the other two species measured 3.0 cm.

Versicolor and virginica were harder to tell apart. Their petal lengths overlapped between 4.5 and 5.1 cm, so length alone wasn't enough to identify every flower.
How I analysed the data
- Loaded 150 flower records from scikit-learn and checked for missing values and duplicates. There were no missing values. I removed one repeated row, leaving 149 records.
- Used Pandas and NumPy to compare the length and width of petals and sepals across the three species.
- Used Matplotlib and Seaborn to make a bar chart, histogram, scatter plot, box plot and correlation heatmap.
Run the notebook in Google Colab
1. Download the notebook linked above.
2. Open Google Colab and select File → Upload notebook.
3. Choose the downloaded notebook and select Runtime → Run all.
The dataset is included with scikit-learn, so you don't need a separate CSV file.
