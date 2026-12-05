---
source: Hack Smarter
title: Hunter
difficulty: easy
tags: User Enumeration
summary: An attacker is able to find valid users based on the applications response time.
target: https://www.hacksmarter.org/courses/19723a54-6e4b-410e-b9e3-371f702e0f5c/take
platform: https://www.hacksmarter.org/
---
! You are an operator for the Hack Smarter Red Team, currently conducting a black-box assessment on a client's external login portal. As part of the initial reconnaissance phase, our OSINT analysts have compiled a list of potential usernames. You need to identify which one is a valid username for the web application.

## [01] Enumerating the Site

According to our briefing, our only task is to find a valid user. We are given a list of usernames as well. Navigating to the main site, we are greeted with a login page.
![Landing page.](./images/landing.png)

We seemingly only have a login page to work with, however, there is also a `Forgot Password` function. We can try the infamous sqli payloads, but we get nothing. The next step is to investigate the password reset function.

## [02] Finding Valid Users

The reset password function only asks for a username. Looking back at our briefing, this is the perfect time to use the username list we were given. We can load up Burp Suite and utilize the `Intruder` function. This will allow us to specify the field we want to attack, and assign the wordlist to it. 
![The Intruder function in Burp Suite.](./images/sniper.png)

We can run the sniper attack which run a single wordlist against a single field. After letting the attack run for some time, we notice something interesting.
![A significantly higher responce time.](./images/pwn.png)

One of the users has a significantly higher response time. This indicates that user **is** a valid user. Why does this indicate this user is valid? We see all responses and reponse size is identical. The only thing different about these requests is the response time. The response time is a subtle indicator that the backend of the application has successfully retrieved the user we passed to it and tried to look up the user information. Why does this matter, and how can we infer that this user exists? Suppose you are a new hire at a company (in this instance, the pentester testing the security of the company) and you approach the front desk. You ask the front desk where a certain employee is (querying the database to see if a user exists). The front desk (the database) checks their records for that name. They know all the employees who currently work for the company, so if you ask about an employee who **doesn't** work there, they immediately know that, that person does not exist. However, if you ask about a person that does exist, they have to computer where that person resides. That is akin to the logic that happens when asking the web app who does and doesn't exist. Looking at the responses from our Intruder attack we see one that stands out.
![Significantly larger response size.](./images/user.png)

We can see that the `joey` user has a larger response time than everyone else. This is because we asked the front desk if the user joey exists, and they confirmed and had to look up joey's information. 

> Typically you'll see a change in the response code or the response length. However, a team that looks after safety controls can often miss the overhead of looking up valid users. That overhead of querying valid users is what enables us (the attacker) to discern proper users.
