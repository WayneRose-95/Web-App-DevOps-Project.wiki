Within the project, the operations team wanted to see the addition of a new column, delivery date, which would update as products have been successfully delivered to customers. 

The addition of this feature broke the code, as the backend Azure SQL Database did not feature the `delivery_date` column. 

This was an oversight in the analysis of the feature, and as such, has been rolled back. 

This issue was addressed in Issue [#1](https://github.com/WayneRose-95/Web-App-DevOps-Project/issues/1)