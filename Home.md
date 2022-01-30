I created this Docker image because I found the official Joy maintainer’s recommended Docker configuration to be less than optimal. It recommends opening the ports to the Joy container at host level, which is completely unnecessary.

Here's how I got my Joy container working in production. This is a snippet from the entry for Joy I added to my existing docker-compose.yml file (note that this is obviously not the complete file):

```
joy:
    image: jonbaldie/joy:alpine
    tty: true
    working_dir: /var/www/joy
    command: joy server
    restart: always
```

The image defines 9001 as an exposed port, and since I added the service into my existing Docker network, the nginx service in that network connected to it without the need to globally expose a random port on my production server.

I added `tty: true` because I found that `joy server` complained about not having TTY when ran as a non-interactive container command as defined above. Thankfully that `tty: true` setting fixed it, and nginx seems happy too!

Speaking of nginx, here's the configuration file I created for my production Joy service:

```
server {
    server_name joy.jonbaldie.com;

    listen 80;
    listen [::]:80;

    return 301 https://$server_name$request_uri;
}

server {
    server_name joy.jonbaldie.com;
    
    // ... a bunch more customised settings ...

    root /var/www/joy/public;

    listen 443 ssl;
    listen [::]:443;

    // ... a bunch of SSL settings ...

    location / {
    	proxy_hide_header Upgrade;
    	proxy_pass http://joy:9001/;
    	proxy_set_header Host $host;
    	proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Another thing. I found that the default script you are given upon running `joy new [name]` works great locally. But when you hook it into your Docker network, nginx throws a "connection refused" error.

After a few minutes of searching, I remembered that the default script binds the `joy server` command to localhost only. I simply changed the last block of code in main.janet to map `0.0.0.0` instead:

```
# Server
(defn main [& args]
  (let [port (get args 1 (os/getenv "PORT" "9001"))
        host (get args 2 "0.0.0.0")]
    (server app port host)))
```

Now, it would obviously be better to map it to an internal Docker network subnet range instead. But given that we have sealed the container off from the world, this will be safe. Only nginx can connect into it.