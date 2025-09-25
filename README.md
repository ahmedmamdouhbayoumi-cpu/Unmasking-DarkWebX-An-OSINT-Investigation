# Unmasking-DarkWebX-An-OSINT-Investigation
This project utilizes Open Source Intelligence (OSINT) to investigate and document the digital footprint of the cybercriminal known as DarkWebX. The goal is to collect intelligence from publicly available sources, analyze their online presence, and compile a professional investigation report.



The investigation covered the following key areas:

Social media profiles 

Email addresses 

Credential exposure 

IP addresses 

Methodology
The investigation was conducted in a structured manner, starting with automated searches and then moving to manual inspection to uncover deeper intelligence.


Initial Discovery: The investigation began by using the Sherlock tool, which successfully identified the alias "DarkWebX" on 31 different social media platforms and websites.


Email Discovery: Initial automated attempts to find emails failed. This required a shift to diligent manual inspection of forum posts, GitHub commit metadata, and darknet market registrations.



IP Tracing: Several IP addresses associated with the target were identified by leveraging Google Dorking, providing concrete data points from leaked logs and forum posts.


Vulnerability Assessment: The Have I Been Pwned tool was used to check for data breaches and credential exposure linked to the discovered email addresses.


Key Findings and Indicators of Compromise (IOCs)
Identified Social Media Accounts
The investigation successfully identified the following public social media accounts linked to the "DarkWebX" alias:


GitHub: github.com/DarkWebx 


Instagram: instagram.com/DarkWehx 


YouTube: youtube.com/@DarkWebX 

Discovered Associated Email Addresses
Several key email addresses were successfully uncovered through manual inspection:


darkwebx@protonmail.com: This was identified as the primary contact, frequently appearing in Hack Forums signature blocks.


d.webx@darkmail.cc: Found in GitHub commit metadata, indicating its use for development-related activities.


xdarkweb@tutanota.com: Registered to a now-deleted DarkNetMarket account.


darkwebx.hf@guerrillamail.bi: Identified as a temporary email for disposable communications.

Credential Exposure
The primary email, 

darkwebx@protonmail.com, was found to be compromised in multiple data breaches, including LinkedIn (2012), Adobe (2013), and Dropbox (2014). Hints like "Shadow#2012" and "Proton!x9" suggest a pattern of password reuse, which significantly increases the risk of account compromise across various services.


Traced IP Addresses
The following IP addresses were linked to DarkWebX:

45.67.89.23: This was a source IP found in an Apache log from ghostbin.com. Its geolocation is Frankfurt, Germany, and it is linked to "bulletproof hosting".


185.243.112.76: This was disclosed by the target on Pastebin as a VPS for testing. Its geolocation is Riga, Latvia, and it is associated with phishing activities.



192.168.1.105: This is an internal local network IP, not publicly accessible.
