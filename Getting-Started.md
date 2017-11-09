# Getting started

## Get your Google API key

Without using a Google API key to have limited number of request to google API, it prevents the addon to work sometimes because the Google API response with an error when trying to get places information.

![API key error](https://i.imgur.com/VvVv0i2.png)

 You can get a API KEY [here](https://developers.google.com/maps/documentation/javascript/get-api-key)




After you get your Google API Key, you have to add it to the `google-place-autocomplete` configuration, which is done in the `<app-folder>/config/environment.js`

```javascript
/* eslint-env node */
'use strict';

module.exports = function(environment) {
  let ENV = {
    modulePrefix: 'dummy',
    environment,
    rootURL: '/',
    locationType: 'auto',
    EmberENV: {
      FEATURES: {
        // Here you can enable experimental features on an ember canary build
        // e.g. 'with-controller': true
      },
      EXTEND_PROTOTYPES: {
        // Prevent Ember Data from overriding Date.parse.
        Date: false
      }
    },

    APP: {
      // Here you can pass flags/options to your application instance
      // when it is created
    },

    'place-autocomplete' : {
       key: '<PUT YOUR GOOGLE API KEY HERE WITHIN QUOTATION MARKS>'
    }
  };

  if (environment === 'development') {
    // ENV.APP.LOG_RESOLVER = true;
    // ENV.APP.LOG_ACTIVE_GENERATION = true;
    // ENV.APP.LOG_TRANSITIONS = true;
    // ENV.APP.LOG_TRANSITIONS_INTERNAL = true;
    // ENV.APP.LOG_VIEW_LOOKUPS = true;
  }

  if (environment === 'test') {
    // Testem prefers this...
    ENV.locationType = 'none';

    // keep test console output quieter
    ENV.APP.LOG_ACTIVE_GENERATION = false;
    ENV.APP.LOG_VIEW_LOOKUPS = false;

    ENV.APP.rootElement = '#ember-testing';
  }

  if (environment === 'production') {

  }

  return ENV;
};

```

Now you are able to make requests to the Google API without problems. 

## How to use the component inside a template

### The route

Let's say you have a route called `application.js`, this route is going to get your model information, which is going to be available in your controller.

```javascript

import Ember from 'ember';

const { Route } = Ember;

export default Route.extend({

  model() {
    return this.store.createRecord('fake-model');
  }
});

```
### The controller

You have a controller called `application.js`, which is going to handle user interaction. In the controller you can defined a place changed callback action which is going to be called when the user is requesting information about a place. If the place is found the callback action is going to be called and the place information is going to be send as parameter. 

Our place changed callback action is going to be called: `placeChanged`. the place information sent to the action has the same structure that you can find in the readme. You can see the structure [here](https://developers.google.com/places/web-service/details)

You can also define an action callback which is going to be called when a `focusOut` event happens. Our `focusOutCallback` function is going to be called `done`

```javascript
import Ember from 'ember';

const { Controller } = Ember;

export default Controller.extend({

  fullAddress: null,
  googleAuto: null,
  restrictions: {country: "co"},

  actions:{
    done(){
      Ember.$('#message').fadeOut(500, () => {
        this.set('message', 'Focus out');
      }).fadeIn(500);
    },
    placeChanged(place) {
      this.set('placeJSON', JSON.stringify(place, undefined, 2));
      this.set('googleAuto', 'done');
      if (place.adr_address) {
        let regexp = /(<span(?: \w+="[^"]+")*(?: \w+="[^"]+")*>([^<]*)<\/span>)/g,
            fullAddress = place.adr_address.replace(regexp, "$2");
        this.set('cleanFullAddress', fullAddress);
      }
      this.set('fullAddress', place.adr_address);
    }
  }
});
```

Now that we have defined our callback functions and we have setup the route to get the model information, we have all the information we need to use the `ember-place-autocomplete` component in the `application.hbs`

In this example every time a focus out event happen, the message is going to fade out and fade in. If the place change: 

* the formatted full address is going to be displayed
* the clear string of the full address is going to be displayed below the formatted address 
* the full place information object is going to be displayed below the input text

```hbs
<p id="message">Message: {{message}}</p>
<p>Full adddress from JSON sent to the callback: {{{fullAddress}}}</p>
<p>Clean string: {{cleanFullAddress}}</p>
<p> Model address: {{model.address}}</p>
<div class="test-place-autocomplete-container" data-google-auto="{{googleAuto}}">
  {{place-autocomplete-field
    value= model.address
    handlerController= this
    inputClass= 'place-autocomplete--input'
    focusOutCallback="done"
    placeChangedCallback="placeChanged"
    placeholder="Custom placeholder"
  }}
</div>
<pre style="font-size: 6px;">
  {{placeJSON}}
</pre>
```


