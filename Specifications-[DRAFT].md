As described in the [Steemit 2017 Roadmap](https://steem.io/2017roadmap.pdf):

> Steem Login and Signing Service for Third-Party Applications
> 
> Third-party applications that wish to integrate with the Steem Blockchain can do so easily via
existing tools. Accessing and displaying data from the blockchain is straightforward and will
become even simpler as more of our developer-specific features ship.
> 
> However, applications that wish to permit users to take actions and publish data into the
blockchain face challenges surrounding the private and safe handling of users’ cryptographic
keys. Handling such high-value cryptographic key material is risky, error-prone, and exposes
users to potential fraud should a third-party site suffer from a vulnerability or breach (as has
occurred many, many times with other cryptocurrency applications). Each site that wishes to
permit users to log in to that site with their Steem Login, post content, vote, or send
payments should not have to re-solve these same troublesome problems.
> 
> We intend to build a special application known as a “signing service”, easily integrated by
third-party sites, whereby such sites can request the performance of a specific action by a
given user. Users will be able to pre-configure such access on a per-third-party-site basis, with
the signing service remembering their preferences. Sites requesting new access will cause a
user to be prompted with a confirmation, containing a clear and unambiguous indication of
the action to be performed on their behalf. This special application will be operated and
secured by Steemit in accordance with the highest levels of security and prudence. Users will
be discouraged from providing their keys to third-party sites, though ultimately nothing
technically prohibits them from directly using any site they wish (should they choose to
eschew our protections).
> 
> Use of the signing service by third-party sites that are discovered to be fraudulent or
breached will be temporarily or permanently suspended by Steemit, Inc, protecting users
from attack without their intervention.
> 
> Care will be taken to ensure that Steemit, Inc never has the power to unilaterally act on an
account’s behalf, preventing us from being in any custodial position over end-user STEEM,
Steem Dollars, or Steem Power.

## Overview

On the current version of SteemConnect, when user login, his private posting WIF is stored encrypted in his cookies. User authorize application, then the application send requests to SteemConnect API for broadcast posting operations. These requests can only be sent from the user browser because it contain the WIF required to create a signature. When user logout, the cookie is deleted.

This flow is working but has some limitations:

- Applications cannot use SteemConnect from server side. This make some use not possible like scheduled posts or bots.  
- SteemConnect server require user posting WIF for sign an operation. If the server is corrupted, the hacker could potentially see posting WIF of users when they are sending request to the API.  

SteemConnect 2 (or Sc2) intent to give more security for users and flexibility for applications with a completely new flow.

To setup an application on Sc2, the developer create or designate a Steem account. This account is known as proxy account. User authorize the application by granting the proxy account his posting authority. The operation for grant posting authority is broadcasted on user browser using his active or owner WIF. The proxy account must authorize Sc2 master account to post on his behalf. Using 2 levels delegated posting authority, master account can post for the proxy account which can post for user.

## Pages

#### Home
  - Landing page user
  - Landing page developer

#### Auth
  - `/login` Login
  - `/signup` Signup

#### Dashboard
  - `/dashboard` Last operations broadcasted by application

#### User
  - `/profile` Edit profile
  - `/permissions` Edit permissions

#### Applications
  - `/apps` Explore applications
  - `/apps/@:clientId` See details of a specific application
  - `/apps/authorized` Authorized applications
  - `/revoke/@:clientId` Revoke an application
  - Revoke a token(s)
  - Report an application
 
#### Developers
  - `/apps/create` Create an application 
  - `/apps/@:clientId/edit` Edit an application
  - `/apps/@:clientId/stats` Statistics about the application usage

#### Docs
  - `/docs/oauth2` OAuth 2
  - `/docs/libraries` Libraries
  - `/security`

#### Admin
  - Disable or enable an application

#### OAuth2
  - `/oauth2/authorize` Authorize an application

#### Hot signing
  - `/sign/:operation` Sign any operation in browser
  - `/sign/txs` Multiple operation signing

## API

#### OAuth2
  - `/api/oauth2/token` Create a token
  - `/api/oauth2/token/revoke` Revoke a token

#### Sc2 API
  - `/api/me` Retrieve user identity
  - `/api/broadcast` Broadcast posting operation

## Database schema

#### Applications details
Application settings are saved off-chain.

```
apps:
  - client_id
  - secret
  - owner
  - redirect_uris
  - name
  - description
  - icon
  - website
  - disabled
  - created_at
  - updated_at
```

#### Active access tokens
If an application use an access token that is not present on this table, the token will be considered as invalid. This verification allow the user or administrators to revoke token(s).

```
tokens:
  - client_id
  - user
  - token
  - created_at
```

#### Broadcast history
All transactions broadcasted by the authorization server are recorded. This allow the authorization server to calculate rate limit for the API and also provide users the details of operations.
```
broadcast_history:
  - client_id
  - user
  - token
  - operation_type
  - operation_payload
  - tx_id
  - created_at
```