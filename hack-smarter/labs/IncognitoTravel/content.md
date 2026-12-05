---
source: Hack Smarter
title: Incognito Travel
difficulty: easy
tags: AWS, Cognito, Account Takeover
summary: A vulnerable Amazon Cognito instance allows for account take over. The attacker is able to find a valid user and take over their account, granting them admin privileges.
target: https://www.hacksmarter.org/courses/10115bdd-ca15-49c4-b34c-670645fc55ab/take
platform: https://www.hacksmarter.org/
---
! Incognito Travel is rolling out a new authentication process for their flagship travel application. Before deploying to production, they have contracted Hack Smarter to rigorously test the new authentication flow. The target application leverages Amazon Cognito to handle its identity and access management. The client has provided you with the URL but no other information for intitial access.

## [01] Site Enumeration, Identifying Amazon Cognito

We got insight from our briefing that the site is using `Amazon Cognito` to handle `identity and access management (IAM)`. Looking at the landing page of the site, it seems quite simple. We have only a few sections to investigate on the main site.
![Inspecting the landing page.](./images/landing.png)

Looking at the **About** section, we get a users email.

![Cory's email.](./images/cory.png)

We can stash this in our pocket for now as it may come in handy later. Looking at the source code of the page, we can also verify the site is using Cognito.
```js
        const COGNITO_CONFIG = { userPoolId: 'us-east-1_n2LXBJeRI', clientId: '6qhsfh8jdsa56abr4j9ck7mmu8' }; // COGNITO_CONFIG also hints at using Cognito for IAM
        const API_URL = 'https://6xmk1rjgbk.execute-api.us-east-1.amazonaws.com'; 
        let isLogin = true;

        function openModal() { document.getElementById('login-modal').style.display = 'flex'; }
        function closeModal() { document.getElementById('login-modal').style.display = 'none'; }
        function logout() { localStorage.clear(); location.reload(); }

        function toggleAuth() {
            isLogin = !isLogin;
            document.getElementById('modal-title').innerText = isLogin ? 'Authenticate' : 'Request Access';
            document.getElementById('action-btn').innerText = isLogin ? 'Login' : 'Submit Request';
            document.getElementById('toggle-link').innerText = isLogin ? 'Request Access' : 'Return to Authentication';
            document.getElementById('message').innerText = '';
        }
``` 

Upon trying to login, we see the option to request access to the site.
![Request access option.](./images/request.png)

We can enter some arbitrary credentials and see that we are granted access.
![Granted access.](./images/granted.png)

I got stuck here and decided it was time to dig deeper.

## [02] Account Takeover, Privilege Escalation

I began doing research on Amazon Cognito, and having no prior experience with this, I went down the rabbit hole. I found [this article](https://trustoncloud.com/blog/exploit-two-of-the-most-common-vulnerabilities-in-amazon-cognito-with-cloudgoat/) that goes over a couple common vulnerabilities in Cognito. We did not need to investigate the first attack, as we don't need to bypass the sign up. So naturally we investigate the next attack, account take over. First, it explains we need to grab our access token. Looking at our browser storage we can see two tokens. Decoding them we are able to identify which one is the access token. We can then export our token in the terminal and inspect it with the aws cli tool.

```json
$ aws cognito-idp get-user --region us-east-1 --access-token $TOKEN

{
    "Username": "xxxxxxxx",
    "UserAttributes": [
        {
            "Name": "email",
            "Value": "grehaus@hacksmarter.hsm"
        },
        {
            "Name": "sub",
            "Value": "xxxxxxxx"
        }
    ]
}
```

We can try to mimic the exploit from the article by changing the email to the user we found earlier, but we get an error.
```bash
$ aws cognito-idp update-user-attributes --access-token $TOKEN --user-attributes '[{"Name":"email","Value":"cory@hacksmarter.hsm"}]'

aws: [ERROR]: An error occurred (AliasExistsException) when calling the UpdateUserAttributes operation: An account with the given email already exists.
```

I started to dig deeper and found [this article](https://www.cobalt.io/blog/full-account-takeover-via-aws-cognito-misconfiguration) that explains how to perform an account take over. Essentially, we can exploit this if a few things fall into place:
- We have a writeable attribute
- The application identifies users by the email attribute
- The application confuses case-sensitive with case-insensitive attributes

The interesting part of this is the case sensitivity. We saw previously when trying to update our email as `cory@hacksmarter.hsm` we got an error. But when we try `CORY@hacksmarter.hsm` we do not get an error. We can attempt to login as CORY@hacksmarter.hsm with the same password we registered with our user, and we are able to login.
![Admin access.](./images/admin.png)

The reason this happens is the confusion between Cognito and email providers. Per the previously stated article:

```term
Providers enforce case-insensitivity to prevent user confusion and delivery issues. This industry-wide practice means users expect Victim@example.com and victim@example.com to be the same account. The mismatch between Cognito's case-sensitive storage and universal case-insensitive email handling creates this vulnerability.
```

Same SAME, but DiFFerEnt.
