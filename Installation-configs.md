Silence uses systemd services to make everything work. 

# silence - nginx website file
You will need to change the proxy_pass line.  You should only have to change "CHANGEME" to your username if you cloned Silence to your home directory
```code
server {
       listen 127.0.0.1:8080 default_server;  <---  Only change this line if you changed your torrc port, this shouldn't affect most people
       server_name silence;

       location / {
         include proxy_params;
         proxy_pass http://unix:/usr/share/silence/silence.sock;
         allow 127.0.0.1;
         deny all;
       }
     }
```

# silence.service - systemd service file
Similarly to the nginx website config, you will need to change the paths below to the correct Silence path. 
```code
[Unit]
Description=silence service
Requires=silence.socket
After=network.target

[Service]
User=silencedaemon
Group=www-data
WorkingDirectory=/usr/share/silence
Environment="PATH=/usr/share/silence/virtualenvironment/bin"
ExecStart=/usr/share/silence/virtualenvironment/bin/gunicorn --access-logfile - --workers 3 --bind  unix:/usr/share/silence/silence.sock wsgi:app 

[Install]
WantedBy=multi-user.target
```
# silence.socket - Silence socket file
Again, you will need to change the line below to the Silence path
```code
[Unit]
Description=silence socket

[Socket]
ListenStream=/usr/share/silence/silence.sock 

[Install]
WantedBy=sockets.target
```
# torrc 

The torrc file handles the Tor protocol and doesn't need to be changed unless you already host Tor services on your device or have port 8080 in use.  If you do, you will need to change the torrc file given to allow your service to work alongside Silence, for example, setting silence on port 8081 and changing the nginx website to accept data from port 8081 instead of 8080.