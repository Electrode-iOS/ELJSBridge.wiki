NativeBridge
---------------

### Methods
##### navigation

There are no explicit methods to communicate navigation.  The native owner will listen for pushState and replaceState changes in the WebContainer for these events.


##### dialog
Displays a modal dialog with a title, message and buttons

```NativeBridge.dialog(options, callback)```

options

* type: one of "alert", "error", "warn", "success".  "alert" is assumed to be the default.
* title: (string) the alert dialog title
* message: (string) the alert dialog main content
* actions: (hash) an array of hash values ```{id, label, onClick}``` representing the dialog buttons
  * id: (string) optional button id for the callback
  * label: (string) the button label
  * onClick: (function) optional callback method when the button is clicked

callback
```function(id)``` executed when any button is clicked.  

* id: the id of the button that was clicked

example

```javascript
  NativeBridge.alert({
    title: 'This is the alert dialog title',
    message: 'This is the alert dialog message',
    actions: [{
        id: 'ok',
        label: 'Ok',
        onClick: function() {
            // Ok button was clicked
        }
    }, {
        id: 'cancel',
        label: 'Cancel',
        onClick: function() {
            // Cancel button was clicked
        }
    }]
  }, function(id) {
    if (id === 'ok') {
        // Ok button was clicked
    } else if (id === 'cancel') {
        // Cancel button was clicked
    }
  });
```

##### share
Initiates the native share functionality

```NativeBridge.share(options, callback)```

options

* message: (string) the share message
* url: (string) the url to share

callback ```function(shared)``` executed when the share is complete

* shared: (boolean) ```true``` if the share was successful and ```false``` otherwise

example

```javascript
NativeBridge.share({
  message: 'This is the message to be shared',
  url: 'This is the url to be shared'
}, function(shared) {
  if (shared) {
    // the share was completed
  } else {
    // the share was not completed
  }
});
```