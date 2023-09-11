### Payment Link Update Service
This service enables you to change the payment link status and other details like amount and expire date is the payment link is NOT PAID
You can change status
From: Open    > Closed
From: Closed  > Opened
From: Expired  > Open, new Expiry Date must be provided
 

**Test Environment URL:**

https://sbpaymentservices.PayFort.com/FortAPI/paymentApi

**Production Environment URL:**

https://paymentservices.PayFort.com/FortAPI/paymentApi

###	Parameters Submission Type  

	REST POST request using JSON.

##	Update Payment Link  Service - Request

**Include the following parameters in the Request you will send to Amazon Payment Services:**

```shell
{
    "service_command": "UPDATE_PAYMENT_LINK",
    "access_code": "{{access_code}}",
    "merchant_identifier": "{{merchant_identifier}}",
    "merchant_reference": "Test-10080",
    "payment_link_status": "Open",  
    "amount": "125000",
    "currency": "AED",
    "language": "en",
    "request_expiry_date":"2022-07-22T15:36:55+03:00",
    "signature": "{{signature}}"
}
```

```php
error_reporting(E_ALL);
ini_set('display_errors', '1');

$url = 'https://sbpaymentservices.payfort.com/FortAPI/paymentApi';
$arrData = array(
    'service_command'=> 'UPDATE_PAYMENT_LINK',
    'access_code'=> '{{access_code}}',
    'merchant_identifier'=> '{{merchant_identifier}}',
    'merchant_reference'=> 'Test-10080',
    'payment_link_status'=> 'Open',  
    'amount'=> '125000',
    'currency'=> 'AED',
    'language'=> 'en',
    'request_expiry_date'=>'2022-07-22T15:36:55+03:00',
    'signature'=> '{{signature}}'

   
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
    'service_command': 'UPDATE_PAYMENT_LINK',
    'access_code': '{{access_code}}',
    'merchant_identifier': '{{merchant_identifier}}',
    'merchant_reference': 'Test-10080',
    'payment_link_status': 'Open',  
    'amount': '125000',
    'currency': 'AED',
    'language': 'en',
    'request_expiry_date':'2022-07-22T15:36:55+03:00',
    'signature': '{{signature}}'
    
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

arrData = 
{
    'service_command'=> 'UPDATE_PAYMENT_LINK',
    'access_code'=> '{{access_code}}',
    'merchant_identifier'=> '{{merchant_identifier}}',
    'merchant_reference'=> 'Test-10080',
    'payment_link_status'=> 'Open',  
    'amount'=> '125000',
    'currency'=> 'AED',
    'language'=> 'en',
    'request_expiry_date'=>'2022-07-22T15:36:55+03:00',
    'signature'=> '{{signature}}'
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
String jsonRequestString = "{\n    \"service_command\": \"UPDATE_PAYMENT_LINK\",\n    \"access_code\": \"{{access_code}}\",\n    \"merchant_identifier\": \"{{merchant_identifier}}\",\n    \"merchant_reference\": \"merchantTest-10080\",\n    \"amount\": \"125000\",\n    \"currency\": \"AED\",\n    \"language\": \"en\",\n    \"request_expiry_date\":\"2022-07-22T15:36:55+03:00\",\n    \"signature\": \"\"\n, \n    \"payment_link_status\":\"Open\",}";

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

ATTRIBUTES     | Description
-------------- | ---------
**service_command** <br> Alpha <br> Mandatory <br> max: 20 | Command. <br> Possible/ expected values: UPDATE_PAYMENT_LINK <br> Special characters: _ |
**access_code** <br> Alphanumeric <br> Mandatory <br> max: 20 | Access code. <br> Example: zx0IPmPy5jp1vAz |
**merchant_identifier** <br> Alphanumeric <br> Mandatory <br> max: 20 |The ID of the Merchant. <br> Example: CycHZxVj |
**merchant_reference** <br> Alphanumeric <br> Mandatory <br> max: 40 |The Merchant’s unique order number. You can use merchant reference or payment_link_id.<br> Example: XYZ9239-yu898 <br> Special characters: - _ .|
**amount** <br> Numeric <br> Mandatory <br> max: 10 | The transaction's amount to be updated. *Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount.<br> Example: 100 USD=1.00 USD|
**currency** <br> Alpha <br> Mandatory <br> max: 3 | Amount to set the payment link amount. The currency of the transaction’s amount in ISO code 3. <br> Example: USD |
**language** <br> Alpha <br> Mandatory <br> max: 2 | The received messages language. <br> Possible/ expected values: en / ar|
**request_expiry_date** <br> Alphanumeric <br> Mandatory <br> max: 25 | The invoice link expiry date to be updated.<br>  Example: 2017-12-20T15:36:55+03:00 <br> Special characters: + : - |
**signature** <br> Alphanumeric <br> Mandatory <br> max: 200 | A string hashed using the Secure Hash Algorithm. (Please refer to section <a style="color:rgb(0, 150, 57)" href="#signature" target='_blank'>Signature</a> for more details). <br> Example: 7cad05f0212ed933c9a5d5dffa31661acf2c827a |
**payment_link_id** <br> Alphanumeric <br> Optional <br> max: 20 | The ID of the generated Invoice payment link. <br> Example: 148708392700020346 <br> Special characters: - _ .|
**payment_link_status** <br> Alpha <br> Optional <br> max: 20 | The status of the generated Invoice Payment link <br> Possible/Expected values: Open, Closed|
**payment_option** <br> Alpha <br> Max: 10   | Payment option to be updated. <br> Possible/ expected values:<br> - MASTERCARD<br> - VISA<br> - AMEX<br> - SADAD (for Purchase operations only)<br> - NAPS (for Purchase operations only)<br> - KNET(for Purchase operations only)<br> - MADA (for Purchase operations and eci Ecommerce only) Click here to download <a style="color:rgb(0, 150, 57)" href='../../../pdf/mada branding - ecommerce merchant - payment providers.pdf' target="_blank">MADA Branding Document</a><br> - MEEZA (for Purchase operations and ECOMMERCE eci only) |
**order_description** <br> Alphanumeric <br> Max: 150   | It holds the description of the order to be updated. <br> Example: iPhone 6-S |
**customer_name** <br> Alpha <br> Max: 40   | The customer's name to be updated. <br> Example: John Smith  |


<aside class="notice">
Remember — Before sending the transaction value you must multiply the value by a factor that matches the ISO 4217 specification for that currency. Multiplication is necessary to accommodate decimal values. Each currency’s 3-digit ISO code will have a specification for the number of digits after the decimal separator.<br>

For example: If the transaction value is 500 AED; according to ISO 4217, you should multiply the value with 100 (to accommodate 2 decimal points). You will therefore send an AED 500 purchase amount as a value of 50000.<br>

Another example: If the amount value was 100 JOD; according to ISO 4217, you should multiply the value with 1000 (to accommodate 3 decimal points). You therefore send a JOD 100 purchase amount as a value of 100000.<br>
If your currency has three decimal code according to ISO code 3 , Please be advised that VISA transaction should be rounded to ZERO. Example 0.040 BHD or 0.050 BHD – transactions with decimals other than ZERO (0) will be declined.
<br>
</aside>


##	Update Payment Link Service - Response

**The following parameters will be returned in Amazon Payment Services's response:**

ATTRIBUTES     | Description
-------------- | ---------
**service_command** <br> Alpha <br> max: 20 | Command. <br> Possible/ expected values: UPDATE_PAYMENT_LINK  |
**access_code** <br> Alphanumeric <br> max: 20 | Access code. <br> Possible/ expected Example: zx0IPmPy5jp1vAz |
**merchant_identifier** <br> Alphanumeric <br> max: 20 |The ID of the Merchant. <br> Example: CycHZxVj |
**merchant_reference** <br> Alphanumeric <br> max: 40 |The Merchant’s unique order number. <br> Example: XYZ2939-yu898 |
**amount** <br> Numeric <br> max: 10 | The transaction's amount. <br> Example: 100 USD=1.00 USD|
**currency** <br> Alpha <br> max: 3 | The currency of the transaction’s amount in ISO code 3. <br> Example: USD |
**language** <br> Alpha <br> max: 2 | The received messages language. <br> Possible/ expected values: en / ar|
**request_expiry_date** <br> Alphanumeric <br> max: 25 | The invoice link expiry date.<br>  Example: 2017-12-20T15:36:55+03:00 |
**signature** <br> Alphanumeric <br> max: 200 | A string hashed using the Secure Hash Algorithm. (Please refer to section <a style="color:rgb(0, 150, 57)" href="#signature" target='_blank'>Signature</a> for more details). <br> Example: 7cad05f0212ed933c9a5d5dffa31661acf2c827a |
**payment_link_id** <br> Alphanumeric <br> max: 20 | The ID of the generated Invoice payment link. <br> Example: 148708392700020346|
**payment_link_status** <br> Alpha <br> Optional <br> max: 20 | The status of the generated Invoice Payment link <br> Possible/Expected values: Open, Closed.
**status** <br> Numeric <br> max: 2| A two-digit numeric value that indicates the status of the transaction.<br> Possible/ expected values: <a style="color:rgb(0, 150, 57)" href="#statuses" target='_blank'>statuses</a>|
**payment_option** <br> Alpha <br> Max: 10   | Payment option to be updated. <br> Possible/ expected values:<br> - MASTERCARD<br> - VISA<br> - AMEX<br> - SADAD (for Purchase operations only)<br> - NAPS (for Purchase operations only)<br> - KNET(for Purchase operations only)<br> - MADA (for Purchase operations and eci Ecommerce only) Click here to download <a style="color:rgb(0, 150, 57)" href='../../../pdf/mada branding - ecommerce merchant - payment providers.pdf' target="_blank">MADA Branding Document</a><br> - MEEZA (for Purchase operations and ECOMMERCE eci only) |
**order_description** <br> Alphanumeric <br> Max: 150   | It holds the description of the order to be updated. <br> Example: iPhone 6-S |
**customer_name** <br> Alpha <br> Max: 40   | The customer's name to be updated. <br> Example: John Smith  |


<aside class="notice">
Remember - Every parameter the Merchant sends in the Request should be received by the Merchant in the Response -even the optional ones-.
</aside>


### Get Payment Link Service

This service enables you to check the status of specific payment link.
 

**Test Environment URL:**

https://sbpaymentservices.PayFort.com/FortAPI/paymentApi

**Production Environment URL:**

https://paymentservices.PayFort.com/FortAPI/paymentApi

###	Parameters Submission Type  

	REST POST request using JSON.

##	Get Payment Link  Status Service - Request

**Include the following parameters in the Request you will send to Amazon Payment Services:**

```shell
{
    "query_command": "CHECK_PAYMENT_LINK_STATUS",
    "access_code": "{{access_code}}",
    "merchant_identifier": "{{merchant_identifier}}",
    "merchant_reference": "Test-10080", 
    "signature": "{{signature}}"
}
```

```php
error_reporting(E_ALL);
ini_set('display_errors', '1');

$url = 'https://sbpaymentservices.payfort.com/FortAPI/paymentApi';
$arrData = array(
    'query_command'=> 'CHECK_PAYMENT_LINK_STATUS',
    'access_code'=> '{{access_code}}',
    'merchant_identifier'=> '{{merchant_identifier}}',
    'merchant_reference'=> 'Test-10080',  
    'signature'=> '{{signature}}'

   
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
    'query_command': 'CHECK_PAYMENT_LINK_STATUS',
    'access_code': '{{access_code}}',
    'merchant_identifier': '{{merchant_identifier}}',
    'merchant_reference': 'Test-10080',
    'signature': '{{signature}}'
    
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

arrData = 
{
    'query_command'=> 'CHECK_PAYMENT_LINK_STATUS',
    'access_code'=> '{{access_code}}',
    'merchant_identifier'=> '{{merchant_identifier}}',
    'merchant_reference'=> 'Test-10080',
    'signature'=> '{{signature}}'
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
String jsonRequestString = "{\n    \"query_command\": \"CHECK_PAYMENT_LINK_STATUS\",\n    \"access_code\": \"{{access_code}}\",\n    \"merchant_identifier\": \"{{merchant_identifier}}\",\n    \"merchant_reference\": \"merchantTest-10080\", \n    \"signature\": \"\"\n,}";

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

ATTRIBUTES     | Description
-------------- | ---------
**query_command** <br> Alpha <br> Mandatory <br> max: 20 | Command. <br> Possible/ expected values: CHECK_PAYMENT_LINK_STATUS <br> Special characters: _ |
**access_code** <br> Alphanumeric <br> Mandatory <br> max: 20 | Access code. <br> Example: zx0IPmPy5jp1vAz |
**merchant_identifier** <br> Alphanumeric <br> Mandatory <br> max: 20 |The ID of the Merchant. <br> Example: CycHZxVj |
**merchant_reference** <br> Alphanumeric <br> Mandatory <br> max: 40 |The Merchant’s unique order number. You can use either merchant_reference or payment_link_id to fetch details of the status  <br> Example: XYZ9239-yu898 <br> Special characters: - _ .|
**signature** <br> Alphanumeric <br> Mandatory <br> max: 200 | A string hashed using the Secure Hash Algorithm. (Please refer to section <a style="color:rgb(0, 150, 57)" href="#signature" target='_blank'>Signature</a> for more details). <br> Example: 7cad05f0212ed933c9a5d5dffa31661acf2c827a |
**payment_link_id** <br> Alphanumeric <br> Optional <br> max: 20 | The ID of the generated Invoice payment link. <br> Example: 148708392700020346 <br> Special characters: - _ .|


<aside class="notice">
Remember — Before sending the transaction value you must multiply the value by a factor that matches the ISO 4217 specification for that currency. Multiplication is necessary to accommodate decimal values. Each currency’s 3-digit ISO code will have a specification for the number of digits after the decimal separator.<br>

For example: If the transaction value is 500 AED; according to ISO 4217, you should multiply the value with 100 (to accommodate 2 decimal points). You will therefore send an AED 500 purchase amount as a value of 50000.<br>

Another example: If the amount value was 100 JOD; according to ISO 4217, you should multiply the value with 1000 (to accommodate 3 decimal points). You therefore send a JOD 100 purchase amount as a value of 100000.<br>
If your currency has three decimal code according to ISO code 3 , Please be advised that VISA transaction should be rounded to ZERO. Example 0.040 BHD or 0.050 BHD – transactions with decimals other than ZERO (0) will be declined.
<br>
</aside>


##	Get Payment Link Service - Response

**The following parameters will be returned in Amazon Payment Services's response:**

ATTRIBUTES     | Description
-------------- | ---------
**query_command** <br> Alpha <br> max: 20 | Command. <br> Possible/ expected values: CHECK_PAYMENT_LINK_STATUS  |
**merchant_identifier** <br> Alphanumeric <br> max: 20 |The ID of the Merchant. <br> Example: CycHZxVj |
**merchant_reference** <br> Alphanumeric <br> max: 40 |The Merchant’s unique order number. <br> Example: XYZ2939-yu898 |
**amount** <br> Numeric <br> max: 10 | The transaction's amount. <br> Example: 100 USD=1.00 USD|
**currency** <br> Alpha <br> max: 3 | The currency of the transaction’s amount in ISO code 3. <br> Example: USD |
**language** <br> Alpha <br> max: 2 | The received messages language. <br> Possible/ expected values: en / ar|
**request_expiry_date** <br> Alphanumeric <br> max: 25 | The invoice link expiry date.<br>  Example: 2017-12-20T15:36:55+03:00 |
**signature** <br> Alphanumeric <br> max: 200 | A string hashed using the Secure Hash Algorithm. (Please refer to section <a style="color:rgb(0, 150, 57)" href="#signature" target='_blank'>Signature</a> for more details). <br> Example: 7cad05f0212ed933c9a5d5dffa31661acf2c827a |
**payment_link_id** <br> Alphanumeric <br> max: 20 | The ID of the generated Invoice payment link. <br> Example: 148708392700020346|
**payment_link_status** <br> Alpha <br> Optional <br> max: 20 | The status of the generated Invoice Payment link <br> Possible/Expected values: Open, Closed, Paid, or Expired|
**user_attempts_count**<br>Numeric| The number of times a user opened the  payment link. 
**response_message** <br> Alphanumeric <br> max: 150 | Message description of the response code. It returns according to the request language. <br> Possible/ expected values: Please refer to section <a style="color:rgb(0, 150, 57)" href="#messages" target='_blank'>messages</a> |
**status** <br> Numeric <br> max: 2| A two-digit numeric value that indicates the status of the transaction.<br> Possible/ expected values: <a style="color:rgb(0, 150, 57)" href="#statuses" target='_blank'>statuses</a>|


<aside class="notice">
Remember - Every parameter the Merchant sends in the Request should be received by the Merchant in the Response -even the optional ones-.
</aside>
