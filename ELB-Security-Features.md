## Purpose

Capture the latest Elastic Load Balancing security standards and document new features.

## Security Enhancements

### Perfect Forward Secrecy

This security feature uses a derived session key to provide additional safeguards against the eavesdropping of encrypted data. This prevents the decoding of captured data, even if the secret long-term key is compromised.

Elliptic Curve Cryptography (ECDHE) cipher suites. Most major browsers now support these newer and more secure cipher suites.

`{ "Name" : "ECDHE-ECDSA-AES128-GCM-SHA256", "Value" : "true" },`

`{ "Name" : "ECDHE-RSA-AES128-GCM-SHA256",   "Value" : "true" },`

`{ "Name" : "ECDHE-ECDSA-AES128-SHA256",     "Value" : "true" },`

`{ "Name" : "ECDHE-RSA-AES128-SHA256",       "Value" : "true" },`

`{ "Name" : "ECDHE-ECDSA-AES128-SHA",        "Value" : "true" },`

`{ "Name" : "ECDHE-RSA-AES128-SHA",          "Value" : "true" },`

`{ "Name" : "ECDHE-ECDSA-AES256-GCM-SHA384", "Value" : "true" },`

`{ "Name" : "ECDHE-RSA-AES256-GCM-SHA384",   "Value" : "true" },`

`{ "Name" : "ECDHE-ECDSA-AES256-SHA384",     "Value" : "true" },`

`{ "Name" : "ECDHE-RSA-AES256-SHA384",       "Value" : "true" },`

`{ "Name" : "ECDHE-RSA-AES256-SHA",          "Value" : "true" },`

`{ "Name" : "ECDHE-ECDSA-AES256-SHA",        "Value" : "true" }`

