### Javascript SDK
We have exposed `TrySDK.analytics.onTrack` for piping analytics events to you. Make sure you call it after the TrySDK has been initialized (for initializing the Javascript SDK you will already have defined a `window.tryAsyncInit` function)

##### Register and Optionally Remove Callbacks

```html
<script>
window.tryAsyncInit = function() {

  // register a callback
  var myCustomCallback = TrySDK.analytics.onTrack(function(eventName, payload) {
    // this callback is triggered every time an analytics event is fired

    // so for example you can pipe all events to Google Analytics
    ga('send', {
      hitType: 'event',
      eventCategory: 'Try.com',
      eventLabel: 'Home-Try-On-Campaign-5451',
      eventAction: eventName,
    });

    // if you also want to single out the conversion events and fire a specific snippet only on conversion
    if(eventName === 'try_button.try_successful.viewed' || eventName === 'try_button.try_over_limit.viewed') {
      // trigger conversion scripts here
    }

  });

  // You can register as many callbacks as you like

  // Since `onTrack()` returns the reference to your callback
  // You can also remove callbacks by passing in that reference to `offTrack`
  if(someReasonToStopPiping === true) {
    `TrySDK.analytics.offTrack(myCustomCallback)`;
  }

}
</script>
```


All events come with a minimum payload of:
```javascript
{
  url: String,
  userId: Option[String], // Only defined if the user is logged in
  context: {
    platform: 'js-sdk',
    version: String
  }
}
```


### Express Checkout Analytics Events
TBD


### Try Button Analytics Events

The payload might be extended with additional data depending on the event (see the table below).


| Event Name    | Payload       | Description  |
| ------------- |:-------------:| -----:|
| `try_button.viewed`|  | When the Try Button appears on a product page |
| `try_button.clicked`|  | When the Try Button is clicked |
| `try_button.register.via_email.viewed` | | When the user toggled the email registration screen |
| `try_button.register.via_facebook.viewed` | | When the user landed (or toggled back) the main splash screen (which only offers Fb register) |
| `try_button.product_detail.viewed` |  | Whe the main product detail view appears (implies the user is logged in) |
| `try_button.shipping_address.create_new.viewed` | | When the user clicked 'Add new shipping address' |
| `try_button.product_detail.selected_size`| size | When the user picked a size |
| `try_button.product_detail.removed_size` | size | When the user removed a size |
| `try_button.cell_phone.create_new.viewed` | | When the add phone number screen appears |
| `try_button.card.create_new.viewed` | |  When the new credit card screen appears |
| `try_button.addresses.viewed` | | Happens during the 'Add Credit Card' process, the user listed his addresses to pick one as billing |
| `try_button.billing_address.create_new.viewed` | | When the new billing address form appears |
| `try_button.try_successful.viewed` | | When the Try success screen appears (under limit) |
| `try_button.try_over_limit.viewed` | | When the Try over limit screen appears |
| `try_button.try_successful.edit_trys.clicked` | |  When the user clicks 'My Trys' on that last screen |
| `try_button.try_successful.custom_action.clicked` | | When the user clicks your custom button on that last screen |