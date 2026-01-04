Delhi Air Quality Dashboard
This Jupyter notebook provides a simulated interactive dashboard for visualizing Air Quality Index (AQI) data in Delhi, India, using the folium library. It demonstrates how to create a heatmap for AQI distribution and add actionable markers with policy recommendations for specific areas.

Features
Interactive Map: Utilizes folium to create an interactive map of Delhi.
AQI Heatmap: Displays simulated AQI data as a heatmap, allowing for quick identification of areas with poor air quality.
Actionable Tooltips: Includes markers with pop-up tooltips that provide specific policy recommendations (e.g., "Halt all construction") based on the AQI levels in different wards.
Clear Visualization: Uses cartodbpositron tiles for a clean, professional appearance suitable for presentations.
Color-coded AQI Gradient: The heatmap uses a gradient from green (good) to purple (severe) to visually represent AQI levels.
How to Use
Run the Notebook: Execute all cells in the Jupyter notebook. This will generate an interactive HTML map file.
View the Map: After execution, an HTML file named delhi_pro_dashboard.html will be saved in the same directory as your notebook. Open this file in any web browser to view the interactive dashboard.
Interact: Zoom in/out, pan across the map, and click on the markers to see detailed AQI information and policy recommendations.
Data
The notebook uses simulated data for demonstration purposes. The data list contains [latitude, longitude, AQI_value] for various wards in Delhi. The actions list provides specific wards with AQI, color-coding, and associated policy messages.

Real-world Integration: In a real-world scenario, this data would be fetched from actual Air Quality Monitoring APIs (e.g., from the Central Pollution Control Board (CPCB) of India) or other relevant data sources.
Dependencies
This project requires the folium library. You can install it using pip:

pip install folium
Code Overview
Initialization: Sets up the folium map centered on Delhi.
Heatmap Layer: Adds the HeatMap layer using the simulated AQI data.
Marker Layer: Iterates through the actions data to add Marker objects with custom icons and pop-up messages, providing actionable insights for specific locations.
Output: Saves the generated map as an HTML file.
