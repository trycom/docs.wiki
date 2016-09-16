### Javascript SDK
We have exposed `TrySDK.analytics.onTrack`, make sure you call it after the TrySDK has been initialized (for that you need to define a `window.tryAsyncInit` function)

Concrete example

```html
<script>
window.tryAsyncInit = function() {
  TrySDK.analytics.onTrack(function(eventName, payload){
    //_ga.push(...)
  })
}
</script>
```

`TrySDK.analytics.offTrack(cb)` is also exposed to remove the callback.  
`onTrack` returns the callback you passed for convenience

```javascript
var analyticsCb = function(eventName) {
  _ga.push(...)
}
TrySDK.analytics.onTrack(analyticsCb)
TrySDK.analytics.offTrack(analyticsCb)

// The following is the same, 
// but using the convenience of an anonymous function
var cb = TrySDK.analytics.onTrack(function(...))
TrySDK.analytics.offTrack(cb);
```

All events come with a minimum payload of:
```javascript
{
  url: String,
  anonymousId: String, // A volatile (not persisted in our DB) way of identifying a unique visitor, to track him post-registration
  userId: Option[String], // Only defined if the user is logged in
  context: {
    library: 'Try.com SDK',
    version: String
  }
}
```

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