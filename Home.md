Hello ServiceNow Developers! 

One month ago we were working on a private project that contains main phase related to authenticate our ServiceNow instance with third-party provider and The most important challenge we faced was that Service-Now does not support OAuth 1.0 for authentication, I've read some articles about how difficult it is to integrate JIRA for example with Service-Now because JIRA relies on this type of authentication, Also as I read on the community: "ServiceNow: OAuth 1.0 has been officially deprecated as of April 20, 2012 because of session fixation attack."

Let's talk more technical details now, Can we integrate ServiceNow via REST messages using OAuth 1.0 authentication method? the answer is YES.

### What will you need? 
You need to generate a signature which is the main and only element that we will send by HTTP request header, In order to generate a valid and accurate signature you must have the following details: 

1. Consumer Key : You can get this key from your endpoint provider(JIRA, Mastercard, etc).
1. API Key Secret Key: You can get this key from your endpoint provider(JIRA, Mastercard, etc).
1. Access Token: You can get this key from your endpoint provider(JIRA, Mastercard, etc).
1. Access Token Secret: You can get this key from your endpoint provider(JIRA, Mastercard, etc).
1. Nonce Unique Key: Random text of letters and numbers(for exmaple: 5FcblldoxeV44).
1. Timestamp: timestamp is expressed in UTC in UNIX format, expressed as the number of seconds since January 1, 1970.(for example: 1587025108.
1. Version: this will refer to the OAuth version so its a static value always should be 1.0
1. Oauth Signature Method: hmac-sha256, hmac-sha512, hmac-sha1, The value that should use will depend on the endpoint provider.
1. Endpoint(API) URL: for exmaple( https://jsonplaceholder.typicode.com/todos/1 ).
1. Method: for exmaple(POST,GET,PUT,etc).
1. Request Paramaters: for exmaple(https://jsonplaceholder.typicode.com/todos/id=34), id=34 will considar as a paramater.

### Let's reflect these variables into Service-Now:

![](https://i.ibb.co/M567JzB/Screen-Shot-2022-03-11-at-10-27-56-PM.png)

To get the time-stamp we will need the following function, for your information some endpoints do not accept sending a request after a certain period of time has passed, so once you generate the time-stamp you have a limited time to send your request.

![](https://i.ibb.co/tKTWvMY/Screen-Shot-2022-03-11-at-10-42-46-PM.png)

Now to generate the nonce unique key you can user a simple function provided by Service-Now:

`  getNonce: function() {
        return gs.generateGUID();
    },`


You need to create a core function that will make everything works, this core function will send some paramaters to the signature creation function.

![](https://i.ibb.co/2WXyJZX/Screen-Shot-2022-03-11-at-10-57-18-PM.png)



We will now send all these variables to the signature creation function, You should not modify any part of this function
Credit for: adiddigi, This guy created this function 9 years ago.


![](https://i.ibb.co/MGpW3t6/Screen-Shot-2022-03-11-at-11-20-41-PM.png)


This function will take the access token as Paramaters, API Endpoint, Method, The secondary operation here is to convert all the variables to Percent-encoding. It's a simple operation, for example, you convert the % symbol to %25, " to %22

![](https://i.ibb.co/rsDGrB5/Screen-Shot-2022-03-11-at-11-11-18-PM.png)

Now you need to add these lines of code to the Core function in order to send the generated signture to the final stage:

