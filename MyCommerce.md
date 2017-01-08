# Introduction
Subsequent description assumes you're familiar with [[NetLicensing setup]].

Integration with [MyCommerce](https://www.mycommerce.com/) uses [Remote Code Generator](http://help.mycommerce.com/add-topics/product-setup/211-prodsetup-licensingoptions#remote). NetLicensing Gateway returns licensee number as license code.

**Option 1:** a new licensee is created for every MyCommerce purchase. MyCommerce allows to purchase several products at once (in the same shopping cart), in this case all these MyCommerce products must be mapped to a single NetLicensing product, and all will be associated with the same licensee. Accordingly, MyCommerce will return the same license code several times.

**Option 2:** MyCommerce product may be configured to add licenses to an existing licensee, instead of creating a new one. To use this functionality, custom field with id 'LICENSEENUMBER' must be configured for this product.

# Limitations
* Quantity is not supported (assuming 1)
* For multiple products in the same shopping cart, same NetLicensing product must be used

# URL format
    https://{user}:{pass}@{baseUrl}/mycommerce/codegen/{productNumber}?{param}={val}&{param}={val}&...
* {user} - NetLicensing user name
* {pass} - NetLicensing password
* {baseUrl} - NetLicensing Gateway base URL (tbd, fix also in examples below)
* {productNumber} - replace with the actual product number from NetLicensing
* request params ({param}={val}):
    * licenseTemplateNumber - license will be created from each specified license template. Multiple allowed.
    * saveUserData - "true" will trigger saving of the user data passed by MyCommerce with the created licensee as custom properties. Default is "false".

#### Example 1
    URL: https://demo:demo@go.netlicensing.io/gateway/mycommerce/codegen/PFLOAT-DEMO?saveUserData=false&licenseTemplateNumber=EFLOAT01-DEMO&licenseTemplateNumber=EFLOAT02-DEMO
* demo:demo - NetLicensing credentials
* go.netlicensing.io/gateway/mycommerce/codegen/ - URL to code generator
* PFLOAT-DEMO - NetLicensing productNumber (required)
* saveUserData=false - don't save user information collected by MyCommerce with new licensee
* licenseTemplateNumber=EFLOAT01-DEMO&licenseTemplateNumber=EFLOAT02-DEMO - List of NetLicensing license template numbers (at least one required)

#### Example 2
    URL: https://username:password@go.netlicensing.io/gateway/mycommerce/codegen/PSUBS-DEMO?saveUserData=true&licenseTemplateNumber=ESUBS01-DEMO
* username:password - NetLicensing credentials
* go.netlicensing.io/gateway/mycommerce/codegen/ - URL to code generator
* PSUBS-DEMO - Product Number in netlicensing.io (required)
* saveUserData=true - save user information (such as email, last name, first name, etc.) collected by MyCommerce with new licensee as custom properties
* licenseTemplateNumber=ESUBS01-DEMO - List of NetLicensing license template numbers (at least one required)

# Configuring MyCommerce
We assume you have successfully signed up to MyCommerce and activated your account. Also necessary products / product modules / license templates are configured in NetLicensing.

#### Step 1: Create your products
* Click **Create Product** and choose **Product**
    [[images/2016-12-29_12-45-27.png]]
* Configure **Details** of your product
    [[images/2016-12-29_12-49-36.png]]
* Configure **Description**, **Marketing** (if necessary)

#### Step 2: Configure **Delivery**
* Click **Edit** in Delivery section
    [[images/2016-12-29_13-00-40.png]]
* Choose **License key** and click **Add**
    [[images/2016-12-29_13-02-22.png]]
* Select **Key generator via a URL**, enter URL (see above) and choose **UTF-8** in **Key generator version**.
    [[images/2016-12-29_13-13-30.png]]

#### Step 3: Solution for Subscription renewal
Subscription renewal requires existing licensee number to be passed to the code generator. This is accomplished by letting the user to enter it in the custom field. To configure custom field:
* Click **Additional Options**
    [[images/2016-12-29_13-50-11.png]]
* set **ID** value to **`LICENSEENUMBER`**
    [[images/2016-12-29_13-53-14.png]]
    Attention: The input field must be configured for all languages, otherwise it will disappear on the checkout page when user switches languages. When additional languages are configured, it becomes visible on the checkout page only after certain time, not immediately.

#### Step 4: Verify order confirmation page
    User should receive an order confirmation page with licensee number as license code:
    [[images/2016-12-29_14-27-39.png]]