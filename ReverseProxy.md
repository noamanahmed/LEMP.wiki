
## Creating your Reverse Proxy App

There are scenarios in which you need to expose a webui running on non standard ports on localhost to internet securely.

The best way to expose it is using nginx reverse proxy.

Lets assume you have a custom app that is listening to port 11020.

We can setup the app using this flow.
- We hanlde SSL termination and requests using nginx
- The app listens to 127.0.0.1 with a specific port
- Nginx reverse proxies requests to the app 
- The app itself should manage restarting or booting on reboots,system crashes etc.


```sh
create-site-reverseproxy -u your_first_name -d my_site.com --port 11020
```

This will make the app public using this address https://$HOSTNAME:11020/


## Caveats
- You are responsible of that app starting, restarting in reboots or in crashes. If the app is not listening to that port, nginx will start throwing 502 errors.
- SSL from nginx to the app is currently not supported. There shouldn't be any security risk if the nginx is reverse proxying the data internally.If you still think its a secruity risk a simple edit in proxy_pass configuration to file /etc/nginx/apps-available/$username.conf would fix this. By default we will NOT force nginx to only serve SSL requests. Actaully nginx will force the app to respond to only unsecured http.  
- Port selection needs to be done wisely. We are allowing full use of port range from 1024-65535 and we expect the developer/system admin to use it according to some convention or methadology
- The app itself should not listen to public interfaces. We are using UFW to block any unauthorized traffic but if your app is already listening to public IP:port, nginx would not work properly.
- The create-site-reverseproxy scripts assume that the app is in currently healthy state and would not run correctly if the app is down. It will detect the status of the app if the port specified is in being used.


## Work In Progress

- Setup monitoring for reverse proxy app
- Allow basic authentication
