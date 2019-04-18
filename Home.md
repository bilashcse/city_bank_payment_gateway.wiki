Welcome to the City Bank Payment Gateway wiki!

# How to setup ?
- Coming soon . . .

# How to start ?
## Pay Payment
At first run `npm install`. Now server is ready to start. 
Open browser & hit `http://localhost:3000`. Now a request will send to city bank gateway to initiate create order session. If this request will successful, you will get a redirect url, orderId, sessionId; Here redirectUrl is needed to hit on browser. Now you will see Payment page of City bank. You will need to fill all the fields properly. Then submit the request. 
If your payment will approved, then you will get the response on `http://localhost:3000/approved`. 
If you payment will denied then you will get response on `http://localhost:3000/denied`. 
Similarly if payment will canceled, then you will get response on `http://localhost:3000/canceled` with payment details information.

## Get Payment Information
If you want to get your payment information, hit 
`http://localhost:3000/payment?orderId='XXXX'&sessionId='XXXXXXXXXXXX'` on your browser. If this request will successful, you will get payment info against those orderId & sessionId.