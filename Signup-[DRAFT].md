SteemConnect will give ability for third party apps to create a Steem account for new users. Third party app can verify user email and phone on their side and create a signup link from SteemConnect SDK. The new account will be created and paid using the app proxy account with STEEM or delegated VESTS. Here is the flow:

- User visits example.com and clicks sign up
- Example.com verify user phone and email at their wish.
- Example.com server generate a signup link with SteemConnect API and their application secret.
- User is redirected to steemconnect.com through the signup link
- User provides account name
- On next step steemconnect.com generates 12 words brain key and asks user to store it somewhere off-line
- On next page steemconnect.com asks user to confirm his 12 words brain key
- steemconnect.com server create account for the user and pay the fee or delegate VESTS from the app proxy account
- steemconnect.com add the proxy account and adds one extra posting authority to the account
- steemconnect.com stores a token in user’s browser that authenticates this user’s current browser
- User is redirected to example.com with an access token that identity him.
- Now user can post and vote from example.com.