Reading
[Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)

1. Explain how a cross-site scripting attack works in non-technical terms.

magine a website you visit is like a restaurant menu. The menu shows dishes (website content) you can order (interact with). But, imagine a sneaky customer (attacker) has managed to scribble hidden messages (malicious code) onto the menus (website) without the restaurant owner (website owner) noticing. When you (the user) visit the website and read the menu (content), your browser unknowingly executes the hidden messages (code) along with the regular menu items. This is how a Cross-Site Scripting (XSS) attack works.

2.What are the three types of XSS attacks?
Reflected XSS: Triggered by clicking a malicious link or form input.
Stored XSS: Injected into the website and displayed to everyone.
DOM-based XSS: Manipulates website content on the fly using JavaScript.

3. If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
Steal your info: The attacker's code can steal your login session (like a stolen receipt) or redirect you to a fake website (phishing).
Disrupt the website or spread malware.

4. What are some security controls that can be implemented to prevent XSS attacks?
Website owners: They need to be extra careful about how they handle your menu orders (user input). Special tools can help ensure your orders are treated safely and can't be used to write hidden messages (inject malicious code).
You (the user): Be cautious about clicking links or entering information on websites you don't trust. If a restaurant menu seems suspicious (website looks strange), don't order from there (interact with it). You can also install browser extensions that help protect against hidden messages on menus (XSS attacks).
