# Configuration

## Contents
* [Preferences](#preferences)
* [Email templates](#emailtemplates)
* [Invoice settings](#invoicesettings)
* [Gateways](#gateways)


***

### <a name="preferences">Preferences</a>
The preferences page is used to setup general preferences like shop name, currency, units and so on.

#### General
This tab enables you to set several captions, the shop currency and it's format, the weight unit and if and how a userclass should be assigned after a purchase.

#### Shipping
Use this tab to define your shipping options. You can en-/disable the shipping calculation and define quite flexible your shipping costs based on verious options.

#### Email
The contents of this tab are used on various places (Emails, Invoices, etc.).
You need to enter your name or the name of the sales department, the email address and your physical address.

#### How to order
This text will be used on the product details page as a tab. Enter here some text explaining how to order, e.g. which payment options you provide. This field is not required.

#### Admin area
You can define here the number of products and categories display in the admin area (Products, Categories list).

#### Check-out
Use this tab to define additional fields that should be displayed during the check-out process. If you have no need for additional fields, you have nothing to do here.

#### Custom CSS
If you have the need to style some elements using CSS, you can enter it here, without the need to change any files. Please make sure to enter valid CSS, as it may break your site. You should know what you do... 

#### Tax
The Tax menu is used to define if any tax should be calculated. 
When enabled, you need to define the Business country! 
If you have business customers and need to check the VAT id (EU Only!), you should enable this too.
Check the Tax classes, as at least the 3 default classes (none, reduced and standard) should be defined with the tax values of your country. 

#### Menu
This itab is for configuring the Vstore menu. You can define from which category the products should be displayed and how many.


***


### <a name="emailtemplates">Email templates</a>
In this menu, you can configure and edit the emails used for "Order confirmation", "Order completed", "Order cancelled" and "Order refunded".
There are several placeholders that can be used in the templates. To find out which placeholders are available, click on the "Field options" button on the bottom right.
If you want to reset the template to it's intial value, click on the button "Reset template" in the top right corner.


***


### <a name="invoicesettings">Invoice settings</a>
#### Preferences
Use this page to define some strings used on the invoice like title, subject, invoice nr. prefix, date format and payment deadline.
The field "Next invoice number" shows usually the next free invoice number. Defining a smaller number will be ignored during the next creation and the next free number will be used. If you define a higher number (e.g. the number was 10 and you set it to 1000), the next invoice will use the higher number. Decreasing the number afterwards will NOT work!

#### Template
* Hint
  * This text will be rendered on the invoice directly below the items and can be used to add additional information to the invoice.
* Finishing phrase
  * Usually something like "Thanks for your business" and so on. Will be rendered below the hint and/or the items.
* Footer content
  * The footer of the invoice is devided into 4 "cells" that can be used to display some information like contact, tax and bank information. Do not enter to much text as the space is limited (max. 5 rows). This fields will be rendered on every page.


***


### <a name="gateways">Gateways</a>
Here you can configure the payment gateways you want to provide to your customers.
Currently PayPal Express,PayPal REST, Mollie and a normal "manual" Bank Transfer are available.
All serices require a registration on their site to be able to access their web api's.

#### PayPal Express
* First, you need a PayPal account that has [NVP/SOAP-API-Integration](https://www.paypal.com/businessprofile/mytools/apiaccess/firstparty/signature). You can find it in your PayPal account in the "Tools"->"All tools" menu and from there on the "API-access" page.
* Copy the generated values for Username, Password, Signature from PayPal in the corresponding fields on the "Paypal Express" tab.
* Do not forget to enable the payments.
* To use the testmode, you need to create the values for Username, password and signature using the [PayPal Developers}(https://developer.paypal.com/) website.
* Refunding can be done automatically.
* For prices and fee's visit the payPal website!

#### PayPal REST
* First, you need a PayPal account that has [REST-API apps](https://developer.paypal.com/developer/applications/). You can find it in your PayPal account in the "Tools"->"All tools" menu and from there on the "API-access" page.
* Copy the generated values for Client Id, Secret from PayPal in the corresponding fields on the "Paypal Express" tab.
* Do not forget to enable the payments.
* To use the testmode, you need to create the values for Client Id and Secret using the [PayPal Developers](https://developer.paypal.com/) website.
* Refunding can be done automatically.
* For prices and fee's visit the payPal website!

#### Mollie
* [Mollie](https://www.mollie.com/en/) is a payment service providing several payment gateways like SOFORT banking, iDeal, etc. and accepts only &euro; payments. You need to setup an account on their site to be able to process the payments.
* Once you have registered on their site, you need to enable the payment gateways you want to use on the their site first, before enabling them in Vstore!
* Refunding can be done automatically (if the used payment method supports this).
* For prices and fee's visit their website!

#### Bank transfer
* This is the only payment option, that not automatically marks an order as paid. 
* Using this payment method means, the customer will get your bank information you provided in the corresponding field and you need to check your bank account manually if the money has been transfered. 
* Once the money has been received, you have to update the order manually to be paid and/or complete.
* Refunding must also be done manually.