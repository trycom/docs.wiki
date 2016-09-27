# Table of Contents
The Try.com Integration consists of a Drop-In UI and an optional server-side integration. This is how can support super quick (2 lines of code) integrations all the way up to full sophisticated integrations. If we have a plugin for your platform, you get a sophisticated integration for free!

***

## Step 1. Create a Merchant Account

* Go to <https://try.com/merchants/new> to create your Merchant Account
* Contact <engineering@try.com> to gain access to the Merchant Portal

## Step 2. Integration

To make installation easy, we've built plugins for popular ecommerce platforms which gives you an advanced integration quickly and easily.

#### Zero Integration Option
* [[Zero Integration Guide|Zero-Integration-Guide]] (no engineering required)

#### Plugin Integration Option (One-click Install)

* [[Shopify Integration Guide|Shopify-Integration-Guide]]
* Magento (coming soon)
* Hybris (coming soon)
* Demandware (coming soon)
* Onestop (coming soon)
* SPREE (coming soon)
* IBM Websphere (coming soon)
* ATG (coming soon)
* GSI Commerce (coming soon)


or if you have a custom ecommerce system, you can use our server-side SDKs which makes it easy to work with our REST API
* Server-side SDK Integration Guide (coming soon)

or you can use our REST API directly
* [[REST API Integration Guide|REST-API-Integration Guide]]

## Step 3. Configure Emails

There are 5 types of emails you can enable and configure. You also need to configure Global Email settings which apply to all emails, for things like your logo etc...

* Global Email Settings
* Order Success
* Parcel Shipped
* Parcel Delivered
* Return Reminder
* Return Label Created

###### Email Configuration Guide
Here is an image showing examples of the transactional emails and the corresponding variables you can configure in the Merchant Portal.
![](https://s3-us-west-1.amazonaws.com/trycom/docs/01-transactional-emails/email-examples.png)

All emails are designed to work responsively across all devices.

#### Configure via Merchant Portal
You have the option of turning any one of these emails on or off, as well as the ability to customize the content, and to: from: reply-to: subject: fields directly from the Merchant Portal. Be sure to test each of these before you go-live.

#### Completely Custom Emails (advanced)
We already provide a significant amount of customization, but if you prefer to power your own emails, we are able to support that by exposing webhooks to you for each transactional event.

## Step 4. Set up Analytics

[[Analytics Guide]]
