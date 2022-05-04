
## Creating your Python Site (Reverse Proxy Site)

We are setting up Python sites using this flow.
- We hanlde SSL termination and requests using nginx
- Python listens to 127.0.0.1 with a specific port
- Nginx reverse proxies requests to Python site 
- Systemd handles running the python and restart it in reboots

When creating a python site you need to pass the username,domain and the port for nginx to reverse proxy the requests too. The  nginx is naive in a sense that it itself cannot figure out which port your python site it listening to.

You need to pass an optional --mysql or --postgres flag to generate RDBMS credentials. By default it uses --mysql


```sh
create-site-python -u your_first_name -d my_site.com --port 11010
```

Once you have run the command and site has been succesfully setup, you need to manually setup .env file for Python to listen to that specific port. In the example command the Python site needs to listen  to 11010 port.


## Changing python Version

By defauly, the system installs almost all versions of python your app could use but the binary python is set to use the latest version of python.

At the time of writing this document, the latest python version is 3.9

If your site doesn't work with the latest version of python, run the following command to switch python version. 

```sh
toggle-python -u $username -p $version
```


## Work In Progress
- PIP Integeration
- Postgres user and database creations
- Postgres user and database deletion on delete-site
- Celery Integration
- Virtual Environments

