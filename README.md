# Certificate Authority Management

A CompTIA Security+ course lab (3.10, Manage Certificates) completed in a simulated Windows environment. I connected to the CorpCA certification authority, unrevoked a certificate that was on hold, issued two smart card requests, denied a web server request, and revoked a lost smart card certificate with the Key Compromise reason code.

## Summary

Acting as the IT administrator for a growing corporate network, I was asked to complete daily certificate management tasks on CorpCA, the certification authority, which runs as a guest server on CorpServer2. The network uses smart cards to control access to sensitive computers, and the approval process required me to review pending requests by hand.

On CorpServer2 I opened Hyper-V Manager, connected to the CorpCA virtual machine, and in Server Manager opened Tools, then Certification Authority. The CA is named CorpCA-CA. In Revoked Certificates, CorpDev3 (request 10) was listed with the Certificate Hold reason, so I unrevoked it. It then reappeared in Issued Certificates. In Pending Requests I issued request 7 (tsutton) and request 9 (mmallory), both smart card requests, and denied request 8, the pending web server certificate request for CorpSrv12. In Issued Certificates I revoked the bchan.CorpNet.com certificate (request 5) and set the reason code to Key Compromise. After that, Revoked Certificates listed only bchan.

## My Role

I completed this hands-on in CompTIA's lab on November 26, 2026. I managed certificates on the CorpCA-CA certification authority: issuing and denying pending requests, unrevoking a certificate that had been placed on hold, and revoking a smart card certificate after the user's card was reported lost. CorpServer2, CorpCA, CorpCA-CA, and the CorpNet.com names in this write-up are part of the course lab, not a real workplace or my own network. The write-up is my own.

## Evidence

### Hyper-V Manager on CorpServer2

On the CorpServer2 desktop I opened Server Manager, then opened Hyper-V Manager so I could reach the CorpCA guest server. CORPSERVER2 is listed under Hyper-V Manager in the left pane.

![Hyper-V Manager open on the CorpServer2 desktop, with CORPSERVER2 in the left pane](screenshots/01-hyper-v-manager-corpserver2.png)

### Connect to the CorpCA virtual machine

I selected CORPSERVER2 and opened the Virtual Machines list. CorpCA was in the Running state, with 1024 MB of assigned memory. I right-clicked CorpCA and chose Connect.

![Hyper-V Manager Virtual Machines list with CorpCA selected and the Connect menu open](screenshots/02-corpca-connect.png)

### CorpCA Server Manager

The Virtual Machine Connection window opened to the CorpCA desktop, with Server Manager already on the Dashboard. The left pane includes AD CS. I used the Tools menu at the top right to open Certification Authority.

![CorpCA Server Manager Dashboard, with the Tools menu in the title bar](screenshots/03-corpca-server-manager.png)

### Certification Authority console

The Certification Authority console (certsrv) opened, connected to Certification Authority (Local). The CA is named CorpCA-CA.

![Certification Authority console showing the CorpCA-CA certification authority](screenshots/04-certification-authority-console.png)

### CorpDev3 revoked with Certificate Hold

I expanded CorpCA-CA and clicked Revoked Certificates. The only row was request 10, requester CorpDev3, with a revocation reason of Certificate Hold. The revocation date and effective revocation date were 4/14/2014 10:58 AM. Certificate Hold is a temporary reason, which is why this certificate could be unrevoked.

![Revoked Certificates list showing request 10, CorpDev3, with the Certificate Hold reason](screenshots/05-corpdev3-certificate-hold.png)

### Unrevoke CorpDev3

I right-clicked request 10 and chose All Tasks, then Unrevoke Certificate.

![Revoked Certificates context menu with All Tasks, Unrevoke Certificate selected on CorpDev3](screenshots/06-unrevoke-corpdev3-menu.png)

### Issue tsutton's smart card request

I clicked Pending Requests. Three requests were waiting: 7, 8, and 9, all submitted at 11/26/2026 12:05 PM with a disposition of Taken Under Submission. The Requester Name column was too narrow to show the full names. The lab required me to approve the smart card requests from tsutton and mmallory, which were request 7 and request 9. I right-clicked request 7 and chose All Tasks, then Issue.

![Pending Requests list with All Tasks, Issue selected on request 7](screenshots/07-issue-tsutton.png)

### Issue mmallory's smart card request

Request 7 was gone from the pending list after it was issued. I right-clicked request 9 and chose All Tasks, then Issue.

![Pending Requests list with All Tasks, Issue selected on request 9](screenshots/08-issue-mmallory.png)

### Deny the CorpSrv12 web server request

Only request 8 remained in Pending Requests. The lab identified this as the pending web server certificate request for CorpSrv12. I right-clicked request 8 and chose All Tasks, then Deny.

![Pending Requests list with All Tasks, Deny selected on request 8](screenshots/09-deny-corpsrv12.png)

### Revoke the bchan certificate

I clicked Issued Certificates. Request 10, CorpDev3, was back on this list with the DomainController template and a certificate effective date of 11/26/2026 1:54 AM, which confirmed the unrevoke. Requests 7 and 9 were also listed, as tsutton and mmallory. I selected request 5, bchan, a SmartCardUser certificate with an effective date of 11/26/2026 5:58 AM, then right-clicked it and chose All Tasks, then Revoke Certificate.

![Issued Certificates list with All Tasks, Revoke Certificate selected on request 5, bchan](screenshots/10-revoke-bchan-menu.png)

### Key Compromise reason code

The Certificate Revocation dialog asked me to confirm and to specify a reason, date, and time. I set the reason code to Key Compromise, left the date and time at 11/26/2026 1:11 PM, and clicked Yes. The lab required this reason because bchan lost his smart card, so the private key could no longer be trusted.

![Certificate Revocation dialog with the reason code set to Key Compromise and the date and time 11/26/2026 1:11 PM](screenshots/11-revoke-key-compromise.png)

### Final revoked list

Revoked Certificates then listed only request 5, bchan.CorpNet.com, with a revocation date and effective revocation date of 11/26/2026 1:11 PM, matching the time in the Certificate Revocation dialog. The certificate template column starts with Smart, consistent with the SmartCardUser template shown for bchan in Issued Certificates. CorpDev3 was no longer on the revoked list.

![Revoked Certificates list showing only request 5, bchan.CorpNet.com, revoked at 11/26/2026 1:11 PM](screenshots/12-revoked-final.png)

## Skills Demonstrated

- Connecting to a guest certification authority VM from Hyper-V Manager
- Opening the Certification Authority console for a Windows CA
- Reviewing pending certificate requests and issuing or denying them
- Issuing smart card certificate requests that require manual approval
- Denying a pending web server certificate request
- Unrevoking a certificate that was revoked with the Certificate Hold reason
- Revoking a smart card certificate and setting the Key Compromise reason code

## Key Concepts

- A certification authority (CA) issues and manages digital certificates used for authentication and other cryptographic purposes, including smart card logon and web server TLS.
- When policy requires an administrator to review requests, those requests stay in Pending Requests until they are issued or denied.
- Revoking a certificate invalidates it before its expiration date. The CA publishes revoked certificates on a certificate revocation list (CRL) so clients can reject them.
- Certificate Hold is a temporary revocation reason and is the only reason that can be undone. Unrevoke Certificate returns the certificate to Issued Certificates.
- Key Compromise is a permanent revocation reason. It is used when the private key may no longer be trusted, for example after a smart card is lost. That revocation cannot be undone, and the certificate remains on the CRL.

## Tools Used

- Hyper-V Manager
- Server Manager
- Certification Authority console (certsrv)
- CorpServer2 and CorpCA lab virtual machines

## Disclaimer

This is a CompTIA Security+ course lab in a simulated environment. CorpServer2, CorpCA, CorpCA-CA, and the CorpNet.com user and computer names are part of the training lab. The screenshots and write-up document my own work in that lab; they do not represent a real production network or employer.
