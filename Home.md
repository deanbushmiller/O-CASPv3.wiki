Welcome to the O-CASPv4 wiki!
## Contents
## Glossary
* https://learning.oreilly.com/library/view/comptia-advanced-security/9780137348947/gloss.xhtml
## Notecards
## Exam signup
## Class activities
### - Threats & Controls
### - Architecture
### - Engineering
### - Risk Assessment
### - Quiz
## Labs
### Lab setup
<br><b>Professionals have many choices:</b>
<br>Time, money, and convenience are inputs to your professional setup choices. You cannot skimp on software and hardware of the testing environment because it must be very close to the real environment. We do not practice on our clients without practicing in our personal lab. This set up below is based upon 20 years of experience. Variations on this setup cost more time than they are worth. Build your own, support your own. To be clear: there is no support or troubleshooting by your instructor.


<br>Software:

<br>GNS3, VMWARE, VRIL
<br>GNS3: Virtualizes networking equipment, operating systems, and containers.(appliances) If it can be installed virtually this tool supports installing it. You must learn how to use this environment in a quick and efficient manner to replicate the production environment you are testing. Additionally capturing packets on any segment is builtin. The best course to learn GNS3 is "Certified Associate Official Course (GNS3A)" $40 U.S.D. https://gns3.teachable.com/courses/

<br>VMWARE: There are other virtualization platforms; they do not translate or port as well as VMware. The workstation version will work for both Mac and Win environments. The professional version of VMware allows you to migrate VM's to and from the cloud more seamlessly. If you get into a situation where your local workstation does not have the horsepower for a large client test you can pull VMware images into an AWS account and use metal instances. (NOT GCE & Azure)
You can learn the workstation product on your own but when you start porting to vSphere or cloud you need a class (some are free): https://www.vmwarelearningplatform.com/HOL/catalogs/catalog/1212

<br>VRIL CISCO (GNS3 appliances): Inevitably you will encounter a route and switch environment and you will need to install Cisco virtual devices. Cisco sells a subscription that permits you to load true images into your testing environment for $199 per year. The old name for this was VIRL. https://learningnetworkstore.cisco.com/cisco-modeling-labs-personal/cisco-cml-personal

<br>Other Appliances: You must build up security appliances. GNS3 has 136 appliances in the marketplace that require you to identify and purchase your own license. Sometimes it is a matter of signing up for a trial other times vendors like Cisco require a contract. Even if you do not find a pre-built appliance you can still build your own. The only exception so far is if the appliance vendor required a physical dongle for licensing. https://gns3.com/marketplace/appliances

<br>The next step in this process it's to install the appliances and build up the virtual machines used for testing. Once you build up your library variations become a click and drag. Your base tool box for testing will be 80-200GB. Your library will grow to 20-100 setups with 5-10 snapshot variations. This could easily be 20TB of storage space and a working set of 1-2TB.

<br> Images & Appliances:
<br>Attacker: Kali
<br> Victims:
<br> Metasploitable 3 both Win & Lin (2-5 hours)
<br> Infrastructure:
<br> To build your own normal infrastructure do you need the following images:
<br> Windows: Clients: Win10 Win8 Servers: Win12, Win16
<br> Linux: Clients: Ubun14, Servers: RPM, Debian https://en.wikipedia.org/wiki/List_of_Linux_distributions
<br> Every service that you attack in your lab must be setup by you and be as unpatched as possible. Install everything like the real world enterprise environment. Look at administrator training from the vendor. Watch youtube and see what mistakes administrators make.

Hardware: Virtual or physical

1. Amazon Web Services metal machines: if you are constantly changing your desktop setup or have under performing assets that do NOT mirror the production environment that you are going to test then AWS is your tool (sorry NOT GCE & Azure). AWS requires that you set up an account and use a great deal of Amazon storage to host your images. The good news is when you're done with the physical infrastructure: you turn it off, delete the machines and charges stop accruing. The downside is you must learn a lot about Amazon Web Services.

2. MacBook Pro (INTEL / NOT M1) +2019 32-64 gigs of RAM, 1-2TB SSD (2023 Ebay price USD 1000-1500)  Storage: SSD external T5/T7 2TB ($160)- if it spins it is NOT for live machines. For drives the thunderbolt 3 connector a must. For long-term storage space 10-20 TB is the norm. You need 2 drives for fault tolerance and a third for back up. (refurbished drives are 1/2 the price)

Internet connection: big or biggest, & multiple
For testing purposes moving or building virtual images will be incredibly time-consuming. If you are on a tight deadline you must have a back up Internet connection.
* LAB Topics- Can you do?
<br>WAF
<br>Firewall
<br><br>Rules writing
<br>VLAN
<br>Netstat & Grep CMD
<br>Review of website certificates
<br>    https://kinsta.com/knowledgebase/err_ssl_version_or_cipher_mismatch/
<br>VMware- UEFI/BIOS configuration
<br>MDM software log review
<br>SIEM log review
<br>Stega as a DRM solution
<br>NIX vmstat procs reading headings review
<br>Review web server log
<br>Nmap
<br>Network traffic log review
<br>  Order of INR
<br>NIX configuration
<br>Review Email headers
<br>Directory Traversal and Command Injection attack - rain forrest puppy
<br>Review and prioritize patching report

* LAB thought process
<p><b><h2>For every lab that you do, answer the following questions:<h2></b>
<ul>
<li>What is the CASP+ focus / purpose?
</li><li>What is the Asset?
</li><li>What protocols are we using?
</li><li>How much time will this take to setup?
</li><li> how much data do I need to implement to make this real and meaningful?
</li><li>Why am I doing this?
</li><li>Is this an input or an output for another activity?
</li><li> List process an implementation steps.
</li><li>How am I documenting this process?
</li><li>Can I reproduce this in the future?
</li><li>Can I use this again for another client?
</li></ul> 
</p><p></p><p>
