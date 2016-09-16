# Table of Contents
The Try.com Integration consists of a Drop-In UI and an optional server-side integration. This is how can support super quick (2 lines of code) integrations all the way up to full sophisticated integrations. If we have a plugin for your platform, you get a sophisticated integration for free!

1. Create Merchant Account
1. Installation
 1. Drop-In UI
    1. Javascript SDK
        1. Initialize SDK
        1. (Optional) Checkout with Try.com (Express Checkout button)
        1. (Optional) Try Button
     1. _iOS (Coming Soon)_
 1. Create Order
     1. Manual (no integration required, but not recommended)
     1. [[Shopify|https://paper.dropbox.com/doc/Try.com-Shopify-Integration-jx5rH6vD58Cq0ZYYF4TsL]]
     1. Other Popular Platforms
     1. [Custom Installation (any platform)](https://paper.dropbox.com/doc/Try.com-Integration-Guide-jV2XOoSywXVfiEllNwDbB)
         1. Create Order Using Try.com Checkout Data
         1. Receive Risk Decision
         1. Order Fulfillment
         1. (Optional) Cancel Order
 1. (Optional) Returns RMA Integration
     1. Obtain Return Tracking Number
         1. Return Label in box
         1. Return Label not in box
     1. Return Parcel Created
 1. (Optional) Reconcile Returns
1. Configure Emails
1. [[Analytics Guide|analytics-guide]]
     1. [[Frontend Analytics Docs|frontend-analytics-docs]]
     1. _Server-side Analytics (Coming Soon)_

# Integration Guide
Integration with Try.com is as simple as dropping in a link, or as sophisticated as you want it to be, we support the full gamut of integration options.

## Step 1. Create a Merchant Account

* Go to <https://try.com/merchants/new> to create your Merchant Account
* Contact <engineering@try.com> to gain access to the Merchant Portal

## Step 2. Install

To make installation easy, we've built plugins for popular ecommerce platforms which gives you an advanced integration quickly and easily.

### Installation Instructions by Platform:
* [[Shopify|https://paper.dropbox.com/doc/Try.com-Shopify-Integration-jx5rH6vD58Cq0ZYYF4TsL]]
* Magento (coming soon)
* Hybris (coming soon)
* Demandware (coming soon)
* Onestop (coming soon)
* SPREE (coming soon)
* IBM Websphere (coming soon)
* ATG (coming soon)
* GSI Commerce (coming soon)

or if you have a custom ecommerce system, you can use our SDKs for any language and use our custom guide:

* [Custom Installation (any platform)](https://paper.dropbox.com/doc/Try.com-Integration-Guide-jV2XOoSywXVfiEllNwDbB)

## Step 3. Configure Emails

There are 5 types of emails you can enable and configure. You also need to configure Global Email settings which apply to all emails, for things like your logo etc...

* Global Email Settings
* Order Success
* Parcel Shipped
* Parcel Delivered
* Return Reminder
* Return Label Created

#### Configure via Merchant Portal
You have the option of turning any one of these emails on or off, as well as the ability to customize the content, and to: from: reply-to: subject: fields directly from the Merchant Portal. Be sure to test each of these before you go-live.

#### Completely Custom Emails (advanced)
We already provide a significant amount of customization, but if you prefer to power your own emails, we are able to support that by exposing webhooks to you for each transactional event.


