Certificates for Amazon Payment services 
When you use plugins, curl, or other HTTP clients to connect to Amazon Payment APIs, you can connect to APS servers securely using TLS certificates. When you use certificates, your API calls are secure and cannot be modified or read by unauthorized users. Using the certificates you connect to APS APIs securely using HTTPs. The certificates contain the following information:
* Host name of the server
* Information about the owner of the server/domain
* Duration of validity
* Identity of a trusted [certificate authority (CA)](https://en.wikipedia.org/wiki/Certificate_authority) that issued or signed this certificate. 

Clients connecting to the APS server perform [path validation](https://en.wikipedia.org/wiki/Certification_path_validation_algorithm) on the certificate. The following parameters are checked in the certificate:
* The subject field of the certificate  are matched with the domain name of the server being connected to
* The certificate isn’t expired
* A trusted CA issued the certificate. 

## Certificate pinning
When you pin a certificate, you hard code an endpoint with an expected certificate or public key.

APS does not recommend pinning certificates. When a new certificate is released on the LIVE or TEST environment, you will no longer be able to connect or use APS APIs due to handshake failure or trust errors. 

If you do certficate pinning, you have to update your  custom list of allowed certificates to accept the new certificate.

Please make sure you limit the pinning to the root certificate. If you pin the entire or partial certificate, your integration will no longer work.

## Endpoints and certificates used by APS
Server certificates used on APS API endpoints
APS servers present these certificates in order to authenticate when merchants establish secure connections to our API endpoints.

Endpoint | New intermediate | New root
-- | -- | --
[checkout.payfort.com](http://checkout.payfort.com/) | DigiCert Global Root G2
[paymentservices.payfort.com](https://paymentservices.payfort.com)| DigiCert Global Root G2



