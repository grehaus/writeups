---
source: webverse
title: MooKoo
difficulty: easy
tags: Server Side Template Injection
summary: The simple webapp lists a few farm animals for sale. The attacker is able to identify the product is reflected back to them, setting the stage for attacks such as server side template injection. SSTI allows the attacker to execute commands on the system, which leads to further compromise.
target: https://dashboard.webverselabs-pro.com/events/mookoo
platform: https://webverselabs-pro.com/
---
! The Hartwells built MooKoo a website to rehome their animals before the gates close for good. It was thrown together quickly, the way a small farm shop tends to be, and it shows once you start poking at the corners. 

## [01] Mapping and Finding Search Queries are Reflected 

Once we load the challenge, we can see there isn't too much to the website.
![Landing page.](./images/landing.png)

Almost all the links point back to the `/#herd` anchor.
![Family farm stock.](./images/herd.png)

When we click on any one of the animals, we are able to see the search query for a specific product.
```uri
https://15696d45-6940-mookoo-bbdfb.events.webverselabs-pro.com/product?product=bessie
```

This is the perfect canidate for attacks such as **SQL Injection (SQLI)** and even **Server Side Template Injection (SSTI)**. We can test this by entering something we can assume does not exist to be queryed. For example, when we enter `/product?product=nothingtoseehere` we get the following response:

![Testing for injection vulnerabilities.](./images/test.png)

We can see that our input is reflected back to us. Let's capure this request and send it to Burp's Repeater function so we can test this with ease.

## [02] Finding the SSTI Vulnerability

My first instinct was to check for a sql injection, but with the input being echoed back, we can try other injeciton attacks. There are many templates that are used, so instead of shotgunning payload after payload, we can take a more structured approach. One of the easiest test is to see if the site responds to something like `index.php`. We can see it does not, so we can assume the backend is not using php, therefore, we don't need to try php payloads. We can also try the classic `${{7*7}}` and it's variations `( ${7*7}, #{7*7}, etc )` and see we get nothing as well. Those are a few major hints. We can try more obscure payloads, but for now let's stick to keeping it simple first. Eventually, we get a user id back.

![Finding the proper payload and retrieving the user id.](./images/id.png)

We have found the backend is using Ruby with the ERB template. We can now modify the request to search for the flag. Checking for obvious paths first such as `/flag.txt` hands us the loot.

![Finding the flag.](./images/flag.png)

> Please note the payload must be url encoded so it does not break the request.
