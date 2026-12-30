# snowflake-dbt-practice
Daily practice notes and projects for Snowflake, DBT and SQL


The full form of DBT is Data build tool which basically helps companies transform their data in their warehouses. In our case our main application for a warehouse would be Snowflake using SQL queries but this is the more modern approach. 

The traditional approach of transforming data was the Traditional ETL or ELT pipeline where E stands for Extract, T stands for Transform and L stands for Load.


An important discovery that needs to be noted is that there is a huge reason as to why ETL became ELT and this is basically because when you get data you receive it in raw format for example ZXY. This data that was extracted from any data source like MySQL OR SalesForce or anything like that needs to be cleaned because it is not fully presentable as in this scenario ZXY is not alphabetically correct which is where the transform phase comes to play where this raw data is transformed. 

Once this raw data ZXY is transformed it becomes into XYZ which is alphabetically in order and now it is ready to be presented wherever which is why it moves on to the next phase which is load. This was the traditional approach because E extracts, T transforms and then once its ready L loads but then in our modern day to day lives this changed because of big companies like Snowflake, Databricks, Google Big Query, etc etc where these huge warehouse were able to query the data insanely fast and we are talking like peta bytes of data which could be done in a few seconds because of software companies/warehouses like Snowflake that changed the traditional ETL to ELT. 

After Extraction the data is loaded into these warehouses where you get the data into the warehouse as fast as possible to save time which is then later transformed which is a very important fact to understand because this is why the traditional pipeline or process changed - to save time. 
