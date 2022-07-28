# DRAFT - Work in Progress - this is an opinion piece of Kevin Wall
Note: The opinions expressed herein are my own and may not reflect the rest of OWASP or other AppSec experts. -kevin wall

## Introduction
[Cross-Site Scripting (XSS)](https://owasp.org/www-community/attacks/xss/) defense is hard. That is one reason why it is so pervasive. Unfortunately, for those who have not done a deep dive into XSS vulnerabilities, it appears alarmingly simple to solve. But these naive "solutions" inevitably turn out to be either incomplete at best or completely wrong. This wiki page explores some of these naive approaches and examines why there is "[No Silver Bullet](https://www.cs.unc.edu/techreports/86-020.pdf)" as Frederick Brooks so aptly said (all the way back in 1986) for XSS defense.

I shall not discuss here how to defend against XSS on this wiki page. The section "[How to Avoid Cross-site scripting Vulnerabilities](https://owasp.org/www-community/attacks/xss/#how-to-avoid-cross-site-scripting-vulnerabilities)" on the aforementioned OWASP XSS page already provides some excellent resources. Take time to read them!

Instead, I am going to explore two common [anti-patterns]{https://en.wikipedia.org/wiki/Anti-pattern) that I've observed several times a year. I will start out with the less common and less egregious one.

## Content-Security-Policy (CSP) as an Anti-pattern
First, let me be clear, I am a strong proponent of CSP when it is used properly. What I am against is a blanket CSP policy for the entire enterprise. Generally this fails because of the following reasons:
* There is an assumption that all the customer browsers support all the CSP constructs that your blanket CSP policy is using and generally this is done without testing the `User-Agent` request header to see if the customer browser supports it. Because, let's face it, most businesses don't want to turn away customers because they are using an outdated browser that doesn't support some CSP Level 2 or Level 3 constructs. (Almost all support CSP Level 1 unless you are worried about Grandpa pulling out his old Windows 98 laptop and using some ancient version of Internet Explorer to access you site.)
* Mandatory universal enterprise-wide CSP response headers are inevitably going to break some web applications, especially legacy ones. This causes the business to push-back against AppSec guidelines and inevitably results in AppSec issuing waivers and/or security exceptions until the application code can be patched up. But these security exceptions allow cracks in your XSS armor, and even if the cracks are temporary they still can impact your business.

What works, and works well, is when CSP request headers are customized for each web application and reviewed by your AppSec team for effectiveness. What works even better though is when CSP is used as a defense-in-depth mechanism along with appropriate contextual output encoding.

## Interceptors as an Anti-pattern