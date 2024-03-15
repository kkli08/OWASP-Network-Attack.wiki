## XSS
### What is XSS?
Cross-Site Scripting (also commonly known as XSS) is a vulnerability/flaw that combines …​ # the allowance of HTML/script tags as input that are …​ # rendered into a browser without encoding or sanitization.

### Reflected cross site scripting attacks
Reflected XSS attacks, also known as non-persistent attacks, occur when a [malicious script is reflected off of a ](https://www.imperva.com/learn/application-security/malware-detection-and-removal/)[web application](https://www.imperva.com/learn/application-security/web-application-and-api-protection-waap/) to the victim’s browser.

The script is activated through a link, which sends a request to a website with a [vulnerability](https://www.imperva.com/learn/application-security/vulnerability-management/) that enables execution of malicious scripts. The vulnerability is typically a result of incoming requests not being sufficiently sanitized, which allows for the manipulation of a web application’s functions and the activation of malicious scripts.

To distribute the malicious link, a perpetrator typically embeds it into an email or third party website (e.g., in a comment section or in social media). The link is embedded inside an anchor text that provokes the user to click on it, which initiates the XSS request to an exploited website, reflecting the attack back to the user.

![image](https://github.com/kkli08/OWASP-Network-Attack/assets/77185597/b947a4b1-9161-453b-b782-6a9e88abb651)

Unlike a stored attack, where the perpetrator must locate a website that allows for permanent injection of malicious scripts, reflected attacks only require that the malicious script be embedded into a link. That being said, in order for the attack to be successful, the user needs to click on the [infected](https://www.imperva.com/learn/application-security/trojans/) link.

As such, there are a number of key differences between reflected and stored XSS attacks, including:

    Reflected attacks are more common.
    Reflected attacks do not have the same reach as stored XSS attacks.
    Reflected attacks can be avoided by vigilant users.

With a reflected XSS, the perpetrator plays a “numbers game” by sending the malicious link to as many users as possible, thereby improving his odds of successfully executing the attack.

### Reference
[Cycubix Docs -- Cross-Site Scripting (XSS)](https://docs.cycubix.com/application-security-series/web-application-security-essentials/solutions/a7-cross-site-scripting-xss)

[Reflected xss attack](https://www.imperva.com/learn/application-security/reflected-xss-attacks/)

## CSRF
Cross-site request forgery (CSRF) is a vulnerability that allows unauthorized commands from a user to the web site
* Attacker tricks user into visiting a website that contains a link to a site that the user may have visited previously.
* If the user’s browser contains a valid authentication cookie, the attacker issues an authenticated request on behalf of the user.
* Has the same origin policy been violated.


## SQL Injection

### Creating Backdoor & DB worm using SQL injection
The backdoor that we configure will change the values of some sensitive data in the database each time an Insert operation takes place. So, each time a new book is added to the database our backdoor will set its price to 0, so that people can buy books without paying for them. This would probably get detected reasonably fast in the real world.


So we have something called a trigger in a database; this basically means – 'When something that I want to have happen happens, pull the trigger and do something else'. This is really too vague. So let's take a more sensible example. Let's say you're a cop. The moment you see your serial killer, you pull the trigger and a bullet is released. Right? So mapping that back - there is an INSERT(killer) the database trigger(gun trigger) is fired and the action that you have configured(bullet) takes place.


### Reference
[SQL-Invoked Routines](http://hsqldb.org/doc/2.0/guide/sqlroutines-chapt.html)

[sqlinjection.net](http://www.sqlinjection.net/)

[backdoor using sql injection](https://resources.infosecinstitute.com/topics/hacking/backdoor-sql-injection/)


## Network interception attacks 

Network interception attacks work by intercepting network traffic and stealing valuable information or interfering with the transmission in some way.

Malicious actors can use hardware or software tools to capture and inspect data in transit. This is referred to as packet sniffing. In addition to seeing information that they are not entitled to, malicious actors can also intercept network traffic and alter it. These attacks can cause damage to an organization’s network by inserting malicious code modifications or altering the message and interrupting network operations. For example, an attacker can intercept a bank transfer and change the account receiving the funds to one that the attacker controls.

Later in this course you will learn more about malicious packet sniffing, and other types of network interception attacks: on-path attacks and replay attacks.

## Backdoor attacks

A backdoor attack is another type of attack you will need to be aware of as a security analyst. An organization may have a lot of security measures in place, including cameras, biometric scans and access codes to keep employees from entering and exiting without being seen. However, an employee might work around the security measures by finding a backdoor to the building that is not as heavily monitored, allowing them to sneak out for the afternoon without being seen. 

In cybersecurity, backdoors are weaknesses intentionally left by programmers or system and network administrators that bypass normal access control mechanisms. Backdoors are intended to help programmers conduct troubleshooting or administrative tasks. However, backdoors can also be installed by attackers after they’ve compromised an organization to ensure they have persistent access.

Once the hacker has entered an insecure network through a backdoor, they can cause extensive damage: installing malware, performing a denial of service (DoS) attack, stealing private information or changing other security settings that leaves the system vulnerable to other attacks. A DoS attack is an attack that targets a network or server and floods it with network traffic.