```js
server {
  listen 80;
  root xxxxx;

  location / {
    set $render 0;
    if ($http_user_agent ~* "googlebot|bingbot|Baiduspider|360Spider|Sogou web spider|Bytespider") {
      set $prerender 1;
    }


    if ($prerender = 1) {
      set $prerender "127.0.0.1:3001";
      proxy_pass http://$prerender/render?url=$scheme://$host$request_uri;
    }

    if ($prerender = 0) {
      rewrite .* /index.html break;
    }

  }
}

```