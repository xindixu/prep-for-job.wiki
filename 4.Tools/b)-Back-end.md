## Data source and APIs:
`main.py`

Two data sources are used in this Prep-for-job project: O-Net for jobs and skills, BLS (Bureau of Labor Statistics' ) for salary data. To fully take advantage of these data sources, we used three different APIs that fits our purposes the best. 

1. ONet official API:
*used in skills, skill_info, jobs, job_info pages*

Send get requests to ONet with 1) header that specifies accept content type (application/json) and authentication key and 2) url that is built from corresponding endpoints and occupation code.

```python
headers = {"Authorization":"Basic dXRleGFzOjk3NDRxZmc=", "Accept": "application/json"}
job_info = requests.get(f"https://services.onetcenter.org/ws/mnm/careers/{code}", headers=headers)
```

Also, in order to boost loading and save api requests, we use parameters on url to implement paginations.

2. BLS official API:
*used in job_info page*

Send post requests to BLS with 1) header that specifies content type (application/json) and authentication key, 2) url endpoint, and 3) data that contains seriesid, start year, and end year. 
Seriesid is constructed as shown below: 

```python
seriesid = base + area_code + industry_code + job_code + statistic_code
```

`base` - survey id (we use wage data)
`area_code` - national, states, city level (we use national)
`industry_code` - we use all industry
`job_code` - uniform identifier for a job shared among different APIs
`statistic_code` - hourly/annual wage

3. Bls-datasets pip package:
*used in salary page*
Pull all wage data from pip package datasets for year 2017.  It returns pandas.series format which is great for doing statics. We got three arrays - job title, job code, and salary - and we zip them together and pass to jinja template.

```python 
df_oes = oes.get_data(year=2017)
detailed = df_oes[df_oes.OCC_GROUP == 'detailed']
job = detailed.OCC_TITLE.values
code = detailed.OCC_CODE.values
salary = detailed.A_MEDIAN.values
salary_info = zip(job,code,salary)
```
Multiple databases used to cache previously requested calls in order to populate the database in real time. The caches consisted of finding all matching jobs/skills/salaries and stored their corresponding template variables once called the for the first time for the sake of efficiency.


## Google Cloud Platform: (Previously used)
We moved away from Google Cloud Platform because of limitations on the virtual machine, such as rapid deployment that is available on Digital Ocean. Everyone has more experience with a traditional Linux shell than Google's Cloud Platform.

## Digital Ocean: (Currently used)
Set up to run the master git branch with all requirements installed, along with the firewall set up to allow connections of port 80 web traffic and external connections to the Postgres SQL database server, running Ubuntu.

## PostgresSQL:
PostgreSQL (or simply Postgres) is a dialect of SQL. In the project Ports are opened for external connections and multiple database schemas are set up on the flask app creation.

## SQLAlchemy: 
SQLAlchemy is an object relational mapper (ORM) for Python, which allows an app to bind easily to a database and make requests safely without having to write raw SQL and worrying about whether or not it's secure. It also allows Python to interact with a database regardless of what SQL dialect it accepts, so a programmer can use the same code to query many different kinds of databases. We used this attributes of SQLAlchemy to connect to the Postgres SQL database and provides a good interface for communicating with postgres.

## Gunicorn:
Gunicorn was used to handle WSGI requests on the Digital Ocean server. It takes the Flask app and binds it to port 80 for clients to connect. Allows multithreaded connections and is the bridge between Flask and deployment.