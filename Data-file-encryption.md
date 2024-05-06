Reading
[Applying The CIA Triad To Your Enterprise File Transfer](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)

[What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)

1. You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
SOP talking about the CIA

2. Explain how hashing verifies data integrity using non-technical terms.
To achieve data integrity in your file transfers, you can use [hash functions](https://www.jscape.com/blog/understanding-hashing) and [digital signatures](https://www.jscape.com/blog/what-is-a-digital-signature), security elements that are readily available in secure file transfer protocols like FTPS, HTTPS, SFTP, and WebDAVs. These solutions will enable file transfer recipients to determine if the files they receive have been tampered along the way.
https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet
3. How is hashing and encryption different?
While hashes can help you confirm a file wasn't tampered with, there's still one avenue of attack here. An attacker could gain control of a Linux distribution's website and modify the hashes that appear on it, or an attacker could perform a man-in-the-middle attack and modify the web page in transit if you were accessing the website via HTTP instead of [encrypted HTTPS](https://www.howtogeek.com/181767/htg-explains-what-is-https-and-why-should-i-care/).

That's why modern Linux distributions often provide more than hashes listed on web pages. They cryptographically sign these hashes to help protect against attackers that might attempt to modify the hashes. You'll want to verify the cryptographic signature to ensure the hash file was actually signed by the Linux distribution if you want to be absolutely sure the hash and file weren't tampered with.
https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/#some-hashes-are-cryptographically-signed-for-even-more-security