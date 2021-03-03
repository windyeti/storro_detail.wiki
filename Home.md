## ActionCable <-- --> ActiveJob
time: _smoke twice_ <br/>
**ruby 2.4.4, rails: 5.0.7.2**

**1. _#application.js_**
```
//= require jquery
//= require jquery_ujs
//= require turbolinks
//= require action_cable
//= require_self
//= require_tree .

var App = App || {};
App.cable = ActionCable.createConsumer();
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

**7. _#config/environments/production_**
```
  config.action_cable.url = 'ws://104.xxx.xx.xxx/cable'
  config.action_cable.allowed_request_origins = [ 'http://104.xxx.xx.xxx', 'https://104.xxx.xx.xxx' ]
```
**_#config/environments/development_**
```
config.action_cable.allowed_request_origins =  ['http://localhost:3000', 'http://127.0.0.1:3000']
```