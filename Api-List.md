**Settings**

GET : <https://api.flowzdigital.com/crm/settings>

header: 

      subscriptionId: cf6284e2-4a02-4fc9-8a13-3f7575ac0ef1,
      Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI1YWExMGJiNzhjNGUxOTAwMTU2ZTljMjUiLCJpYXQiOjE1MjY2MjkzNDUsImV4cCI6MTUyNjcxNTc3NSwiYXVkIjoiaHR0cHM6Ly95b3VyZG9tYWluLmNvbSIsImlzcyI6ImZlYXRoZXJzIiwic3ViIjoiYW5vbnltb3VzIn0.6oHaLoaTR9MP-TjuY5YrXBBYosUbDs7LL2zpeIAFiBM


POST: <https://api.flowzdigital.com/crm/settings>

header: 

     subscriptionId: cf6284e2-4a02-4fc9-8a13-3f7575ac0ef1,
     Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI1YWExMGJiNzhjNGUxOTAwMTU2ZTljMjUiLCJpYXQiOjE1MjY2MjkzNDUsImV4cCI6MTUyNjcxNTc3NSwiYXVkIjoiaHR0cHM6Ly95b3VyZG9tYWluLmNvbSIsImlzcyI6ImZlYXRoZXJzIiwic3ViIjoiYW5vbnltb3VzIn0.6oHaLoaTR9MP-TjuY5YrXBBYosUbDs7LL2zpeIAFiBM


data:

    "configName":"demo",
    "certificate": "LS0tLS1CRUdJTiBSU0EgUFJJVkFURSBLRVktLS0tLQpNSUlDWEFJQkFBS0JnUUMrSEtURWZpN1JJM1NLUnA4dC91SUFoTm9PR2xReGlPVWdxUDJRYUNZc1dGcmdwN2JBCkg4Rk1Jckt2OFlDbVh5U1dsY3Exc0hLQWYwZ2NGc3R0Tm1yRTcybWRIWVZDOFBGS2FrTGMrNnU0UnZiRnoyZFYKb3RJMGJINzVqMGoyN0VEMmJ2ZTdnMGlncThZOGVaUU5UcUprQm9zRFREdTJpVkZtY0Y3bmdYbVJ3UUlEQVFBQgpBb0dCQUowSzJrejZrei90MHVJNnJsbDNlRWZIZHIwNW9KeitvWStXS1VlMTBQckd6ZU5RaDVVelppQzNkUFlFClFDcXU0M0dGTVZ0ZTgyY1VQWVArakhLZUJobFZmOEp2UkxLRE41a2dzUElFRWJ6a2ZaUFByVUtBbVVCN09vTnEKb1hBODlHSXJMSjlWVUNubFlrN1VscURacVJ1WXVLMHhBYjN4dFNkUWZoQW8vMVdsQWtFQTVrMkFpSWIwUXl5Nwo0MGJnRDRPVks2R01OaHZCbTR3K0JLVkJvSVZ2WGVsaTdnNVJrSmxyUURWUlVKQXlmT09EdjQ3K21EWHdBZ2p2CkxOL0xtZGFiRndKQkFOTlRHM1RZeFlnTHpHSHl6bDltOURYeTQ2dnVUWXdTWHgzZnY5TUM4QmV1U0NjeTgvQVIKS3hoQkRjZWpleHV4bzV6d0FmMkxuanVTR05kK3RXMk5ZT2NDUUJtTUkyUUJ4SHJuTFhpSzFqUWlYcHZXY2QxVwp1dVZzYXp6TXNEa0VWRlJRblg3VzY4bGttM2NsOHYxQzRiYms3aXFEekU1S1BYT2NWaHZlUDVHek1zVUNRREJDCkRFVVVzNWNyeXBLYmxoRW5PNkdPUS91aFFjZzQ4Y3VxcXUyUEFERUlOYVh0OXRMZHVNK2pHM2g1bHNWdVBZUzcKTWxrcUp3cEhoTERCV01FWnhnVUNRR09CT3hFMWxFRnozZ2NCWHAyZnA2WE1NR0wrSjNWN251SUxqQk1KaUlVNApQM1pnVzF5aWE0Z21PRnFNTFRYOS9rQzF5c3pSZC9aRDRwN0ZJRldKbmZVPQotLS0tLUVORCBSU0EgUFJJVkFURSBLRVktLS0tLQo=",
    "useragent":"xero",
    "consumerKey":"123",
    "consumerSecret":"pqr",
    "domain":"Xero",
    "pem":"1501480686000-privatekey.pem",
    "isActive":true,
    "isDeleated":false,
    "subscriptionId":"cf6284e2-4a02-4fc9-8a13-3f7575ac0ef1"


***

**Cloudinary file upload**

POST : https://api.flowzdigital.com/crm/cloudinaryupload

data : 

    file :

    {

        filename: "listofurl.txt",
        url: "<data:application/javascript;base64,dmFyIHBhdGggPSByZXF1aXJlKCdwYXRoJykKdmFyIGV4cHJlc3MgPSByZXF1aXJlKCdleHByZXNzJykKdmFyIGFwcCA9IGV4cHJlc3MoKQp2YXIgZXhwaGJzID0gcmVxdWlyZSgnZXhwcmVzcy1oYW5kbGViYXJzJykKdmFyIHNlc3Npb24gPSByZXF1aXJlKCdleHByZXNzLXNlc3Npb24nKQp2YXIgYm9keVBhcnNlciA9IHJlcXVpcmUoJ2JvZHktcGFyc2VyJyk7CmxldCBhc3luYyA9IHJlcXVpcmUoJ2FzeW5jYXdhaXQvYXN5bmMnKTsKbGV0IGF3YWl0ID0gcmVxdWlyZSgnYXN5bmNhd2FpdC9hd2FpdCcpOwp2YXIgZnMgPSByZXF1aXJlKCdmcycpCgphcHAudXNlKGJvZHlQYXJzZXIudXJsZW5jb2RlZCh7IGV4dGVuZGVkOiB0cnVlIH0pKTsKYXBwLnVzZShib2R5UGFyc2VyLmpzb24oKSk7CgpsZXQgaGJzID0gZXhwaGJzLmNyZWF0ZSh7CiAgICBkZWZhdWx0TGF5b3V0OiAnbWFpbicsCiAgICBleHRuYW1lOiAnLmhicycsCiAgICBsYXlvdXRzRGlyOiBgJHtfX2Rpcm5hbWV9L3ZpZXdzL2xheW91dHNgCn0pCgphcHAuc2V0KCd2aWV3IGVuZ2luZScsICdoYnMnKQphcHAuZW5naW5lKCdoYnMnLCBoYnMuZW5naW5lKQoKYXBwLnVzZShleHByZXNzLnN0YXRpYyhwYXRoLmpvaW4oX19kaXJuYW1lLCAncHVibGljJykpKQphcHAudXNlKHNlc3Npb24oe3NlY3JldDogJ3NlY3JldCcsIHJlc2F2ZTogJ2ZhbHNlJywgc2F2ZVVuaW5pdGlhbGl6ZWQ6ICdmYWxzZSd9KSkKCnZhciB4ZXJvID0gcmVxdWlyZSgnLi94ZXJvY2xpZW50JykKdmFyIHFiID0gcmVxdWlyZSgnLi9hcHAnKQovLyB2YXIgeGVyb2Z1biA9IHJlcXVpcmUoJy4veGVyb2Z1bmN0aW9uJykKdmFyIGFwaSA9IHJlcXVpcmUoJy4vYXBpeGVybycpCnZhciBhcGlxYiA9IHJlcXVpcmUoJy4vYXBpcWInKQoKYXBwLmdldCgnLycsIChyZXEsIHJlcykgPT4gewogICAgcmVzLnJlbmRlcignaW5kZXgnKQp9KQoKYXBwLnVzZSgnL3hlcm8nLCB4ZXJvKQphcHAudXNlKCcvcWInLCBxYikKYXBwLnVzZSgnL2FwaS94ZXJvJywgYXBpKQphcHAudXNlKCcvYXBpL3FiJywgYXBpcWIpCgphcHAubGlzdGVuKDMwMDEsICcxNzIuMTYuMjMwLjg4JywgZnVuY3Rpb24gKGVycikgewogICAgY29uc29sZS5sb2coJ0V4YW1wbGUgcm91dGVyIGxpc3RlbmluZyBvbiAxNzIuMTYuMjMwLjg4OjMwMDEhJykKfSkKCm1vZHVsZS5leHBvcnRzPWFwcAo>="

    },
    folder: 'crm'


***

**contacts**

GET : https://api.flowzdigital.com/crm/contacts?settingId=d01aecc6-cb7b-4e86-a0df-a8f904d9b947

POST : https://api.flowzdigital.com/crm/contacts

data: 

     "settingId":"d01aecc6-cb7b-4e86-a0df-a8f904d9b947",
     "Name":"Krishna",
     "ContactStatus":"ACTIVE",
     "EmailAddress":"kdalsania@gmail.com",
     "AddressLine1":"601-607, Lalita Tower",
     "AddressLine2":"",
     "City":"Vadodara",
     "Country":"India",
     "PostalCode":"390000",
     "PhoneNumber":"1234567890"


***

**invoice**

GET : https://api.flowzdigital.com/crm/invoice?settingId=d01aecc6-cb7b-4e86-a0df-a8f904d9b947

POST: http://api.flowzdigital.com/crm/invoice

data: 

     "settingId":"d01aecc6-cb7b-4e86-a0df-a8f904d9b947",
     "Name":"Digitalize",
     "DueDate":"2018-05-30T18:30:00.000Z",
     "products": [{
        "description":"Sales Invoice",
        "qty":"200",
        "amount":10,
        "tax":0

     }]


***

**transaction**

GET: https://api.flowzdigital.com/crm/transaction?settingId=d01aecc6-cb7b-4e86-a0df-a8f904d9b947


***

**payment**

POST: https://api.flowzdigital.com/crm/payment

data:

     "settingId":"d01aecc6-cb7b-4e86-a0df-a8f904d9b947",
     "gateway":"stripe",
     "id":"9e7731da-28ac-4bef-9459-d24af4d47174",
     "amount":100,
     "Name":"Digitalize",
     "type":"Visa",
     "cardNumber":"4242424242424242",
     "expMonth":"06",
     "expYear":"19",
     "cvc":"123"