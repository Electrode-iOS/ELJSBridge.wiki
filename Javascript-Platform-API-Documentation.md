NativeBridge
---------------

### Standard API signature
All API methods accept 2 parameters ```(options, callback)```

The options parameter is an object will contain attributes that are specific to the particular API method.

The callback parameter is a function which will always accept 2 parameters ```function(error, response)```.

If an error occurs, the ```response``` parameter will be ```undefined``` and the ```error``` parameter will contain an object with the ```code``` and ```message``` attributes.  Both of these attributes will be specific to the particular method and will be documented in further detail for each mehthod.

With a success condition, the ```response``` parameter will be the response from the particular API method (and documented in further detail for each method) and the ```error``` parameter will be ```undefined```.

All parameters are required unless they are documented as optional.

### Methods
#### core API (no namespace)

##### dialog
Displays a modal dialog with a title, message and buttons

***options***

* title: (string) the alert dialog title
* message: (string) the alert dialog main content
* actions: (array) an array of hash values ```{id, label}``` representing the dialog buttons
  * id: (string) button id for the callback
  * label: (string) the button label

***response***
```function(id)``` executed when any button is clicked.  

* id: (string) the id of the button that was clicked

***example***

```javascript
  NativeBridge.dialog({
    title: 'This is the alert dialog title',
    message: 'This is the alert dialog message',
    actions: [{
        id: 'ok',
        label: 'Ok'
    }, {
        id: 'cancel',
        label: 'Cancel'
    }]
  }, function(error, id) {
    // there are no dialog specific errors
    if (id === 'ok') {
        // Ok button was clicked
    } else if (id === 'cancel') {
        // Cancel button was clicked
    }
  });
```

##### share
Initiates the native share functionality

***options***

* message: (string) the share message
* url: (string, optional) the url to share

***response***

boolean value indicating whether the user completed the sharing

FIXME: should we/can we provide an identifier for the application that the messages was shared to?

***example***

```javascript
NativeBridge.share({
  message: 'This is the message to be shared',
  url: 'This is the url to be shared'
}, function(error, shared) {
  if (shared) {
    // the share was completed
  } else {
    // the share was not completed
  }
});
```

#### navigation API ("navigation" namespace)

FIXME: do we want to deal with page transitions here?

##### pushState
Notification that a new path was pushed into the browsing history.

***options***

* path: (string) The specific URL path that was pushed (addition to browsing history).  It will not begin with a root ```/``` character.

***response***

This is a notification only.  The response will ```undefined```.

***example***

```javascript
NativeBridge.navigation.pushState({
  path: 'the/path'
});
```

##### replaceState
Notification that a new path replaced the current path in the browsing history (no addition to browsing history).  The signature will be exactly the same as the ```pushState``` method.
