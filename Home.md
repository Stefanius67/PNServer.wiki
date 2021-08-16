With this package, web push notifications can be created, encrypted and sent via HTTP request. The subscriptions can be saved and managed. Optionally, the package automatically deletes expired or no longer valid subscriptions.
The JavaScript code required on the client side is also included in the package - this has to be slightly adapted to your own project.

> **Important:**  
> The client side of this package works with the Javascript Notification API, which is only available in a secure context (HTTPS). Thus, the complete package also depends on running in a secure context (also in the test environment - unless both the server and the client run via ***'localhost'***).  
> [Here you can read more about how to set up a secure context in the local development environment](./Create-trusted-certificates-for-development-in-secure-context-on-a-local-network). 

## required PHP Libraries
- cURL (curl)
- Multibyte String (mbstring)
- OpenSSL (openssl)
- GNU Multiple Precision (gmp)
- BC Math (bcmath)

**there are no dependencies to other external libraries!**

