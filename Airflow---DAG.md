# MTGCrawler DAG
In this project Airflow was used. Airflow is an open-source platform for developing, scheduling, and monitoring batch-oriented workflows. Airflows extensible Python framework enables you to build workflows connecting with virtually any technology.
For this purpose, there are DAGs. A DAG is a collection of different tasks.

In general, the DAG in this project is used to crawl data of MTG trading cards from the internet, to prepare and store them. The individual nodes of the DAG used in this project are explained in more detail below.

<img width="332" alt="image" src="https://user-images.githubusercontent.com/80892702/204936920-2509bbd0-734b-4d06-b17f-b05d4a2168ed.png">

# Tasks of the MTGCrawler DAG
|Task-ID|Explanation|
|-|-|
|create_import_dir||
|clear_import_dir||
|run_python_crawler||
|mkdir_hdfs_mtg_cards_basics_dir||
|upload_cards_basics_to_hdfs||
|create_cards_basics_table||
|add_partition_cards_basics_table||
|sql_create_database||
|sql_query_drop_MTG_cards_basics||
|sql_query_create_MTG_cards_basics||
|hive_to_mysql||