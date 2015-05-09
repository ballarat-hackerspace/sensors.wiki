# ballarathackerspace sensors

## DHT22 Sparkcore Data Stream

### Sparkcore account

To access the data stream will require a Spark API token. To get one you need a Spark account, if you don't already have one please visit https://build.spark.io/signup and create one. Once you have your account and are logged in you can get your API (or reset it if you accidentally put it somewhere public) by clicking on the gear icon at the bottom left of the https://build.spark.io/build page and your access token will be displayed along with buttons to revoke and recreate it if needs be.

### Simple Examples

#### curl

```
$ curl -H "Authorization: Bearer ${API_TOKEN}" \
    https://api.spark.io/v1/events/ballarathackerspace.org.au
:ok                                                                                 
                                                                                    
                                                                                    
event: ballarathackerspace.org.au/humid                                             
data: {"data":"44.50","ttl":"60","published_at":"2015-05-09T09:56:44.807Z"}                                                         
                                                                                    
event: ballarathackerspace.org.au/temp                                              
data: {"data":"20.60","ttl":"60","published_at":"2015-05-09T09:56:44.807Z"}                                                         
                                                                                    
event: ballarathackerspace.org.au/dewpoint                                          
data: {"data":"8.08","ttl":"60","published_at":"2015-05-09T09:56:45.034Z"}                                                          
```

#### node.js

##### index.js

```javascript
var sparkCoreAPIToken = "<YOUR_API_TOKEN_HERE>";

/* -------------------------------------------------------------- */

var EventSource = require('eventsource');
var eventSourceHeaders = { headers:
      {'Authorization': 'Bearer ' + sparkCoreAPIToken } };
var source = new EventSource('https://api.spark.io/v1/events',
      eventSourceHeaders);

source.addEventListener('ballarathackerspace.org.au/temp', function(e) {
  temp = JSON.parse(e.data);
  console.log("temperature=" + temp.data);
}, false);

source.addEventListener('ballarathackerspace.org.au/humid', function(e) {
  humidity = JSON.parse(e.data);
  console.log("humidity=" + humidity.data);
}, false);

source.addEventListener('ballarathackerspace.org.au/dewpoint', function(e) {
  dewpoint = JSON.parse(e.data);
  console.log("dewpoint=" + dewpoint.data);
}, false);

source.addEventListener('open', function(e) {
  console.log("eventSource connection opened");
}, false);

source.addEventListener('error', function(e) {
  if (e.readyState == EventSource.CLOSED) {
    console.log("eventSource connection closed");
  }
  console.log(e);
}, false);

console.log("Waiting for events...");
```

##### run script

```
$ npm install --save eventsource
$ node index.js
Waiting for events...
eventSource connection opened
humidity=44.50
temperature=20.70
dewpoint=8.17
```