`/etc/nginx/sites-enabled/vearutop.p1cs.art.conf`

```
server {
    root /home/ubuntu;
    index index.html index.htm;

    error_log /home/ubuntu/photo-blog-data/error.log warn;

    location / {
        proxy_set_header X-Real-Ip $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header Host $host;
        proxy_pass http://localhost:8008;
	proxy_max_temp_file_size 0;
	proxy_buffer_size 16k;
	proxy_buffers 4 16k;
	proxy_read_timeout 90s;
        proxy_connect_timeout 90s;
        proxy_send_timeout 90s;
    }

    charset        utf-8;

    server_name vearutop.p1cs.art;

    listen 443 ssl http2; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/vearutop.p1cs.art/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/vearutop.p1cs.art/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    if ($host = vearutop.p1cs.art) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    server_name vearutop.p1cs.art;

    listen 80;
    return 404; # managed by Certbot
}
```