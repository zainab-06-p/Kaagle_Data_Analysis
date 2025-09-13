# Student Placement Data Analysis 📊

This project is a data analysis and visualization report based on a student placement dataset. The goal is to explore key factors such as CGPA, number of internships, and salary to uncover insights and trends related to student placements.

### Dataset Overview

* **Source:** [https://www.kaggle.com/datasets/muhamedumarjamil/student-placement-data-with-cgpa-and-salary]

* **Description:** The dataset contains information about students, including their academic performance (`CGPA`), professional experience (`Internships`), placement status (`Placed`), and starting `Salary (INR LPA)`.

---

### Data Exploration (Table View)

Before creating visualizations, the data was loaded into a Pandas DataFrame to get an initial look at its structure, columns, and data types. This is a crucial first step in any data analysis project.

![First 5 Rows of the Dataset](1.png)

* **Observation:** The table shows the first five rows of the dataset, confirming the presence of key columns like `CGPA`, `Internships`, `Placed`, and `Salary (INR LPA)`. This initial inspection helps verify that the data was loaded correctly and is in the expected format.

---

### Visualizations and Key Insights

The following visualizations were created using Python libraries **Seaborn** and **Matplotlib** to explore key relationships within the data.

#### 1. Student Placement Status (Bar Graph)

This bar graph shows the number of students who were placed versus those who were not.

![Student Placement Status Bar Graph](2.png)

* **Observation:** The chart clearly shows that the number of placed students is significantly higher than the number of unplaced students.

#### 2. Percentage of Students Placed (Pie Chart)

This pie chart provides a clear, proportional view of the placement status, showing the exact percentage of students who were placed.

![Percentage of Students Placed Pie Chart](5.png)

* **Observation:** The pie chart visually confirms that the vast majority of students (roughly 69%) were successfully placed.

#### 3. Average CGPA by Placement Status (Bar Graph)

This bar graph compares the average CGPA between placed and unplaced students.

![Average CGPA by Placement Status Bar Graph](7.png)

* **Observation:** The average CGPA for placed students is slightly higher than that of unplaced students, suggesting that academic performance is a contributing factor, though perhaps not the only one.

#### 4. CGPA vs. Salary for Placed Students (Scatter Plot)

This scatter plot shows the relationship between a placed student's CGPA and their salary, with points colored by the number of internships they completed.

![CGPA vs. Salary Scatter Plot](3.png)

* **Observation:** There does not appear to be a strong direct correlation between CGPA and salary. However, students with more internships (indicated by the darker, larger points) tend to be clustered in the higher salary brackets.

#### 5. Salary Distribution by Internships (Violin Plot)

This violin plot visualizes the distribution of salaries based on the number of internships a placed student has completed.

![Salary Distribution by Internships Violin Plot](4.png)

* **Observation:** The plot reveals a clear trend: as the number of internships increases, the median salary also tends to increase. The salary range for students with 2 or more internships is also narrower and centered at a higher value, suggesting that more internship experience leads to more predictable and higher-paying jobs.

#### 6. Average Salary vs. Number of Internships (Line Plot)

This line plot shows the trend of the average salary as the number of internships increases.

![Average Salary vs. Number of Internships Line Plot](6.png)

* **Observation:** The line graph shows a consistent upward trend in average salary as the number of internships increases from 0 to 4, reinforcing the positive impact of professional experience on compensation. The drop at 3 internships may be an outlier or a small data point, requiring further investigation.

### Conclusion

Based on this analysis, it is clear that a student's internship experience is a very strong indicator of their starting salary. While CGPA is a factor in placement, it appears that practical experience plays a more significant role in determining the final compensation. A student with more internships is likely to earn a higher salary than a student with a similar CGPA but fewer internships.