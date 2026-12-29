# Authentication in Microsoft Azure's Entra ID <p align="center">
<img width="600" height="400" alt="image"
src="https://github.com/user-attachments/assets/14806b36-bc52-44a8-a825-615241d884e0" />
</p>
<h1>Authentication Methods for Users (Azure)</h1>
This tutorial outlines the process of assigning Authentication methods to user accounts in Entra
ID.<br />
<h2>Environments and Technologies Used</h2>
- Microsoft Azure Entra ID
<h2>Operating Systems Used </h2>
- Windows 11
<h2>Authentication Methods </h2>
<p>
<img width="955" height="375" alt="Screenshot 2026-06-25 114234" src="https://github.com/user-attachments/assets/3709836b-6b3e-4de1-ba27-f7bafa54ee89" 

</p>
<p>
Assigned phone number as Authentication method for user Chris Walker.
</p>
<br />
<p>
<img width="956" height="378" alt="Screenshot 2026-06-25 114403" src="https://github.com/user-attachments/assets/689d2dc1-3761-4bf8-b8fe-f9d067ad52c4" 

</p>
<p>
Assigned phone number as Authentication method for user John Doe.
</p>
<br />


---

## Security objective and validation plan

**Entra ID authentication methods.** The lab presents an IAM administrative workflow relevant to secure access and identity operations.

### Existing evidence

The original README describes: Phone authentication method assigned to two test users. The public rendered README contains 3 image element(s). Preserve original evidence after redaction; this addendum does not claim an additional verified result.

### Enhancement

Add permitted authentication method policy context and redact phone numbers.

### Proposed reproduction and validation

1. Obtain approval for an isolated lab and disposable test accounts.
2. Review permitted test methods, check registration and sign-in, then remove test data.
3. Capture pre-change and post-change state and correlate available audit events with the lab test.
4. Test an unapproved or unsupported case and record whether access is denied or routed for review.
5. Remove only temporary lab-created access/resources after approval; document cleanup.

| Control | Expected | Actual |
|---|---|---|
| Authorized test | Approved scope only | Not run |
| Negative test | Unapproved access not granted | Not run |
| Evidence | Relevant change and outcome traceable | Not run |
| Cleanup | Temporary lab access removed | Not run |

Keep screenshots free of personal identifiers, IPs, tenant IDs, phone numbers, credentials, authentication details and system secrets. Use least privilege. Record real outcomes, not illustrative expected results.
