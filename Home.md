## Questions
 - should the user callback invoked before releasing the join()?
 - should received header keys be lowercased?
 - should unknown authorization and option keys be ignored or not?

## Possible new functionalities

### Rate limiting
Using the CURLOPT_MAX_RECV_SPEED_LARGE and CURLOPT_MAX_SEND_SPEED_LARGE options.

### Retry logic
When a request terminates with:
 - CURLE_COULDNT_CONNECT
 - CURLE_COULDNT_RESOLVE_HOST
 - CURLE_SSL_CONNECT_ERROR
 - CURLE_NO_CONNECTION_AVAILABLE
 - CURLE_UNRECOVERABLE_POLL
 - an HTTP error 5xx
retry once after an asynchronous delay.

### Protocols
FTP, FTPS, SCP, SFTP, SMTP, SMTPS...

### JSON helpers
Which one? Offer several generic helpers?

### VCPKG



