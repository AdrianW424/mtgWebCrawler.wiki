# Welcome to the mtgWebCrawler wiki!

The solution consists of 4 Docker containers, with different functionalities and capabilities. Explanations to these can be found below.
<br>
If you prefer reading a .docx document, you can download it [here](https://github.com/AdrianW424/mtgWebCrawler/blob/main/005_additional/Documentation/Doc-BigData.docx).
<br>
To access the repository click [here](https://github.com/AdrianW424/mtgWebCrawler).
<br>
Do not forget to enable the respective ports in the firewall, otherwise access may not be possible. You should also enable your own IP address.
<br>
<br>

## Downloads
Pull all necessary images from Docker Hub:
<br>
<br>
airflow: `docker pull adrianw424/airflow:latest`
<br>
hadoop: `docker pull adrianw424/hadoop:latest`
<br>
mysql: `docker pull adrianw424/mysql:latest`
<br>
frontend: `docker pull adrianw424/frontend:latest`
<br>
<br>

## Requierement
Create a bridge: `docker network create --driver bridge bigdatanet`

## airflow

This container is based on the Docker image [marcelmittelstaedt/airflow](https://hub.docker.com/r/marcelmittelstaedt/airflow) but has been modified. It contains all scripts and applications important for the airflow DAG. Among them is the file of the DAG and some self-programmed libs that provide functionalities for crawling, information extraction and for connecting to Hive as well as MySQL. The detailed description of the used DAG operators can be found in the subitem [Airflow DAG](https://github.com/AdrianW424/mtgWebCrawler/wiki/Airflow---DAG).
<br>
It's very important, that the [crawler.py](https://github.com/AdrianW424/mtgWebCrawler/blob/main/001_airflow/libs/crawler.py) can only work, when the MTG webserver is available. Otherwise, the task will fail and you should wait for the MTG server to start again. During the development phase, this happened once due to maintenance work.
<br>
<br>
The used airflow container can be found at adrianw424/airflow:latest.
<br>
<br>
### Procedure (to start Docker container and get into it):
`docker run -dit --name airflow -p 8080:8080 --net bigdatanet adrianw424/airflow:latest`
<br>
<br>
`docker exec -it airflow bash`
<br>
<br>
### Access the container innards:
`sudo su airflow`
<br>
<br>
`cd`
<br>
<br>
`cd airflow/dags`
<br>
<br>
In this folder is the file [mtgcrawler.py](https://github.com/AdrianW424/mtgWebCrawler/blob/main/001_airflow/mtgcrawler.py) and the folder [libs](https://github.com/AdrianW424/mtgWebCrawler/tree/main/001_airflow/libs). [mtgcrawler.py](https://github.com/AdrianW424/mtgWebCrawler/blob/main/001_airflow/mtgcrawler.py) contains the Airflow DAG, which can be edited. In the folder [libs](https://github.com/AdrianW424/mtgWebCrawler/tree/main/001_airflow/libs) are the files [crawler.py](https://github.com/AdrianW424/mtgWebCrawler/blob/main/001_airflow/libs/crawler.py) and [hiveMySQLLink.py](https://github.com/AdrianW424/mtgWebCrawler/blob/main/001_airflow/libs/hiveMySQLLink.py). These are two scripts that are used by the DAG. [crawler.py](https://github.com/AdrianW424/mtgWebCrawler/blob/main/001_airflow/libs/crawler.py) is the web crawler that extracts the desired data from the website and converts it into a CSV file. [hiveMySQLLink.py](https://github.com/AdrianW424/mtgWebCrawler/blob/main/001_airflow/libs/hiveMySQLLink.py) contains a class with different functionalities that are used to transfer the data stored in Hive to a MySQL database.
<br>
<br>
`cd`
<br>
<br>
The folder "mtg" will be created in here if it does not already exist. The CSV file created by [crawler.py](https://github.com/AdrianW424/mtgWebCrawler/blob/main/001_airflow/libs/crawler.py) with the extracted data is stored in this folder.
<br>
<br>
### What’s new in the container:
- Installed Python3.6 modules:
> - mysql-connector-python
> - pyhive
- Installed Python3.9:
> Due to version problems of the Python library "asyncio" with Python3.6, Python3.9 had to be installed additionally. “asyncio” is required by [crawler.py](https://github.com/AdrianW424/mtgWebCrawler/blob/main/001_airflow/libs/crawler.py) to work properly. The following modules were added to Python3.9:
> - aiohttp
> - asyncio
> - bs4
> - urllib3
- The previously mentioned folders and files
<br>

## hadoop

This container is completely based on the Docker image [marcelmittelstaedt/spark_base](https://hub.docker.com/r/marcelmittelstaedt/spark_base). The crawled data is copied from the airflow container and then imported into Hive.
<br>
<br>
### Procedure (to start Docker container and get it work):
`docker run -dit --name hadoop -p 8088:8088 -p 9870:9870 -p 9864:9864 -p 10000:10000 -p 8032:8032 -p 8030:8030 -p 8031:8031 -p 9000:9000 -p 8888:8888 --net bigdatanet adrianw424/hadoop:latest`
<br>
<br>
`docker exec -it hadoop bash`
<br>
<br>
`sudo su hadoop`
<br>
<br>
`cd`
<br>
<br>
`start-all.sh`
<br>
<br>
`hiveserver2`
<br>
(Note that hiveserver2 should not be terminated. Otherwise, access to Hive is not possible.)
<br>
<br>

## mysql

This container is completely based on the official Docker image [mysql](https://hub.docker.com/_/mysql). To make the data accessible to users, it is imported into a database of the RDMS MySQL. MySQL is in this container.
<br>
<br>
### Procedure (to start Docker container and get it work):
`docker run --name mysql -p 3306:3306 --net bigdatanet -e MYSQL_ROOT_PASSWORD=mysql -d adrianw424/mysql:latest`
<br>
<br>

## frontend

This container is based on the Docker image [ubuntu:18.04](https://hub.docker.com/_/ubuntu), but it has been modified. It contains [scripts](https://github.com/AdrianW424/mtgWebCrawler/tree/main/004_frontend/webfrontend) for the frontend of the application.
<br>
<br>
### Procedure (to start Docker container and get it work):
`docker run -dit --name frontend -p 5000:5000 --net bigdatanet adrianw424/frontend:latest`
<br>
<br>
`docker exec -it frontend bash`
<br>
<br>
`cd`
<br>
<br>
`cd webfrontend`
<br>
<br>
`python3.8 frontend.py`
<br>
(Note that the development server should not be terminated. Otherwise, access to it is not possible.)
<br>
Now you should be able to access the frontend, by typing “[IP-Address/External-IP]:5000” into your browser.
<br>
<br>
### Access the container innards:
`cd`
<br>
<br>
`cd webfrontend`
<br>
<br>
In this folder are the files [frontend.py](https://github.com/AdrianW424/mtgWebCrawler/blob/main/004_frontend/webfrontend/frontend.py), [MySQLHandler.py](https://github.com/AdrianW424/mtgWebCrawler/blob/main/004_frontend/webfrontend/MySQLHandler.py) and the folders [static](https://github.com/AdrianW424/mtgWebCrawler/tree/main/004_frontend/webfrontend/static) and [templates](https://github.com/AdrianW424/mtgWebCrawler/tree/main/004_frontend/webfrontend/templates).
<br>
[frontend.py](https://github.com/AdrianW424/mtgWebCrawler/blob/main/004_frontend/webfrontend/frontend.py) is the main script and contains the starting point for running the web server. [MySQLHandler.py](https://github.com/AdrianW424/mtgWebCrawler/blob/main/004_frontend/webfrontend/MySQLHandler.py) contains the class **MySQLHandler** which can be used to implement MySQL database accesses. The folder [static](https://github.com/AdrianW424/mtgWebCrawler/tree/main/004_frontend/webfrontend/static) contains static elements, in this case it contains the folder [styles](https://github.com/AdrianW424/mtgWebCrawler/tree/main/004_frontend/webfrontend/static/styles) and in it again the file [style001.css](https://github.com/AdrianW424/mtgWebCrawler/blob/main/004_frontend/webfrontend/static/styles/style001.css). In [style001.css](https://github.com/AdrianW424/mtgWebCrawler/blob/main/004_frontend/webfrontend/static/styles/style001.css) design data for the displayed window are stored. The [templates](https://github.com/AdrianW424/mtgWebCrawler/tree/main/004_frontend/webfrontend/templates) folder contains the [index.html](https://github.com/AdrianW424/mtgWebCrawler/blob/main/004_frontend/webfrontend/templates/index.html) file. This contains information about the structure of the website and is called by [frontend.py](https://github.com/AdrianW424/mtgWebCrawler/blob/main/004_frontend/webfrontend/frontend.py).
<br>
<br>
### What’s new in the container:
- Installed Python3.8 and some modules:
> - flask
> - mysql-connector-python

## Usage
After all containers have been started, Airflow can be accessed via the web frontend. This is done via the URL “[IP-Address/External-IP]:8080/admin”.
<br>
<br>
<p align="center">
<img src="https://user-images.githubusercontent.com/80892702/205283225-8a803a99-d473-4fb8-9c67-69036013120b.png">

</p>
<br>
<br>
Subsequently, the DAG must be switched on. After some time the work is completed and the data from the MySQL database can be accessed using the frontend “[IP-Address/External-IP]:5000”.
<br>
<br>
<p align="center">
<img src="https://user-images.githubusercontent.com/80892702/205284725-362a938f-4b17-4fcd-90a4-a24f0e2d3f81.png">

</p>
<br>
<br>
In the search bar you can now enter terms to be searched for in the database. For example, "Abandon" can be entered. The result of this search is shown in the following image.
<br>
<br>
<p align="center">
<img src="https://user-images.githubusercontent.com/80892702/205283356-c724bb6b-6ce7-48ca-94fe-44b8fef3822b.png">

</p>


