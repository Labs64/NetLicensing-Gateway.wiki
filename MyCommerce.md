# Introduction
Subsequent description assumes you're familiar with [[NetLicensing setup]].

Integration with [MyCommerce](https://www.mycommerce.com/) uses [Remote Code Generator](http://help.mycommerce.com/add-topics/product-setup/211-prodsetup-licensingoptions#remote). NetLicensing Gateway returns licensee number as license code.

**Option 1:** a new licensee is created for every MyCommerce purchase. MyCommerce allows to purchase several products at once (in the same shopping cart), in this case all these MyCommerce products must be mapped to a single NetLicensing product, and all will be associated with the same licensee. Accordingly, MyCommerce will return the same license code several times.

**Option 2:** MyCommerce product may be configured to add licenses to an existing licensee, instead of creating a new one. To use this functionality, custom field with the name 'LICENSEENUMBER' (not case sensitive) must be configured for this product.

# Limitations
* Quantity is not supported (assuming 1)
* For multiple products in the same shopping cart, same NetLicensing product must be used

# URL format
 https://{user}:{pass}@{baseUrl}/mycommerce/codegen/{productNumber}?{param}={val}&{param}={val}&...
* {user} - NetLicensing user name
* {pass} - NetLicensing password
* {baseUrl} - NetLicensing Gateway base URL (tbd)
* {productNumber} - replace with the actual product number from NetLicensing
* request params ({param}={val}):
    * licenseTemplateNumber - license will be created from each specified license template. Multiple allowed.
    * saveUserData - "true" will trigger saving of the user data passed by MyCommerce with the created licensee as custom properties. Default is "false".

# Configuring MyCommerce
We assume you have successfully signed up to MyCommerce and activated your account.
#### Step 1: Create your products
* Click on **Create Product** and choose **Product**
    [[images/2016-12-29_12-45-27.png]]
* Configure **Details** of your product
    [[images/2016-12-29_12-49-36.png]]
* Configure **Description**, **Marketing** (if necessary)

#### Step 2: Configure **Delivery**
* Click on **Edit** in Delivery section
    [[images/2016-12-29_13-00-40.png]]
* Choose **License key** and click **Add**
    [[images/2016-12-29_13-02-22.png]]
* Select **Key generator via a URL**, enter URL (see above) and choose **UTF-8** in **Key generator version**.
    [[images/2016-12-29_13-13-30.png]]

#### Step 3: Solution for Subscription renewal
#### Step 4: Verify order confirmation page