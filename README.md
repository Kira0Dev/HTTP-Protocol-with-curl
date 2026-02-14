<img width="1356" height="613" alt="image" src="https://github.com/user-attachments/assets/a6bcb956-a307-40eb-847c-6bf675a8f84f" /># HTTP-Protocol-with-curl
Understanding HTTP Protocol with curl 

#Part 1 - Get request
<img width="1386" height="179" alt="image" src="https://github.com/user-attachments/assets/c9523d93-5e71-4e26-b791-639a9996b341" />
A. What type of content did the server return?
Some Headers, the userID, ID, Title and body.
B. Where do you see the resource ID?
in ID.
C. Can you see the HTTP status code?
No, but if I put "-i" after curl, it shows it, it is 200

#Part 2 - Viewing Response Headers
<img width="1370" height="653" alt="image" src="https://github.com/user-attachments/assets/a617c7e1-d50a-447c-a7a2-a6c707bbb2c0" />
D. What does 200 mean?
That the conection was succesful
E. What category of status code is it?
succesful
F. What other codes do you know?
By memory, 404, 405, 400 and 500. But I can see the ones on the presentation.

G. What would happen if Content-Type were text/html instead?
It will pass and error, maybe the response will fail and also will show "Content-Type: text/html"
H. Does the content-length match the actual size of the body?
Yes
I. Why is Connection important in high-traffic systems?
Improves performance by saving server resources.

#Simulating HTTP Errors
<img width="1356" height="613" alt="image" src="https://github.com/user-attachments/assets/f3d2c577-648d-43aa-8f62-9724dc1936ec" />

J. What status code did you receive?
404 (not found)
K. Is there a response body?
Yes, but an empty JSON
L. How does it differ from the successful case?
It exists and contains an JSON


#Part 4 - Sending data with POST request
M. What status code did the server return?
201 (created)
N. What does it mean?
The POST was succesfuli created
O. What headers appear in this response?
A lot
Date
Content-Type
Content-Lengt
Connection
access-control-allow-credentials
access-control-expose-headers
Cache-Control
etag
expires
location
nel
pragma
report-to
reporting-endpoints
Server
vary
via
x-content-type-options
x-powered-by
x-ratelimit-limit
x-ratelimit-remaining
x-ratelimit-reset
cf-cache-status
CF-RAY
alt-svc

#Part 5 - Sending Custom Headers
<img width="1358" height="642" alt="image" src="https://github.com/user-attachments/assets/bb049ba1-89b7-4783-8cef-c6283c813bd1" />

P. Does this API actually validate the token?
No, is a Mock
Q. What status code would a real secure API return if the token were invalid?
401, Unauthorized
R. What is the difference between 401 and 403?  
401 is when the server does not know the user, 403 is when it knows the user but the user is not allowed.

#Part 6 - Headers Only (No Body)
<img width="1355" height="568" alt="image" src="https://github.com/user-attachments/assets/85ed9fa8-13c8-4ff4-9c1e-c8e8f4085829" />

S. When would this be useful?
When you want data without having to download the full content
T. Why might monitoring systems use this approach?
For quickness or saving resources.

#Part 7 - Status Code Classification
Code	Category	Meaning
200	Success	OK. The action requested by the client was received, understood, and accepted
201	Success Created	The post was created successfuli
400	Client Error Bad Request	The client has a mistake on the url
401	Client Error Unautorized The server does not know the user
403	Client Error Forbiden	The Client is not allowed
404	Client Error Not Found The page does not exist
500	Server Error Internal Server Error The server is Failing

#Part 8 - Discussion
V. Why is it bad practice to always return 200, even on errors?
Because we know that we're conected, but we can not know if all the parameters were ok, if the process was ok, etc. etc. We do not know what happened.
