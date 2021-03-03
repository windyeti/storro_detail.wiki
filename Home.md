## ActionCable <-- --> ActiveJob
time read: _smoke twice_ <br/>
**1. #application.js**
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
