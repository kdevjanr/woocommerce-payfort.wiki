# WooCommerce Consumer Finance
Woocommerce consumer finance is a simple and secure financing platform where your customers can do online purchases on short-term financing and repay the amount  based on specific installment plans at an interest rate offered by the financing company. For now, we have partnered with **ValU** in Egypt to offer consumer financing services.


## Before Starting
Before you start, remember:

1. Your customer should be registered with **ValU** in order to have this benefit of installments.
1. You should have a valid SHA signature, to configure signatures, refer [Signature](https://paymentservices-reference.payfort.com/docs/api/build/index.html#signature) and [Signature Calculation Tool](https://paymentservices-reference.payfort.com/docs/api/build/index.html#try-it-yourself).
1. To fetch your merchant reference and merchant access code, go to Merchant Management, search and select the test merchant account and click Security Settings.

## OTP Generate
This request to generate an OTP for the customer, where the customer should fill down his phone number in the merchant’s check-out page. ValU will generate the OTP code and send it to customer as SMS.

##  Purchase
This request allows the customer to purchase his selected items.
<https://paymentservices.payfort.com/FortAPI/paymentApi>


## URLs

   **Test Environment URL:**
   https://sbpaymentservices.payfort.com/FortAPI/paymentApi

   **Production Environment URL:**
    https://paymentservices.payfort.com/FortAPI/paymentApi


## OTP Generate
You can now generate an OTP for the customer, where the customer should fill in their phone number in the merchant’s check-out page. ValU will generate the OTP code and send it to customer as SMS.

### OTP Generate – Request

```php
error_reporting(E_ALL);
ini_set('display_errors', '1');

$url = 'https://sbpaymentservices.payfort.com/FortAPI/paymentApi';

$arrData = array(
   'merchant_reference'=>'TEST-009967',
    'merchant_identifier'=>'CycHZxVj', 
    'access_code'=>'zx0IPmPy5jp1vAz8Kpg7',
    'signature'=>'27c1303138f8718e56f311d1b3d823b5a644e6bcd4fac43d5454955b13b5b337',
    'service_command'=>'OTP_GENERATE',
    'language'=>'en',
    'payment_option'=>'VALU',
    'phone_number'=>'01220422223',
    'amount'=>'100000',
    'currency'=>'EGP',
    'include_installments'=>'YES',
    'wallet_amount'=>'500000',
    'cashback_wallet_amount'=>'300000'
);


$ch = curl_init( $url );
# Setup request to send json via POST.
$data = json_encode($arrData);
curl_setopt( $ch, CURLOPT_POSTFIELDS, $data );
curl_setopt( $ch, CURLOPT_HTTPHEADER, array('Content-Type:application/json'));
# Return response instead of printing.
curl_setopt( $ch, CURLOPT_RETURNTRANSFER, true );
# Send request.
$result = curl_exec($ch);
curl_close($ch);
# Print response.
echo "<pre>$result</pre>";
```



```python
import urllib
import urllib2
import json

url = 'https://sbpaymentservices.payfort.com/FortAPI/paymentApi';

arrData = {
   'merchant_reference':'TEST-009967',
    'merchant_identifier':'CycHZxVj', 
    'access_code':'zx0IPmPy5jp1vAz8Kpg7',
    'signature':'27c1303138f8718e56f311d1b3d823b5a644e6bcd4fac43d5454955b13b5b337',
    'service_command':'OTP_GENERATE',
    'language':'en',
    'payment_option':'VALU',
    'phone_number':'01220422223',
    'amount':'100000',
    'currency':'EGP',
    'include_installments':'YES',
    'wallet_amount':'500000',
    'cashback_wallet_amount':'300000'
};


values = json.dumps(arrData)
data = urllib.urlencode(values)
req = urllib2.Request(url, data)
response = urllib2.urlopen(req)
page = response.read()
print page + '\n\n'
```


```ruby
require 'json'
require 'net/http'
require 'net/https'
require 'uri'
require 'openssl'
arrData = {
   'merchant_reference'=>'TEST-009967',
    'merchant_identifier'=>'CycHZxVj', 
    'access_code'=>'zx0IPmPy5jp1vAz8Kpg7',
    'signature'=>'27c1303138f8718e56f311d1b3d823b5a644e6bcd4fac43d5454955b13b5b337',
    'service_command'=>'OTP_GENERATE',
    'language'=>'en',
    'payment_option'=>'VALU',
    'phone_number'=>'01220422223',
    'amount'=>'100000',
    'currency'=>'EGP',
    'include_installments'=>'YES',
    'wallet_amount'=>'500000',
    'cashback_wallet_amount'=>'300000'
};
arrData.each {|key, value|
  puts key +value ;
}

arrData = arrData.to_json
uri = URI.parse("https://sbpaymentservices.payfort.com/FortAPI/paymentApi")
http = Net::HTTP.new(uri.host, uri.port)
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE
request = Net::HTTP::Post.new("/v1.1/auth")
request.add_field('Content-Type', 'application/json')
request.body = arrData
response = http.request(request)

```

```java
String jsonRequestString = "{\n    \"merchant_reference\":\"TEST-009967\",\n    \"merchant_identifier\":\"CycHZxVj\", \n    \"access_code\":\"zx0IPmPy5jp1vAz8Kpg7\",\n    \"signature\":\"27c1303138f8718e56f311d1b3d823b5a644e6bcd4fac43d5454955b13b5b337\",\n    \"service_command\":\"OTP_GENERATE\",\n    \"language\":\"en\",\n    \"payment_option\":\"VALU\",\n    \"phone_number\":\"01220422223\",\n    \"amount\":\"100000\",\n    \"currency\":\"EGP\",\n    \"include_installments\":\"YES\",\n    \"wallet_amount\":\"500000\",\n    \"cashback_wallet_amount\":\"300000\"\n}";

// Define and Initialize HttpClient
HttpClient httpClient = HttpClientBuilder.create().build();
// Intialize HttpPOST with FORT Payment services URL
HttpPost request = new HttpPost("https://sbpaymentservices.payfort.com/FortAPI/paymentApi");
// Setup Http POST entity with JSON String
StringEntity params = new StringEntity(jsonRequestString);
// Setup request type as JSON
request.addHeader("content-type", "application/json");
request.setEntity(params);
// Post request to FORT
HttpResponse response = httpClient.execute(request);
// Read response using StringBuilder
StringBuilder sb = new StringBuilder();
BufferedReader reader = new BufferedReader(new InputStreamReader(
  response.getEntity().getContent()), 65728);
String line = null;
while ((line = reader.readLine()) != null) {
sb.append(line);
}
// Print response
System.out.println(sb.toString());

```

```shell
 {
 "merchant_reference":"TEST-009967",
    "merchant_identifier":"CycHZxVj", 
    "access_code":"zx0IPmPy5jp1vAz8Kpg7",
    "signature":"27c1303138f8718e56f311d1b3d823b5a644e6bcd4fac43d5454955b13b5b337",
    "service_command":"OTP_GENERATE",
    "language":"en",
    "payment_option":"VALU",
    "phone_number":"01220422223",
    "amount":"100000",
    "currency":"EGP",
    "include_installments":"YES",
    "wallet_amount":"500000",
    "cashback_wallet_amount":"300000"
}
 ```


**OTP Generate Request Parameters**

Parameter Name | Description 
---------------|--------------
|**service\_command** <br> Alpha <br> Mandatory <br> Max: 20|Command. <br> Posssible values: OTP\_GENERATE
|**access\_code** <br>Alphanumeric <br>Mandatory <br> Max: 20| Access code. Example: zx0IPmPy5jp1vAz8Kp g7|
|**merchant\_identifier** <br> Alphanumeric <br> Mandatory <br> Max: 20 |The ID of the Merchant.<br> Example: CycHZxVj|
|**merchant\_reference** <br> Alphanumeric <br> Mandatory <br> Max: 40 |The Merchant’s unique order number. The merchant reference should be the same for all APIs. <br>For example: XYZ9239yu898|
|**language** <br> Alpha <br> Mandatory <br> Max: 2|The checkout page and messages language. Possible values: <br>- en<br>- ar|
|**payment\_option** <br> Alpha <br> Mandatory <br> Max: 10 | Payment option. <br> Possible values: VALU|
|**include\_installments**<br> Alpha <br> Optional <br> Max: 3|Defines whether the customer can pay in installments. <br> Possible Values YES/NO. Default Value is YES.|
|**total\_downpayment** <br> Numeric <br> Optional <br> Max: 100 |Defines the total down-payment amount payable by the customer. \*Decimal values are not accepted. <br> For example:1200|
|**phone\_number** <br> Alphanumeric <br> Mandatory <br> Max: 19| The customer’s phone number registered for ValU. <br> For example: <p></p><p>00008557694</p>|
|**amount** <br> Numeric<br> Mandatory <br>Max: 10|The transaction’s amount. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount. <br>For example: 10000|
|**currency** <br> Alpha <br>Mandatory <br> Max: 3|The currency of the transaction amount in ISO code 3.<br> For example: EGP|
|**signature** <br> Alphanumeric <br> Mandatory <br> Max: 200|A string hashed using the Secure Hash Algorithm. Please refer to section <a style="color:rgb(0, 150, 57)" href="#signature" target='_blank'>Signature</a> <br>.<br>For example,7cad05f0212ed933c9a5d5dffa31661acf2c827a|
|**merchant\_extra1**<br>Alphanumeric<br>Optional<br> Max: 250|Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report.<br>Special characters.;/_-,'@<br>For example: JohnSmith|
|**merchant\_extra2**<br>Alphanumeric<br>Optional<br>Max: 250|Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report.<br>Special characters.;/_-,'@<br>JohnSmith|
|**merchant_extra3**<br>Alphanumeric<br>Optional<br>Max: 250|Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report. <br> Special characters.;/_-,'@<br>For example: JohnSmith|
|**wallet_amount**<br>Numeric<br>Mandatory <br> Max:10 |Wallet amount or ToU is a gift balance that you can purchase using your valU limit and can pay in flexible installment plans from 6-60 months. You can transfer ToU balance to all of your loved ones, they don’t need to be valU customers. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example:10000|
|**cashback_wallet_amount**<br>Numeric<br>Mandatory <br> Max:10 |Amount stored in cashback wallet. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example:10000|





### OTP Generate – Response

>Generate Response Example
    




**OTP Generate Response Parameters**

Parameter Name | Description 
---------------|-------------
|**service\_command** <br> Alpha<br> Max: 20|Command.<br>For example: OTP\_GENERATE||
|**access\_code**<br> Alphanumeric<br> Max: 20 |Access code.<br>For example: zx0IPmPy5jp1vAz8Kpg7|
|**merchant\_identifier**<br> Alphanumeric<br> Max: 20|The ID of the Merchant.<br>For example: CycHZxVj|
|**merchant\_reference**<br> Alphanumeric<br> Max: 40|The Merchant’s unique order number.<br>For example:XYZ2939-yu898|
|**language**<br> Alpha<br>  Max: 2|The checkout page and messages language.For example: <br>- en<br>- ar|
|**payment\_option**<br> Alpha<br> 10|Payment option.<br> For example:VALU|
|**phone\_number**<br> Alphanumeric<br> Max: 19 <br> |The customer’s phone number registered for ValU.<br> For example: 00008557694|
|**merchant\_order\_id**<br>Alphanumeric<br> 100|The Merchant’s unique order id. \* It should be unique per each transaction and you should use the same merchant\_order\_id value for all APIs.<br> For example: Valu123|
|**amount**<br> Numeric <br> Max: 10|The transaction’s amount. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example: 10000|
|**currency**<br> Alpha<br> Max: 3|The currency of the transaction amount in ISO code 3.<br> For example:EGP|
|**total\_downpayment**<br> Numeric<br> Max: 100|Defines the total down-payment amount payable by the customer.<br> For example: 10000|
|**installment\_detail**<br>List|Defines installment plan details as selected by the customer. This is displayed if include_installments is set to YES. Lists the fee amount, installment amount, installment per month and total installment.|
|**signature**<br> Alphanumeric<br> Max: 200|A string hashed using the Secure Hash Algorithm. Please refer to section <a style="color:rgb(0, 150, 57)" href="#signature" target='_blank'>Signature</a><br> For example: 7cad05f0212ed933c9a5d5dffa31661acf2c827a|
|**merchant\_extra1**<br> Alphanumeric<br> Max: 250|Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report.<br> For example: JohnSmith|
|**merchant\_extra2**<br> Alphanumeric<br> Max: 250|Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report.|250||JohnSmith|
|**merchant\_extra3**<br> Alphanumeric<br> Max: 250|Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report.|250||JohnSmith|
|**response\_message**<br> Alphanumeric<br> Max: 150|Message description of the response code. It returns according to the request language. Please refer to section <a style="color:rgb(0, 150, 57)" href="#messages" target='_blank'>messages</a> |
|**response\_code** <br>Numeric<br> Max: 5|Response code carries the value of our system's response.</p><p>\*The code consists of five digits, the first 2 digits represent the response status, and the last 3 digits represent the response message.<br>For example: 88000<br>|
|**status**<br>Numeric<br> Max: 2| A two-digit numeric value that indicates the status of the transaction.Please refer to section <a style="color:rgb(0, 150, 57)" href="#statuses" target='_blank'>statuses</a>.|
|**wallet_amount**<br>Numeric<br>Mandatory <br> Max:10 |Wallet amount or ToU is a gift balance that you can purchase using your valU limit and can pay in flexible installment plans from 6-60 months. You can transfer ToU balance to all of your loved ones, they don’t need to be valU customers. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example:10000|
|**cashback_wallet_amount**<br>Numeric<br>Mandatory <br> Max:10 |Amount stored in cashback wallet. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example:10000|



## Purchase
This request allows the Customer to Purchase his selected items through the selected consumer finance.

###Purchase – Request

>   Purchase Request Example

```php
error_reporting(E_ALL);
ini_set('display_errors', '1');

$url = 'https://sbpaymentservices.payfort.com/FortAPI/paymentApi';
$arrData = array(
'merchant_reference'=>'XYZ9239-yu898', 
'merchant_identifier'=>'CycHZxVj', 
'access_code'=>'zx0IPmPy5jp1vAz8Kpg7',
'signature'=>'b574e362cc08d7504d8277e71400132f06064ee1537cd570717569b583dec0b5', 
'command'=>'PURCHASE',
'language'=>'en',
'payment_option'=>'VALU', 
'phone_number'=>'00008557694', 
'amount'=>'10000',
'currency'=>'EGP', 
'customer_email'=>'customer@domain.com', 
'otp'=>'123456',
'tenure'=>'6', 
'total_down_payment'=>'1200',
'purchase_description'=>'Test',
'wallet_amount'=>'500000',
'cashback_wallet_amount'=>'300000'
);


$ch = curl_init( $url );
# Setup request to send json via POST.
$data = json_encode($arrData);
curl_setopt( $ch, CURLOPT_POSTFIELDS, $data );
curl_setopt( $ch, CURLOPT_HTTPHEADER, array('Content-Type:application/json'));
# Return response instead of printing.
curl_setopt( $ch, CURLOPT_RETURNTRANSFER, true );
# Send request.
$result = curl_exec($ch);
curl_close($ch);
# Print response.
echo "<pre>$result</pre>";

```



```python
import urllib
import urllib2
import json

url = 'https://sbpaymentservices.payfort.com/FortAPI/paymentApi';

arrData = {
'merchant_reference':'XYZ9239-yu898', 
'merchant_identifier':'CycHZxVj', 
'access_code':'zx0IPmPy5jp1vAz8Kpg7',
'signature':'b574e362cc08d7504d8277e71400132f06064ee1537cd570717569b583dec0b5', 
'command':'PURCHASE',
'language':'en',
'payment_option':'VALU', 
'phone_number':'00008557694', 
'amount':'10000',
'currency':'EGP', 
'customer_email':'customer@domain.com', 
'otp':'123456',
'tenure':'6', 
'total_down_payment':'1200',
'purchase_description':'Test',
'wallet_amount':'500000',
'cashback_wallet_amount':'300000'
    
};


values = json.dumps(arrData)
data = urllib.urlencode(values)
req = urllib2.Request(url, data)
response = urllib2.urlopen(req)
page = response.read()
print page + '\n\n'
```


```ruby
require 'json'
require 'net/http'
require 'net/https'
require 'uri'
require 'openssl'

arrData = {
    'merchant_reference'=>'XYZ9239-yu898', 
'merchant_identifier'=>'CycHZxVj', 
'access_code'=>'zx0IPmPy5jp1vAz8Kpg7',
'signature'=>'b574e362cc08d7504d8277e71400132f06064ee1537cd570717569b583dec0b5', 
'command'=>'PURCHASE',
'language'=>'en',
'payment_option'=>'VALU', 
'phone_number'=>'00008557694', 
'amount'=>'10000',
'currency'=>'EGP', 
'customer_email'=>'customer@domain.com', 
'otp'=>'123456',
'tenure'=>'6', 
'total_down_payment'=>'1200',
'purchase_description'=>'Test',
'wallet_amount'=>'500000',
'cashback_wallet_amount'=>'300000'
};
arrData = arrData.to_json
uri = URI.parse("https://sbpaymentservices.payfort.com/FortAPI/paymentApi")
http = Net::HTTP.new(uri.host, uri.port)
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE
request = Net::HTTP::Post.new("/v1.1/auth")
request.add_field('Content-Type', 'application/json')
request.body = arrData
response = http.request(request)


```

```java
String jsonRequestString = "{\n    \"merchant_reference\":\"TEST-009967\",\n    \"merchant_identifier\":\"CycHZxVj\", \n    \"access_code\":\"zx0IPmPy5jp1vAz8Kpg7\",\n    \"signature\":\"27c1303138f8718e56f311d1b3d823b5a644e6bcd4fac43d5454955b13b5b337\",\n    \"service_command\":\"OTP_GENERATE\",\n    \"language\":\"en\",\n    \"payment_option\":\"VALU\",\n    \"phone_number\":\"01220422223\",\n    \"amount\":\"100000\",\n    \"currency\":\"EGP\",\n    \"include_installments\":\"YES\",\n    \"wallet_amount\":\"500000\",\n    \"cashback_wallet_amount\":\"300000\"\n}";

// Define and Initialize HttpClient
HttpClient httpClient = HttpClientBuilder.create().build();
// Intialize HttpPOST with FORT Payment services URL
HttpPost request = new HttpPost("https://sbpaymentservices.payfort.com/FortAPI/paymentApi");
// Setup Http POST entity with JSON String
StringEntity params = new StringEntity(jsonRequestString);
// Setup request type as JSON
request.addHeader("content-type", "application/json");
request.setEntity(params);
// Post request to FORT
HttpResponse response = httpClient.execute(request);
// Read response using StringBuilder
StringBuilder sb = new StringBuilder();
BufferedReader reader = new BufferedReader(new InputStreamReader(
  response.getEntity().getContent()), 65728);
String line = null;
while ((line = reader.readLine()) != null) {
sb.append(line);
}
// Print response
System.out.println(sb.toString());

```

```shell
 {
    
"merchant_reference":"XYZ9239-yu898", 
"merchant_identifier":"CycHZxVj", 
"access_code":"zx0IPmPy5jp1vAz8Kpg7",
"signature":"b574e362cc08d7504d8277e71400132f06064ee1537cd570717569b583dec0b5", 
"command":"PURCHASE",
"language":"en",
"payment_option":"VALU", 
"phone_number":"00008557694", 
"amount":"10000",
"currency":"EGP", 
"customer_email":"customer@domain.com", 
"otp":"123456",
"tenure":"6", 
"total_down_payment":"1200",
"purchase_description":"Test",
"wallet_amount":"500000",
"cashback_wallet_amount":"300000"

}
 ```
 
**Purchase Request Parameters**

Parameter Name |  Description  
---------------|--------------
|**command**<br>Alpha<br>Mandatory <br> Max: 20|Command.<br> Possible values: PURCHASE|
|**access\_code**<br>Alphanumeric<br>Mandatory<br>Max: 20|Access code.|For example: zx0IPmPy5jp1vAz8Kpg7|
|**merchant\_identifier**<br>Alphanumeric<br>Mandatory<br> Max: 20|The ID of the Merchant.<br>For example: CycHZxVj|
|**merchant\_reference**<br>Alphanumeric<br>Mandatory<br> Max:40|The Merchant’s unique order number. The merchant reference should be the same for all APIs.<br>-\_. <br>For example: XYZ9239-yu898|
|**payment\_option**<br> Alpha<br>Mandatory<br>Max: 10|Payment option.<br> Possible Values: VALU|
|**phone\_number**<br>Alphanumeric<br>Mandatory<br> 19|<p>The customer’s phone number registered for ValU.<br> For example: 00008557694|
|**amount**<br>Numeric<br>Mandatory <br> Max: 10|<p>The transaction's amount.Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example: 10000 |
|**currency**<br>Alpha<br>Mandatory<br>Max: 3|The currency of the transaction’s amount in ISO code 3.<br>For example: EGP|
|**language**<br>Alpha<br>Mandatory<br>Max: 2|The checkout page and messages language.For example <br>- en<br>- ar|
|**customer\_email**<br>Alphanumeric<br>Mandatory<br>Max:254|The customer's email.<br> Special Characters: \_-.@+<br> For example: <p></p><p>customer@domain.com</p>|
|**otp**<br>Alphanumeric<br>Mandatory<br>Max: 10|OTP sent by mobile.<br> For example, 123456|
|**tenure**<br>Alphanumeric<br>Mandatory<br> Max: 100|The tenure for the installment payments.<br> For example: 6|
|**signature**<br>Alphanumeric<br>Mandatory<br>Max: 200|A string hashed using the Secure Hash Algorithm. Please refer to section <a style="color:rgb(0, 150, 57)" href="#signature" target='_blank'>Signature</a> <br><br>For example: 7cad05f0212ed933c9a5d5dffa31661acf2c827a|
|**purchase\_ description**<br>Alphanumeric<br>Mandatory<br> Max:100|The purchase description.<br> For example: Test|
|**total\_down_payment**<br>Alphanumeric<br>Mandatory<br> Max:100|<p>The total transaction’s down payment.Decimal values are not accepted.For example:0|
|**wallet_amount**<br>Numeric<br>Mandatory <br> Max:10 |Wallet amount or ToU is a gift balance that you can purchase using your valU limit and can pay in flexible installment plans from 6-60 months. You can transfer ToU balance to all of your loved ones, they don’t need to be valU customers. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example:10000|
|**cashback_wallet_amount**<br>Numeric<br>Mandatory <br> Max:10 |Amount stored in cashback wallet. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example:10000|


### Purchase – Response
>Purchase Response Example



**Purchase Response Parameters**

Parameter Name|Description|
--------------|-----------|
|**command**<br>Alpha<br>Max:20|Command.<br>Possible Values: PURCHASE|
|**access\_code**<br>Alphanumeric<br>Max: 20|Access code.<br> For example: zx0IPmPy5jp1vAz8Kpg7|
|**merchant\_identifier**<br>Alphanumeric<br>Max: 20|The ID of the Merchant.<br> For example: CycHZxVj|
|**merchant\_reference**<br>Alphanumeric<br> Max: 40|The Merchant’s unique order number.<br>For example: XYZ2939-yu898|
|**payment\_option**<br>Alpha<br>Max:10|Payment option.<br>Possible values: VALU||
|**phone\_number**<br>Alphanumeric<br>Max: 19|The customer’s phone number registered for ValU.<br>For example: 00008557694|
|**amount**<br>Numeric<br>Max:10|The transaction’s amount. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example: 10000|
|**currency**<br>Alpha<br>Max: 3|The currency of the transaction’s amount in ISO code 3.<br> For example: EGP|
|**language**<br>Alpha<br> Max:2|The checkout page and messages language.For example <br>- en<br>- ar|
|**customer\_email**<br>Alphanumeric<br>Max: 254 |The customer's email.<br> For example: [customer@domain.com](mailto:customer@domain.com)|
|**signature**<br>Alphanumeric<br> Max:200|A string hashed using the Secure Hash Algorithm. Please refer to section <a style="color:rgb(0, 150, 57)" href="#signature" target='_blank'>Signature</a> <br><br> For example: 7cad05f0212ed933c9a5d5dffa31661acf2c827a|
|**purchase\_description**<br>Alphanumeric<br>Max:100|The purchase description.<br> For example: Test|
|**customer\_ip**<br>Alphanumeric<br>Max:45|<p>It holds the customer's IP address.</p><p>\*We support IPv4 and IPv6 as shown in the example on the right hand side.</p><p>**IPv4**è192.17 8.1.10</p><p></p><p>**IPv6**è2001:0db8:3042:0002:5a55:caff:fef6:bdbf</p>|
|**eci**<br>Alpha<br>Max:16 |E-commerce indicator.<br>Possible values: ECOMMERCE|
|**fort\_id**<br>Numeric<br>Max: 20|The order's unique reference returned by our system.For example: 149295435400084008|
|**response\_message**<br>Alphanumeric<br> Max:150|Message description of the response code. It returns according to the request language. Please refer to section <a style="color:rgb(0, 150, 57)" href="#messages" target='_blank'>messages</a> |
|**response\_code**<br>Numeric<br>Max:5|<p>Response code carries the value of our system's response.</p><p>\*The code consists of five digits, the first 2 digits represent the response status, and the last 3 digits represent the response message.</p><br> For example: 14000|
|**status**<br>Numeric<br>Max: 2<br>|A two-digit numeric value that indicates the status of the transaction. Please refer to section <a style="color:rgb(0, 150, 57)" href="#statuses" target='_blank'>statuses</a>.|
|**wallet_amount**<br>Numeric<br>Mandatory <br> Max:10 |Wallet amount or ToU is a gift balance that you can purchase using your valU limit and can pay in flexible installment plans from 6-60 months. You can transfer ToU balance to all of your loved ones, they don’t need to be valU customers. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example:10000|
|**cashback_wallet_amount**<br>Numeric<br>Mandatory <br> Max:10 |Amount stored in cashback wallet. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example:10000|
|**loan_number**<br>Alphanumeric<br>Max:100|Number generated by Valu for each successful purchase transaction.|
|**valu_transaction_id**<br>Alphanumeric<br>Max:100|Unique identifier for the transaction.|



## Refund API
The refund API has been implemented to follow the same standards for all the other payment option refund flow. Please use the following document to understand the flow: <https://docs.payfort.com/docs/api/build/index.html#refund-operation>

Note; The refund API of ValU supports the full refund and partial.

## Get Installment Plans Request
Using this API, you can fetch the installment plans the customer has selected. 

> Request Example


```php
error_reporting(E_ALL);
ini_set('display_errors', '1');

$url = 'https://sbpaymentservices.payfort.com/FortAPI/paymentApi';
$arrData = array(
'service_command'=> 'GET_INSTALLMENTS_PLANS',
'merchant_reference'=>'XYZ9239-yu898',
'merchant_identifier'=>'CycHZxVj', 
'access_code'=>'zx0IPmPy5jp1vAz8Kpg7',
'signature'=>'b574e362cc08d7504d8277e71400132f06064ee1537cd570717569b583dec0b5',
'phone_number'=> '01220422223',
'payment_option'=>'VALU',
'language'=> 'en',
'amount'=>'100000',
'total_downpayment'=>'1200',
'wallet_amount'=>'500000',
'cashback_wallet_amount'=>'300000'
);


$ch = curl_init( $url );
# Setup request to send json via POST.
$data = json_encode($arrData);
curl_setopt( $ch, CURLOPT_POSTFIELDS, $data );
curl_setopt( $ch, CURLOPT_HTTPHEADER, array('Content-Type:application/json'));
# Return response instead of printing.
curl_setopt( $ch, CURLOPT_RETURNTRANSFER, true );
# Send request.
$result = curl_exec($ch);
curl_close($ch);
# Print response.
echo "<pre>$result</pre>";

```



```python
import urllib
import urllib2
import json

url = 'https://sbpaymentservices.payfort.com/FortAPI/paymentApi';


arrData = {
    'service_command': 'GET_INSTALLMENTS_PLANS',
'merchant_reference':'XYZ9239-yu898',
'merchant_identifier':'CycHZxVj', 
'access_code':'zx0IPmPy5jp1vAz8Kpg7',
'signature':'b574e362cc08d7504d8277e71400132f06064ee1537cd570717569b583dec0b5',
'phone_number': '01220422223',
'payment_option':'VALU',
'language': 'en',
'amount':'100000',
'total_downpayment':'1200',
'wallet_amount':'500000',
'cashback_wallet_amount':'300000'
    
};


values = json.dumps(arrData)
data = urllib.urlencode(values)
req = urllib2.Request(url, data)
response = urllib2.urlopen(req)
page = response.read()
print page + '\n\n'
```


```ruby
require 'json'
require 'net/http'
require 'net/https'
require 'uri'
require 'openssl'

arrData = {
    'service_command'=> 'GET_INSTALLMENTS_PLANS',
'merchant_reference'=>'XYZ9239-yu898',
'merchant_identifier'=>'CycHZxVj', 
'access_code'=>'zx0IPmPy5jp1vAz8Kpg7',
'signature'=>'b574e362cc08d7504d8277e71400132f06064ee1537cd570717569b583dec0b5',
'phone_number'=> '01220422223',
'payment_option'=>'VALU',
'language'=> 'en',
'amount'=>'100000',
'total_downpayment'=>'1200',
'wallet_amount'=>'500000',
'cashback_wallet_amount'=>'300000'
};
arrData = arrData.to_json
uri = URI.parse("https://sbpaymentservices.payfort.com/FortAPI/paymentApi")
http = Net::HTTP.new(uri.host, uri.port)
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE
request = Net::HTTP::Post.new("/v1.1/auth")
request.add_field('Content-Type', 'application/json')
request.body = arrData
response = http.request(request)
```

```java
String jsonRequestString = "{\n\"service_command\": \"GET_INSTALLMENTS_PLANS\",\n\"merchant_reference\":\"XYZ9239-yu898\",\n\"merchant_identifier\":\"CycHZxVj\", \n\"access_code\":\"zx0IPmPy5jp1vAz8Kpg7\",\n\"signature\":\"b574e362cc08d7504d8277e71400132f06064ee1537cd570717569b583dec0b5\",\n\"phone_number\": \"01220422223\",\n\"payment_option\":\"VALU\",\n\"language\": \"en\",\n\"amount\":\"100000\",\n\"total_downpayment\":\"1200\",\n\"wallet_amount\":\"500000\",\n\"cashback_wallet_amount\":\"300000\"\n\n}";

// Define and Initialize HttpClient
HttpClient httpClient = HttpClientBuilder.create().build();
// Intialize HttpPOST with FORT Payment services URL
HttpPost request = new HttpPost("https://sbpaymentservices.payfort.com/FortAPI/paymentApi");
// Setup Http POST entity with JSON String
StringEntity params = new StringEntity(jsonRequestString);
// Setup request type as JSON
request.addHeader("content-type", "application/json");
request.setEntity(params);
// Post request to FORT
HttpResponse response = httpClient.execute(request);
// Read response using StringBuilder
StringBuilder sb = new StringBuilder();
BufferedReader reader = new BufferedReader(new InputStreamReader(
  response.getEntity().getContent()), 65728);
String line = null;
while ((line = reader.readLine()) != null) {
sb.append(line);
}
// Print response
System.out.println(sb.toString());

```

```shell
 {
    
"service_command": "GET_INSTALLMENTS_PLANS",
"merchant_reference":"XYZ9239-yu898",
"merchant_identifier":"CycHZxVj", 
"access_code":"zx0IPmPy5jp1vAz8Kpg7",
"signature":"b574e362cc08d7504d8277e71400132f06064ee1537cd570717569b583dec0b5",
"phone_number": "01220422223",
"payment_option":"VALU",
"language": "en",
"amount":"100000",
"total_downpayment":"1200",
"wallet_amount":"500000",
"cashback_wallet_amount":"300000"
}

 ```


**Get Installment Plan Parameters**

Parameter Name | Description 
---------------|----------------
|**service\_command**<br>Alpha<br>Mandatory<br>Max:20|Command.<br>For example:GET_INSTALLMENTS_PLANS|
|**access\_code**<br>Alphanumeric<br>Mandatory<br> Max:20|Access code.<br> For example:zx0IPmPy5jp1vAz8Kpg7|
|**merchant\_identifier**<br>Alphanumeric<br>Mandatory<br>Max: 20|The ID of the Merchant.<br>For example: CycHZxVj|
|**merchant\_reference**<br>Alphanumeric<br>Mandatory<br>Max: 40|The Merchant’s unique order number. The merchant reference should be the same for all APIs.<br>Special Characters-\_.<br>For example:XYZ9239-yu898|
|**language**<br>Alpha<br>Mandatory<br>Max:2|The checkout page and messages language.Possible<p></p><p>- en</p><p>- ar</p>||
|**payment\_option**<br>Alpha<br>Mandatory<br>Max: 10|Payment option.<br>For example: VALU|
|**total\_downpayment**<br>Numeric<br>Optional<br>Max:100|Defines the total down-payment amount payable by the customer. \*Decimal values are not accepted.<br> For example: 1200|
|**phone\_number**<br>Alphanumeric<br>Mandatory<br>Max:19|The customer’s phone number registered for ValU.<br>For example:00008557694|
|**amount**<br>Numeric<br>Mandatory <br> Max:10 |The transaction’s amount. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example:10000|
|**currency**<br>Alpha<br>Mandatory<br>Max: 3|The currency of the transaction amount in ISO code 3. For example: EGP|
|**signature**<br>Alphanumeric<br>Mandatory<br>Max: 200|A string hashed using the Secure Hash Algorithm. Please refer to section <a style="color:rgb(0, 150, 57)" href="#signature" target='_blank'>Signature</a> <br><br> For example 7cad05f0212ed933c9a5d5dffa31661acf2c827a|
|**wallet_amount**<br>Numeric<br>Mandatory <br> Max:10 |Wallet amount or ToU is a gift balance that you can purchase using your valU limit and can pay in flexible installment plans from 6-60 months. You can transfer ToU balance to all of your loved ones, they don’t need to be valU customers. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example:10000|
|**cashback_wallet_amount**<br>Numeric<br>Mandatory <br> Max:10 |Amount stored in cashback wallet. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example:10000|


## Get Installment Plans Response
>Response Example


|Parameter Name|Description
---------------|--------------|
|**service\_command**<br>Alpha<br>Max: 20|Command.<br> Possible Values: GET\_INSTALLMENTS\_PLANS|
|**access\_code**<br>Alphanumeric<br> Max: 20|Access code.<br> For example: Lzx0IPmPy5 jp1vAz8Kpg7|
|**merchant\_identifier**<br>Alphanumeric<br> Max:20|The ID of the Merchant.<br> For example:CycHZxVj|
|**merchant\_reference**<br>Alphanumeric<br> Max: 40|The Merchant’s unique order number. The merchant reference should be the same for all APIs.<br> Special Characters-_=.<br>XYZ9239-yu898|
|**language**<br>Alpha<br>Max: 2|The checkout page and messages language. For example <br>- en<br>- ar|
|**payment\_option**<br>Alpha<br> Max: 10|Payment option.<br> For example<p></p><p>VALU</p>|
|**total\_downpayment**<br>Numeric<br> Max: 100|Defines the total down-payment amount payable by the customer. \*Decimal values are not accepted.<br>Special Characters -<br> For example: 1200|
|**phone\_number**<br>Alphanumeric<br> Max: 19|The customer’s phone number registered for ValU.<br>00008557694|
|**amount**<br>Numeric<br> Max:10|The transaction’s amount. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example: 10000|
|**currency**<br>Alpha<br> Max: 3|The currency of the transaction amount in ISO code 3.<br>For example: EGP|
|**signature** <br>Alphanumeric<br>Max: 200|A string hashed using the Secure Hash Algorithm.Please refer to section <a style="color:rgb(0, 150, 57)" href="#signature" target='_blank'>Signature</a> <br>|For example,7cad05f0212ed933c9a5d5dffa31661acf2c827a|
|**installment\_detail**<br>List|A list of all the details of installments, such as number of installments, fees due every month.|
|**wallet_amount**<br>Numeric<br>Mandatory <br> Max:10 |Wallet amount or ToU is a gift balance that you can purchase using your valU limit and can pay in flexible installment plans from 6-60 months. You can transfer ToU balance to all of your loved ones, they don’t need to be valU customers. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example:10000|
|**cashback_wallet_amount**<br>Numeric<br>Mandatory <br> Max:10 |Amount stored in cashback wallet. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> For example:10000|





## Customer Verify
This request allows the Merchant to identify whether the customer is a ValU registered customer or not; by verifying the Customer’s phone number.
### Customer Verify – Request

>Customer Verify Request Example

```json
{

"service_command":"CUSTOMER_VERIFY", "merchant_reference":"XYZ9239-yu898", "merchant_identifier":"CycHZxVj", "access_code":"zx0IPmPy5jp1vAz8Kpg7", "language":"en",
"payment_option":"VALU",

"phone_number":"00008557694",

"signature":"54efbd76bd644e9ef237c39137bf5d2304dc1bfdf6f6302065b448f2456a07a7"

}
```

**Customer Verify Request Parameters**

```shell
 {

"service_command":"CUSTOMER_VERIFY", "merchant_reference":"XYZ9239-yu898", "merchant_identifier":"CycHZxVj", "access_code":"zx0IPmPy5jp1vAz8Kpg7", "language":"en",
"payment_option":"VALU",

"phone_number":"00008557694",

"signature":"54efbd76bd644e9ef237c39137bf5d2304dc1bfdf6f6302065b448f2456a07a7"

}
 ```


 ```php
 error_reporting(E_ALL);
ini_set('display_errors', '1');

$url = 'https://sbpaymentservices.payfort.com/FortAPI/paymentApi';
$arrData = array(
    'service_command'=>'CUSTOMER_VERIFY', 'merchant_reference'=>'XYZ9239-yu898', 'merchant_identifier'=>'CycHZxVj', 'access_code'=>'zx0IPmPy5jp1vAz8Kpg7', 'language'=>'en',
'payment_option'=>'VALU',

'phone_number'=>'00008557694',

'signature'=>'54efbd76bd644e9ef237c39137bf5d2304dc1bfdf6f6302065b448f2456a07a7'
);


$ch = curl_init( $url );
# Setup request to send json via POST.
$data = json_encode($arrData);
curl_setopt( $ch, CURLOPT_POSTFIELDS, $data );
curl_setopt( $ch, CURLOPT_HTTPHEADER, array('Content-Type:application/json'));
# Return response instead of printing.
curl_setopt( $ch, CURLOPT_RETURNTRANSFER, true );
# Send request.
$result = curl_exec($ch);
curl_close($ch);
# Print response.
echo "<pre>$result</pre>";
```



```python
import urllib
import urllib2
import json
url = 'https://sbpaymentservices.payfort.com/FortAPI/paymentApi';

arrData = {
    'service_command':'CUSTOMER_VERIFY', 'merchant_reference':'XYZ9239-yu898', 'merchant_identifier':'CycHZxVj', 'access_code':'zx0IPmPy5jp1vAz8Kpg7', 'language':'en',
'payment_option':'VALU',

'phone_number':'00008557694',

'signature':'54efbd76bd644e9ef237c39137bf5d2304dc1bfdf6f6302065b448f2456a07a7'
    
};


values = json.dumps(arrData)
data = urllib.urlencode(values)
req = urllib2.Request(url, data)
response = urllib2.urlopen(req)
page = response.read()
print page + '\n\n'
```


```ruby
require 'json'
require 'net/http'
require 'net/https'
require 'uri'
require 'openssl'
arrData = {
    'service_command'=>'CUSTOMER_VERIFY', 'merchant_reference'=>'XYZ9239-yu898', 'merchant_identifier'=>'CycHZxVj', 'access_code'=>'zx0IPmPy5jp1vAz8Kpg7', 'language'=>'en',
'payment_option'=>'VALU',

'phone_number'=>'00008557694',

'signature'=>'54efbd76bd644e9ef237c39137bf5d2304dc1bfdf6f6302065b448f2456a07a7'
};


arrData = arrData.to_json
uri = URI.parse("https://sbpaymentservices.payfort.com/FortAPI/paymentApi")
http = Net::HTTP.new(uri.host, uri.port)
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE
request = Net::HTTP::Post.new("/v1.1/auth")
request.add_field('Content-Type', 'application/json')
request.body = arrData
response = http.request(request)
```

```java
String jsonRequestString = "{\n\n\"service_command\":\"CUSTOMER_VERIFY\", \"merchant_reference\":\"XYZ9239-yu898\", \"merchant_identifier\":\"CycHZxVj\", \"access_code\":\"zx0IPmPy5jp1vAz8Kpg7\", \"language\":\"en\",\n\"payment_option\":\"VALU\",\n\n\"phone_number\":\"00008557694\",\n\n\"signature\":\"54efbd76bd644e9ef237c39137bf5d2304dc1bfdf6f6302065b448f2456a07a7\"\n\n}";

// Define and Initialize HttpClient
HttpClient httpClient = HttpClientBuilder.create().build();
// Intialize HttpPOST with FORT Payment services URL
HttpPost request = new HttpPost("https://sbpaymentservices.payfort.com/FortAPI/paymentApi");
// Setup Http POST entity with JSON String
StringEntity params = new StringEntity(jsonRequestString);
// Setup request type as JSON
request.addHeader("content-type", "application/json");
request.setEntity(params);
// Post request to FORT
HttpResponse response = httpClient.execute(request);
// Read response using StringBuilder
StringBuilder sb = new StringBuilder();
BufferedReader reader = new BufferedReader(new InputStreamReader(
  response.getEntity().getContent()), 65728);
String line = null;
while ((line = reader.readLine()) != null) {
sb.append(line);
}
// Print response
System.out.println(sb.toString());

```

|Parameter Name|Description|
---------------|-------------
|**service\_command**<br>Alpha<br>Max: 20<br>Mandatory|Command<br>For example:CUSTOMER_VERIFY|
|**access\_code**<br>Alphanumeric<br>Mandatory<br> Max:20|Access code.<br>For example:zx0IPmPy5jp1vAz8Kpg7|
|**merchant\_identifier**<br>Alphanumeric<br>Mandatory<br>Max: 20|The ID of the Merchant.<br> For example:CycHZxVj|
|**merchant\_reference**<br>Alphanumeric<br>Mandatory<br> Max:40|The Merchant’s unique order number. The merchant reference should be the same for all APIs.<br>Special Characters:-_.<br> For example: XYZ9239-yu898|
|**language**<br>Alpha<br>Mandatory<br>Max: 2|The checkout page and messages language.|For example <br>- en<br>- ar|
|**payment\_option**<br>Alpha<br>Mandatory<br>Max: 10|Payment option.<br> For example:VALU|
|**phone\_number**<br>Alphanumeric<br>Mandatory<br> Max:19|<p>The customer’s phone number registered for ValU.<br> For example: 00008557694|
|**signature**<br>Alphanumeric<br>Mandatory<br> Max: 200|A string hashed using the Secure Hash Algorithm. Please refer to section <a style="color:rgb(0, 150, 57)" href="#signature" target='_blank'>Signature</a> <br><br>7cad05f0212ed933c9a5d5dffa31661acf2c827a|


### Customer Verify – Response

**Customer Verify Response Parameters**

|Parameter Name|Description|
---------------|-------------
|**service\_command**<br>Alpha<br>Max: 20|Command.<br> For example: CUSTOMER_VERIFY|
|**access\_code**<br>Alphanumeric<br> Max:20|Access code.<br>For example:zx0IPmPy5jp1vAz8Kpg7|
|**merchant\_identifier**<br>Alphanumeric<br> Max: 20|The ID of the Merchant.<br> For example: CycHZxVj|
|**merchant\_reference**<br>Alphanumeric<br> Max: 40|The Merchant’s unique order number. The merchant reference should be the same for all APIs.<br> Special Characters: -_.<br> For example: XYZ9239-yu898|
|**language**<br>Alpha<br>Max: 2|The checkout page and messages language.<br>For example <br>- en<br>- ar|
|**payment\_option**<br>Alpha<br> Max:10|Payment option.For example<p>VALU</p>|
|**total_downpayment**<br>Numeric<br> Max: 100 |Defines the total down-payment amount payable by the customer. \*Decimal values are not accepted. <br> For example: 1200|
|**phone\_number**<br>Alphanumeric<br> Max: 19|The customer’s phone number registered for ValU.<br> For example:00008557694|
|**amount**<br>Numeric<br> Max: 10|The transaction’s amount. \*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> Max: 10000|
|**currency**<br>Alpha<br> Max: 3|The currency of the transaction amount in ISO code 3.<br> For example: EGP|
|**signature**<br>Alphanumeric<br>Max: 200|A string hashed using the Secure Hash Algorithm. Please refer to section <a style="color:rgb(0, 150, 57)" href="#signature" target='_blank'>Signature</a> <br><br> For example: aa7cad05f0212ed933c9a5d5dffa31661acf2c827a|
|**response\_message**<br>Alphanumeric<br> Max: 150|Message description of the response code. It returns according to the request language.Please refer to section <a style="color:rgb(0, 150, 57)" href="#messages" target='_blank'>messages</a>|
|**response\_code**<br>Numeric<br> Max:5 |<p>Response code carries the value of our system's response.</p><p>\*The code consists of five digits, the first 2 digits represent the response status, and the last 3 digits represent the response message.<br> For example: 88000|
|**status**<br>Numeric<br> Max: 2 |A two-digit numeric value that indicates the status of the transaction.Please refer to section <a style="color:rgb(0, 150, 57)" href="#statuses" target='_blank'>statuses</a>|


<div class="feedback" data-cat="valu-consumer-finance">
  <label>Was this helpful?</label> <label class="feedbackbtn" >Yes</label> <label class="feedbackbtn">No</label>
  <acide class="feedback-respond" hidden="true">Thank you for helping improve Amazon Payment Services' documentation. If you need help or have any questions, </acide>
  <label class="feedback-respond contact-integration" hidden="true">Get In Touch</label> <acide class="feedback-respond" hidden="true"> or contact us on <b>integration-ps@amazon.com</b>.</acide>
</div>
