## Получение сообщений об окончании бекграундного процесса
time: _smoke twice_ <br/>
**ruby 2.4.4, rails: 5.0.7.2**

**0. _кнопка для вызова метода_**
```remote: true``` <br>
**_#view.js.erb_**
```$('body').prepend('<div class="process_start"> ====>>>> PROCESS START <<<<=====</div>')```

**1. _#application.js_**
```
//= require jquery
//= require jquery_ujs
//= require turbolinks # можно и без turbolinks ===>>>> $(document).ready(function() {})
//= require action_cable
//= require_self
//= require_tree .

var App = App || {};
App.cable = ActionCable.createConsumer();
```

**2. _#config/cable.yml_**
```
development:
  adapter: postgresql

test:
  adapter: postgresql

production:
  adapter: postgresql
```

**2. _#routes.rb_**
```mount ActionCable.server => '/cable'```

**3. _#application.html.erb_**
```<%= action_cable_meta_tag %>```

**4. Create Channel**

```r g channel Notification```

_#/channel/notification_channel.rb_
```
class NotificationChannel < ApplicationCable::Channel
  def follow
    stream_from "finish_process"
  end
end
```

**5. _#assets/javascript/notification.js_**
```
$(document).on('turbolinks:load', function() {
  App.cable.subscriptions.create({channel: 'NotificationChannel'}, {
    connected: function() {
      this.perform('follow')
    },
    received: function(data) {
      $('.process_start').remove();
      $('body').prepend("<div>>>>>>>>>>>>>> ЗАКОНЧЕН " + data.process_name +"<<<<<<<<<<<<<<<<<<<<<</div>")
    }
  });
});
```
**6. Create Job**
```r g job Hard```

_#/jobs/hard_job.rb_

```
class HardJob < ApplicationJob
  queue_as :default

  def perform(process_name)
    # some hard code
    ActionCable.server.broadcast 'finish_process', {process_name: process_name}
  end
end
```
_ActionCable.server.broadcast_ может быть запущен из Модели, Контроллера, Сервиса
в нашем случае он помещен в метод HardJob#perform,
который вызывается в коде ```HardJob.perform_later```

**7. _#config/environments/production_**
```
  config.action_cable.url = 'ws://104.xxx.xx.xxx/cable'
  config.action_cable.allowed_request_origins = [ 'http://104.xxx.xx.xxx', 'https://104.xxx.xx.xxx' ]
```
**_#config/environments/development_**
```
config.action_cable.allowed_request_origins =  ['http://localhost:3000', 'http://127.0.0.1:3000']
```
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++ <br>
Настройка Nginx <br>
у меня заработало только с ней <br>
**_sudo vim /etc/nginx/sites-available/default_**

```
upstream app {
server unix:/tmp/unicorn.NAME_YOUR_APP.sock fail_timeout=0;
}
server {
listen 80;

access_log /var/log/nginx/access.log;
error_log /var/log/nginx/error.log;
large_client_header_buffers 8 32k;

server_name localhost;
root /var/www/NAME_YOUR_APP/current/public;
try_files $uri/index.html $uri @app;

location @app {
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-NginX-Proxy true;
proxy_buffers 8 32k;
proxy_buffer_size 64k;

proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header Host $http_host;
proxy_redirect off;
proxy_pass http://app;
}

# enables WS support

location /cable {

proxy_pass http://app;
proxy_http_version 1.1;
proxy_set_header Upgrade websocket;
proxy_set_header Connection Upgrade;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}

error_page 500 502 503 504 /500.html;
client_max_body_size 4G;
keepalive_timeout 10;
}
```

