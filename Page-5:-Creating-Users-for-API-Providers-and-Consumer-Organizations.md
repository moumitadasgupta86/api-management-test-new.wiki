Create a user for each organization before you create separate organizations:

**Step 1:** Log back into API Manager UI as the apiprov user and select "Create a new Organization" 

**Step 2:** Select the Plans tab and choose the Gold Plan to create a new plan.

(**Note**: Based on API Usage you get access to two Plans: **Silver **and **Gold**)

**Step 3:** After API is defined, we need to define its implementation. The plan tab shows the plans available for the applied API.

**Step 4:** Repeat the same process to create the API Consumer Organization

**Step 5:** Unlike the earlier process, the first step is to create a new application and then search for the API you want the API application to use.

**Step 6:** After you finish with the above steps, ensure that the client is able to access API through API Gateway.








Note there are two types of plans available that is gold and silver based on API
usage. 
8 | Chapter 1 Welcome to Open Source API Management
7. In order to be able access the API through the API Gateway, we have to
provide the API Key with each request. combine the API Key and HTTP
endpoint. The API Key can be provided either through an HTTP Header
(X-API-Key) or a URL query parameter. An API request example:
https://localhost:8443/apiman-gateway/ACMEAPIs/echo/1.0?
apikey=ed4564c1-2715-45f6-881e-ca8bc1168d17
8. The set up is done. Now, we can fire up the client and watch the policies in
action as they are applied at runtime by the API Gateway.
9. Open a new browser window or tab, and enter the URL for the managed API.
What happens first is that the authentication policy is applied and a login
dialog is then displayed.
10. Enter the username and password (user1/password) that we defined when
we created the authentication policy to access the API. The fact that you are
seeing this dialog confirms that you are accessing the managed API and are
not accessing the API directly.
11. When you send a GET request to the API, you should see a successful
response:
{
 "method" : "GET",
 "resource" : "/apiman-echo",
 "uri" : "/apiman-echo",
 "headers" : {
 "Cookie" : "s_fid=722D028B20E49214-13EAE1456E752098;
 __utma=111872281.807845787.1452188093.1460777731.1460777731.4;
 __utmz=111872281.1452188093.1.1.utmcsr=(direct)|utmccn=(direct)|
utmcmd=(none); _ga=GA1.1.807845787.1452188093;
 __qca=P0-404983419-1452188093717; __utmc=111872281",
 "Accept" :
"text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
 "User-Agent" : "Mozilla/5.0 (X11; Linux x86_64; rv:38.0)
Gecko/20100101
 Firefox/38.0",
 "Connection" : "keep-alive",
 "X-Identity" : "user1",
 "Host" : "localhost:8080",
 "Accept-Language" : "en-US,en;q=0.5",
 "Accept-Encoding" : "gzip, deflate",
 "DNT" : "1"
 },
 "bodyLength" : null,
Configuring API provider and Consumer | 9
 "bodySha1" : null
}