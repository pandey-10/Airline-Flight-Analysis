✈️ Flight Analytics Dataset for Churn Prediction
🧩 Overview

This project demonstrates a complete data mining workflow built in IBM SPSS Modeler using a Flight Analytics Dataset to analyze and predict customer churn behavior.
The process involves data preparation, transformation, and predictive modeling through a visual stream of connected nodes.
By applying CHAID (Chi-squared Automatic Interaction Detection) modeling and field operations, this project identifies key factors influencing customer churn within flight data.

🎯 Objective

To analyze flight data and predict customer churn based on travel behavior and booking patterns.
To understand which factors — such as route, booking class, frequent flyer status, and origin/destination — most affect churn likelihood.
To demonstrate data preprocessing, transformation, and modeling steps using IBM SPSS Modeler.
To visualize and interpret the final results through tables and dashboards.

🗂️ Dataset

Source: Kaggle (Flight Analytics Dataset)
Type: Tabular data with customer and flight details
Target Variable: Churn
Key Predictors:
Departure City, Arrival City, Name, Booking Class, Frequent Flyer Status, Route, Origin, Destination

⚙️ Tools & Technologies

Software: IBM SPSS Modeler
Techniques: Data Mining, Predictive Modeling, CHAID Algorithm
Operations Used: Data Cleaning, Transformation, Filtering, Derivation, Reclassification, Segmentation

🧠 Data Mining Workflow Steps
Step 1: Create a New Stream
Open IBM SPSS Modeler → Create a new stream file for the workflow.

Step 2: Load the Dataset
Use the Var. File node from the Source tab.
Import the flight dataset (e.g., from Kaggle).

Step 3: Define Field Types
Add Select Node and Type Node from Field Ops.
Use Read Values to update measurement levels (Nominal, Ordinal, etc.).
Connect a Table Node to preview data.

Step 4: Build the Predictive Model (CHAID)
Add a CHAID Node connected to the Type Node.

Set Target: Churn
Set Predictors: Departure City, Arrival City, Name, Booking Class, Frequent Flyer Status, Route, Origin, Destination

Step 5: Model Creation
Run the model to generate a Churn Node, connecting Type → CHAID.

Step 6: Data Filtering
Add Select Node (from Record Ops) → Condition: True Values = "True"

Step 7: Field Filtering
Add Filter Node → Remove unwanted fields.

Step 8: Data Transformation – Standardization
Add Derive Node → Create Booking Values
Method: Formula → lowertoupper(Booking Class)

Step 9: Derive Average Price
Add Derive Node → Average Price = 'Ticket Price' * 'Competitor Price' / 100
Connect a Table Node and run to view results.

Step 10: Create Flag Field
Add Derive Node → Name: Average Greater Than
Method: Flag → Condition: Average Price > 0

Step 11: Customer Segmentation
Add Derive Node → Name: Segment
Field Type: Nominal/Ordinal

Conditions:
Rich = Booking Class = Business
Upper MiddleClass = Booking Class = First
Lower MiddleClass = Booking Class = Economy

Step 12: Reclassify Booking Class
Add Reclassify Node → Field: Booking Class
Replace values with standardized ones:
Business Class
First Class
Economy Class

Step 13: Create Matrix Visualization
Add Matrix Node →
Row: Name
Column: Booking Class
Click Apply → Run

Step 14: Dashboard Output
Final dashboard displays selected fields and churn insights by class and customer segment.

🧩 Filters & Derivations Used

| Node Type           | Operation                 | Formula / Condition                         |
| ------------------- | ------------------------- | ------------------------------------------- |
| **Select Node**     | Record filtering          | `True Values = "True"`                      |
| **Filter Node**     | Field selection           | Remove unwanted fields                      |
| **Derive Node 1**   | Standardization           | `lowertoupper(Booking Class)`               |
| **Derive Node 2**   | Average Price Calculation | `'Ticket Price' * 'Competitor Price' / 100` |
| **Derive Node 3**   | Flag condition            | `Average Price > 0`                         |
| **Derive Node 4**   | Segmentation              | If Booking Class = Business → Rich, etc.    |
| **Reclassify Node** | Replace field values      | Business → Business Class, etc.             |

📊 Final Output

Predicted Churn Results using CHAID model.
Customer Segmentation by class and behavior.
Dashboard View: Displays Name vs Booking Class and other churn insights.

📁 Project Structure

Flight_Analytics_Churn_Prediction/
│
├── README.md
├── Flight_Analytics_Dataset.csv
├── SPSS_Modeler_Stream.str
├── Output_Screenshots/
│   ├── Workflow_Stream.png
│   ├── CHAID_Model_Output.png
│   └── Dashboard_View.png
└── Docs/
    └── Report.pdf

🧾 Conclusion

This project demonstrates how IBM SPSS Modeler can be used to perform end-to-end predictive analytics on flight datasets.
By applying CHAID modeling, data transformation, and segmentation, the workflow effectively identifies customer groups most likely to churn and provides insights to help airlines improve customer retention strategies.
