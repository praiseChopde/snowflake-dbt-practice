# snowflake-dbt-practice
Daily practice notes and projects for Snowflake, DBT and SQL


The full form of DBT is Data build tool which basically helps companies transform their data in their warehouses. In our case our main application for a warehouse would be Snowflake using SQL queries but this is the more modern approach. 

The traditional approach of transforming data was the Traditional ETL or ELT pipeline where E stands for Extract, T stands for Transform and L stands for Load.


An important discovery that needs to be noted is that there is a huge reason as to why ETL became ELT and this is basically because when you get data you receive it in raw format for example ZXY. This data that was extracted from any data source like MySQL OR SalesForce or anything like that needs to be cleaned because it is not fully presentable as in this scenario ZXY is not alphabetically correct which is where the transform phase comes to play where this raw data is transformed. 

Once this raw data ZXY is transformed it becomes into XYZ which is alphabetically in order and now it is ready to be presented wherever which is why it moves on to the next phase which is load. This was the traditional approach because E extracts, T transforms and then once its ready L loads but then in our modern day to day lives this changed because of big companies like Snowflake, Databricks, Google Big Query, etc etc where these huge warehouse were able to query the data insanely fast and we are talking like peta bytes of data which could be done in a few seconds because of software companies/warehouses like Snowflake that changed the traditional ETL to ELT. 

After Extraction the data is loaded into these warehouses where you get the data into the warehouse as fast as possible to save time which is then later transformed which is a very important fact to understand because this is why the traditional pipeline or process changed - to save time. 


So basically the advantages ELT has over ETL are a lot but the biggest in my opinion is that in ELT you can extract the raw data and immediately load that into a software or warehouse like Snowflake or BigQuery or RedShift and with such a high computational power that warehouse can handle insane amounts of large data which can be queried easily before it gets transformed. This was not possible in the traditional ETL process because you had to wait for the data to be transformed before it was loaded and you could not query or look at the data for any analysis purposes so this is the biggest advantage I have learned that ELT has over ETL.





DBT has version control transformation designs which helps the raw data to be cleaned and then fully structured and clean so that it is organized and kept professional for analytics purposes. It also has automations where you can see the most up to date data in the transformation layer where the data is available for analysis. DBT also has a lot of comprehensive testing tools to make sure that the data transformed is fully tested before it is officially ready or pushed to prod. 
