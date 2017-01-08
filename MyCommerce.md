# Introduction
Subsequent description assumes you're familiar with [[NetLicensing setup]].

Integration with [MyCommerce](https://www.mycommerce.com/) uses [Remote Code Generator](http://help.mycommerce.com/add-topics/product-setup/211-prodsetup-licensingoptions#remote). NetLicensing Gateway returns licensee number as license code.

Normally, a new licensee will be created for every MyCommerce purchase. MyCommerce allows to purchase several products at once (in the same shopping cart), in this case all these MyCommerce products must be mapped to a single NetLicensing product, and all will be associated with the same licensee. Accordingly, MyCommerce will return the same license code several times.

MyCommerce product may be configured to add licenses to existing licensee, instead of creating a new licensee. To use this functionality, custom field with the name 'LICENSEENUMBER' (not case sensitive) must be configured for this product.

# Limitations
* Quantity is not supported (assuming 1)
* For multiple products in the same shopping cart, same NetLicensing product must be used

# URL format
{baseUrl}/mycommerce/codegen/{productNumber}?{param}={val}&{param}={val}&...
* {baseUrl} - NetLicensing Gateway base URL (tbd)
* {productNumber} - replace with the actual product number from NetLicensing
* request params:
    * licenseTemplateNumber - license will be created from each specified license template. Multiple allowed.
    * saveUserData - "true" will trigger saving of the user data passed by MyCommerce with the created licensee as custom properties. Default is "false".
