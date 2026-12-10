🌊 Ocean Plastic Pollution Hotspot Detection Using DBSCAN
📌 About the Project
Ocean plastic pollution is a major environmental problem. This project uses DBSCAN (Density-Based Spatial Clustering of Applications with Noise), an unsupervised machine learning algorithm, to identify potential areas with high plastic pollution.

It groups nearby pollution data points into clusters and identifies isolated points as noise.

🎯 Objectives
Identify potential ocean plastic pollution hotspots.
Group nearby pollution observations.
Detect isolated pollution points.
Find areas with higher plastic waste.
Visualize the detected clusters.
🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Scikit-learn
📊 Dataset
The project uses ocean_plastic_pollution_data.csv.

Features used:

Latitude
Longitude
Plastic Weight (kg)
⚙️ Algorithm Used: DBSCAN
DBSCAN is an unsupervised machine learning algorithm that groups data points based on their density.

Important parameters:

Epsilon (eps): 0.130
Minimum Samples: 6
Types of Points
Core Points: Points with enough nearby neighbors.
Border Points: Points near a core point.
Noise Points: Points that do not belong to any cluster.
📈 Project Results
Result	Value
Total Clusters	643
Noise Points	6,932
Noise Percentage	46.2%
Silhouette Score	0.278
Top 5 Hotspots
Cluster	Total Plastic Weight
32	38,644 kg
8	22,691 kg
58	21,109 kg
112	19,988 kg
105	19,912 kg
📷 Visualizations
The project generates three graphs:

K-Distance Graph – Helps select the epsilon value.
Hotspot Map – Displays clusters and noise points.
Top 10 Hotspots – Shows the clusters with the highest total plastic weight.
🚀 How to Run
1. Install the required libraries

pip install pandas numpy matplotlib scikit-learn
2. Run the Python file

python ocean_plastic_pollution.py
🔮 Future Improvements
Use real-world ocean pollution data.
Include ocean current information.
Develop an interactive hotspot map.
Analyze pollution patterns over time.
📝 Conclusion
This project demonstrates how DBSCAN can be used to identify potential ocean plastic pollution hotspots using unsupervised machine learning. It helps group pollution observations and identify areas that may require further environmental investigation.

Project Type: Unsupervised Machine Learning
Algorithm: DBSCAN Clustering
Domain: Environmental Sustainability 🌍

