## ActionCable <-- --> ActiveJob
time read: _smoke twice_ <br/>
**ruby 2.4.4, rails: 5.0.7.2**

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
