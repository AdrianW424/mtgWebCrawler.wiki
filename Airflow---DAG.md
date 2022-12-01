# MTGCrawler DAG
In this project Airflow was used. Airflow is an open-source platform for developing, scheduling, and monitoring batch-oriented workflows. Airflows extensible Python framework enables you to build workflows connecting with virtually any technology.
For this purpose, there are DAGs. A DAG is a collection of different tasks.

In general, the DAG in this project is used to crawl data of MTG trading cards from the internet, to prepare and store them. The individual nodes of the DAG used in this project are explained in more detail below. The code can be found [here](https://github.com/AdrianW424/mtgWebCrawler/blob/main/001_airflow/mtgcrawler.py).

<p align="center">
<img align="center" width="500" alt="image" src="https://user-images.githubusercontent.com/80892702/204936920-2509bbd0-734b-4d06-b17f-b05d4a2168ed.png">
</p>

# Tasks of the MTGCrawler DAG
|Task-ID|Explanation|
|-|-|
|create_import_dir|Creates a folder in the local airflow container named _mtg_|
|clear_import_dir|Deletes all contents from the folder _mtg_|
|run_python_crawler|Runs the python script _crawler.py_. The date is passed as a parameter. The script crawls the data and converts it into a CSV file. This file is stored in the previously created folder _mtg_|
|mkdir_hdfs_mtg_cards_basics_dir|Creates several new folders in the HDFS file system. Their name is based, among other things, on the date|
|upload_cards_basics_to_hdfs|Loads the previously created CSV file into the newly created subfolder in the HDFS file system|
|create_cards_basics_table|Creates the table _cards_basics_ in Hive, which is then populated with the data from the CSV file. Partition data is added in the process|
|add_partition_cards_basics_table|Creates a partition for the inserted data|
|sql_create_database|Creates the database _mtg_ in MySQL|
|sql_query_drop_MTG_cards_basics|Deletes the _cards_basics_ table if it already exists inside the database _mtg_|
|sql_query_create_MTG_cards_basics|Creates the table _cards_basics_ in the database _mtg_|
|hive_to_mysql|Exports the data from the Hive table _cards_basics_ to the end-user database _cards_basics_ in MySQL|