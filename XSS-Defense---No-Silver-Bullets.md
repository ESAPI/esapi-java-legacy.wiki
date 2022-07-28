# DRAFT - Work in Progress - this is an opinion piece of Kevin Wall
Note: The opinions expressed herein are my own and may not reflect the rest of OWASP or other AppSec experts. -kevin wall

## Introduction
[Cross-Site Scripting (XSS)](https://owasp.org/www-community/attacks/xss/) defense is hard. That is one reason why it is so pervasive. Unfortunately, for those who have not done a deep dive into XSS vulnerabilities, it appears alarmingly simple to solve. But these naive "solutions" inevitably turn out to be either incomplete at best or completely wrong. This wiki page explores some of these naive approaches and examines why there is "[No Silver Bullet](https://www.cs.unc.edu/techreports/86-020.pdf)" as Frederick Brooks so aptly said (all the way back in 1986) for XSS defense.

I shall not discuss here how to defend against XSS on this wiki page. The section "[How to Avoid Cross-site scripting Vulnerabilities](https://owasp.org/www-community/attacks/xss/#how-to-avoid-cross-site-scripting-vulnerabilities)" on the aforementioned OWASP XSS page already provides some excellent resources. Take time to read them!

Instead, I am going to explore two common [anti-patterns]{https://en.wikipedia.org/wiki/Anti-pattern) that I've observed several times a year. I will start out with the less common and less egregious one.

## Content-Security-Policy (CSP) as an Anti-pattern
First, let me be clear, I am a strong proponent of CSP when it is used properly. What I am against is a blanket CSP policy for the entire enterprise. Generally this fails because of the following reasons:
* 

## Interceptors as an Anti-pattern