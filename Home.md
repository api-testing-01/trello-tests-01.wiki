# API Test Trello
First meeting notes:

Boards Endpoint is going to be use in general.
Endpoints to be covered by each teammate:
* Members --> Marco
* Cards --> Carmen
* Check lists --> Mary
* Lists --> Emely
* Custom Fields --> Ruben

# Action items:
* Create trello accounts
* Add tasks into the Project board
* Add initial API framework
* 5 scenarios on Sprint1 should be done

# Project
1. Exploratory testing.
	Features
	1. Acceptance
	2. Functional
	3. Negatives
	4. Boundary 
	....

2. Repository 
* static code analysis
* CI Travis

3. ~ 15 TCs / person

{
  "pivotal": {
    "baseUri": "https://www.pivotaltracker.com/services/v5",
    "credentials": {
      "owner": {
        "token": ""
      }
    }
  },
  "trello": {
    "baseUri": "https://api.trello.com/1",
    "credentials": {
      "owner": {
        "key": "6cfaa98482a7a22bfadf2452dee8eaa1",
        "token": "d5b452cbc3a23b67d6d903d0c145b2e30e1ef73448ec3dc26b66d90b78114f0b"
      },
      "user1": {
        "key": "63c9841ae69779efcbc84d008326f659",
        "token": "35bfd501aaf000bf7872e3d5af73d3f69ce9988c270451e590283224fb8c65de"
      },
      "user2": {
        "key": "fb2f64be99c5cb3e1e00351b64fcacfb",
        "token": "398e84d9c75eef873a63241fe8677d43a16fdccfed5ad1da98d8e0a3778d7c8e"
      },
      "user3": {
        "key": "eb320de3be560174ae0b7f0da93de150",
        "token": "ab6cc3bd667e27b2546712e59717e2a3c94495119ab677b94fb12f4766d5b050"
      },
      "user4": {
        "key": "634dc2ad4cfd41ffe7bf33f00143957a",
        "token": "76ecb494a7186f9d65d2e6f43e82772c3ac2c068dfc9a64867abbc174dc6b8c3"
      }
    }
  },
  "sfdc": {
    "credentials": {
      "admin": {
        "clientId" : "",
        "clientSecret" : "",
        "securityToken": "",
        "userName": "",
        "password": ""
      }
    }
  }
}
