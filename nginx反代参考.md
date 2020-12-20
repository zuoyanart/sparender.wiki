```js
server {
  listen 80;
  root XXXXXX/dist/home;

  location / {
    try_files $uri @render;
  }

  location @render {
    set $render 0;
    if ($http_user_agent ~* "googlebot|bingbot|Baiduspider|360Spider|Sogou web spider|Bytespider") {
      set $render 1;
    }

    if ($uri ~* "\.(js|css|xml|less|png|jpg|jpeg|gif|pdf|doc|txt|ico|rss|zip|mp3|rar|exe|wmv|doc|avi|ppt|mpg|mpeg|tif|wav|mov|psd|ai|xls|mp4|m4a|swf|dat|dmg|iso|flv|m4v|torrent|ttf|woff|svg|eot)") {
      set $render 0;
    }


    if ($render = 1) {
      set $render "127.0.0.1:3001";
      rewrite .* /$scheme://$host:$server_port$request_uri? break;
      proxy_pass http://$render;
    }

    if ($render = 0) {
      rewrite .* /index.html break;
    }

  }
}


```