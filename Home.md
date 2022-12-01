# Welcome to the mtgWebCrawler wiki!

The solution consists of 4 Docker containers, with different functionalities and capabilities. Explanations to these can be found below.
<br>
If you prefer reading a .docx document, you can download it [here](https://github.com/AdrianW424/mtgWebCrawler/blob/main/005_additional/Documentation/Doc-BigData.docx).
<br>
<br>

## airflow

This container is based on the Docker image [marcelmittelstaedt/airflow](https://hub.docker.com/r/marcelmittelstaedt/airflow) but has been modified. It contains all scripts and applications important for the airflow DAG. Among them is the file of the DAG and some self-programmed libs that provide functionalities for crawling, information extraction and for connecting to Hive as well as MySQL. The detailed description of the used DAG operators can be found on the [GitHub wiki](https://github.com/AdrianW424/mtgWebCrawler/wiki/Airflow---DAG).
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
> Due to version problems of the Python library "asyncio" with Python3.6, Python3.9 had to be installed additionally. “asyncio” is required by “crawler.py” to work properly. The following modules were added to Python3.9:
> - aiohttp
> - asyncio
> - bs4
> - urllib3
- The previously mentioned folders and files

## hadoop

## mysql

## frontend