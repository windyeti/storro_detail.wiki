## ActionCable <-- --> ActiveJob
time: _smoke twice_ <br/>
**ruby 2.4.4, rails: 5.0.7.2**

**1. _application.js_**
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

**2. _routes.rb_**
```mount ActionCable.server => '/cable'```

**3. _application.html.erb_**
```<%= action_cable_meta_tag %>```

**444444. Create Job**
```r g channel HardJob```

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

