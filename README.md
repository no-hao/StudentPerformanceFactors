# Student Performance Factors Analysis

## 📊 Project Overview

This project investigates the critical factors influencing student academic performance by analyzing a comprehensive dataset of 6,609 students. The primary research question is: **"How do study habits, such as hours studied and tutoring sessions, impact exam scores?"**

## 🎯 Project Goals

- **Primary Objective**: Identify and quantify the most significant factors affecting student exam performance
- **Secondary Objectives**: 
  - Compare multiple regression techniques (Multiple Linear Regression vs. Lasso Regression)
  - Understand the interplay between academic and non-academic factors
  - Develop predictive models for student performance
  - Provide actionable insights for educational interventions

## 📈 Key Findings

### 🏆 Most Important Predictors of Exam Success

1. **Class Attendance** - The strongest positive predictor (coefficient: 2.30)
   - Students with higher attendance rates consistently perform better
   - Demonstrates the critical importance of regular class participation

2. **Study Hours** - Significant positive impact (coefficient: 1.71)
   - More study time correlates with higher exam scores
   - Shows diminishing returns after certain thresholds

3. **Previous Academic Performance** - Strong predictive value (coefficient: 0.689)
   - Historical performance is a reliable indicator of future success
   - Suggests early intervention is crucial for struggling students

### 🚨 Critical Risk Factors

1. **Low Parental Involvement** - Strongest negative impact (coefficient: -2.01)
   - Students with minimal parental support perform significantly worse
   - Highlights the importance of family engagement in education

2. **Limited Resource Access** - Major barrier (coefficient: -1.97)
   - Students with poor access to educational resources struggle academically
   - Emphasizes the need for equitable resource distribution

3. **Low Motivation Levels** - Moderate negative effect (coefficient: -1.01)
   - Motivation significantly influences academic outcomes
   - Suggests the need for engagement strategies

## 🔬 Methodology

### Data Preprocessing
- **Dataset**: 6,609 student records with 20 variables
- **Cleaning**: Removed outliers using IQR method, handled missing values
- **Variables**: Mix of continuous (study hours, attendance, scores) and categorical (parental involvement, resource access, motivation)

### Exploratory Data Analysis (EDA)
- **Univariate Analysis**: Distribution patterns of all variables
- **Bivariate Analysis**: Correlation between predictors and exam scores
- **Key Insights**: Identified linear relationships and interaction patterns

### Modeling Approach
1. **Multiple Linear Regression (MLR)**
   - Baseline model for understanding direct relationships
   - R² = 0.804 (80.4% variance explained)
   - RMSE = 1.43

2. **Lasso Regression**
   - Feature selection and multicollinearity handling
   - Regularization to prevent overfitting
   - Cross-validation for optimal parameter selection

### Model Validation
- **5-Fold Cross-Validation** for robust performance estimation
- **Assumption Testing**: Linearity, homoscedasticity, normality, multicollinearity
- **Performance Metrics**: RMSE and R-squared for model comparison

## 💻 Technical Implementation

### Technologies Used
- **R Programming Language** with tidyverse ecosystem
- **Statistical Modeling**: tidymodels, glmnet packages
- **Data Visualization**: ggplot2 for comprehensive EDA
- **Statistical Analysis**: Correlation analysis, regression diagnostics

### Code Quality Features
- **Reproducible Analysis**: Set seed for consistent results
- **Modular Functions**: Custom outlier detection and visualization functions
- **Comprehensive Documentation**: Detailed comments explaining each analysis step
- **Professional Visualization**: Publication-ready plots with proper theming

## 📊 Data Dictionary

| Variable | Type | Description | Impact on Performance |
|----------|------|-------------|----------------------|
| `Hours_Studied` | Continuous | Study time per week | Strong positive |
| `Attendance` | Continuous | Class attendance rate | Strongest positive |
| `Previous_Scores` | Continuous | Historical academic performance | Strong positive |
| `Parental_Involvement` | Categorical | Level of family support | Critical negative |
| `Access_to_Resources` | Categorical | Educational resource availability | Major negative |
| `Motivation_Level` | Categorical | Student motivation | Moderate negative |
| `Tutoring_Sessions` | Continuous | Number of tutoring sessions | Weak positive |

## 🎓 Educational Implications

### For Educators
- **Attendance Monitoring**: Implement strategies to improve class attendance
- **Resource Allocation**: Prioritize students with limited access to resources
- **Parent Engagement**: Develop programs to increase family involvement

### For Students
- **Study Optimization**: Focus on consistent study habits rather than cramming
- **Class Participation**: Regular attendance is more important than extra study hours
- **Resource Utilization**: Actively seek out available educational resources

### For Policy Makers
- **Equity Focus**: Address resource disparities between student populations
- **Family Support**: Invest in programs that strengthen parental engagement
- **Early Intervention**: Identify and support struggling students early

## 🔍 Model Limitations & Future Improvements

### Current Limitations
- **Linear Assumptions**: Models assume linear relationships between variables
- **Interaction Effects**: Limited exploration of variable interactions
- **Temporal Aspects**: No consideration of how factors change over time

### Potential Enhancements
- **Non-linear Models**: Explore polynomial or interaction terms
- **Advanced Techniques**: Implement Random Forests or Neural Networks
- **Longitudinal Analysis**: Track student performance over multiple time periods
- **Feature Engineering**: Create composite variables for complex factors

## 📚 Skills Demonstrated

This project showcases proficiency in:
- **Statistical Analysis**: Multiple regression techniques, assumption testing
- **Data Science Workflow**: EDA → Preprocessing → Modeling → Validation
- **R Programming**: Advanced data manipulation and visualization
- **Machine Learning**: Cross-validation, regularization, model selection
- **Business Intelligence**: Translating technical findings into actionable insights
- **Professional Communication**: Clear presentation of complex analytical results

## 🚀 Getting Started

### Prerequisites
- R (version 4.0+)
- Required packages: tidyverse, tidymodels, glmnet, corrplot

### Running the Analysis
1. Clone this repository
2. Install required R packages
3. Open `project_1.qmd` in RStudio
4. Run the analysis chunks sequentially
5. View results in the generated PDF report

## 📄 Project Files

- `project_1.qmd` - Complete R Markdown analysis
- `project_1.pdf` - Final report with all findings
- `StudentPerformanceFactors.csv` - Raw dataset (6,609 records)
- `project.Rproj` - RStudio project file

## 👨‍💻 Author

**Eric Stine** - Data Science Student

This project was completed as part of a comprehensive data science curriculum, demonstrating practical application of statistical modeling and machine learning techniques to real-world educational data.

---
