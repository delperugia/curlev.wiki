## Future

### Rate limiting
Using the CURLOPT_MAX_RECV_SPEED_LARGE and CURLOPT_MAX_SEND_SPEED_LARGE options.

### Retry logic
When a request terminates with:

 - CURLE_COULDNT_RESOLVE_HOST
 - CURLE_COULDNT_RESOLVE_PROXY
 - CURLE_COULDNT_CONNECT
 - CURLE_SSL_CONNECT_ERROR
 - CURLE_PEER_FAILED_VERIFICATION
 - HTTP 429, 500, 502, 503 or 504

retry once after an asynchronous delay.

### Protocols
FTP, FTPS, SCP, SFTP, SMTP, SMTPS...

### VCPKG



