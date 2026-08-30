# Active Directory Group Policy: Home Lab

A Windows Server Active Directory lab focused on **Organizational Units, user and computer Group Policy, policy scope, and client-side troubleshooting**.

Built and troubleshot end to end using a Windows Server domain controller and a Windows 11 domain-joined client in Oracle VirtualBox.

---

## The Goal (and What Actually Happened)

The original goal was to understand how Group Policy works in practice rather than only knowing the definition.

I wanted to answer three questions:

1. How does Active Directory decide which users receive a policy?
2. How does it decide which computers receive a policy?
3. How can an administrator confirm whether a policy actually reached the client?

I created one policy that followed a user account and another that followed a workstation. Both policies eventually worked, but the computer policy initially failed because the domain controller and client clocks were badly out of sync.

Troubleshooting that failure became one of the most useful parts of the lab because it showed how Group Policy depends on DNS, domain authentication, and accurate time, not only the setting configured inside the GPO.

---

## How User and Computer Group Policy Differ

Active Directory stores user accounts and computer accounts as separate objects.

A **user policy** follows the user account. If that user signs into another domain workstation, the user policy can follow them.

A **computer policy** follows the computer account. It applies to the workstation regardless of which user signs in.

That is why I created separate sibling OUs rather than putting users inside the workstation OU:

* `GPO-Lab`

  * `Lab-Users`

    * Jordan Lee (`jlee`)
  * `Lab-Workstations`

    * `SUBARU`

One user may use several computers, and one computer may be used by several users. Keeping the objects separate allows administrators to manage each side independently.

When someone signs in, Windows combines the policies assigned to the user with the policies assigned to the computer.

---

## Tech Stack

| Component                            | Purpose                                                   |
| ------------------------------------ | --------------------------------------------------------- |
| **Oracle VirtualBox**                | Hosted the virtual lab machines                           |
| **Windows Server**                   | Domain controller                                         |
| **Active Directory Domain Services** | Managed domain users, computers, and OUs                  |
| **Group Policy Management**          | Created and linked the GPOs                               |
| **DNS**                              | Allowed the client to locate the domain controller        |
| **Windows 11**                       | Domain-joined client used for testing                     |
| **PowerShell**                       | Policy updates, time synchronization, and troubleshooting |

---

## Lab Environment

| Item                 | Configuration |
| -------------------- | ------------- |
| Domain               | `lab.local2`  |
| Domain controller    | `dc02`        |
| Domain controller IP | `10.0.2.3`    |
| Windows client       | `SUBARU`      |
| Test user            | Jordan Lee    |
| User logon           | `LAB\jlee`    |

Before changing the environment, I created **Before GPO Lab** snapshots of both virtual machines. After completing and validating the work, I created a second set named **GPO Lab Complete**.

This gave me a clean rollback point before the lab and a preserved working state afterward.

---

## Setup

### 1. Created the OU structure

I created a parent OU named `GPO-Lab` with two child OUs:

* `Lab-Users`
* `Lab-Workstations`

This kept the test objects separate from the rest of the domain and gave me precise locations where I could link policies.

### 2. Created a test domain user

Inside `Lab-Users`, I created:

* Name: Jordan Lee
* Username: `jlee`

This account was used to test user-side Group Policy without modifying the Administrator account.

### 3. Moved the workstation object

The Windows 11 computer object was named `SUBARU`.

I moved it from the default `Computers` container into `GPO-Lab > Lab-Workstations`.

This was necessary because a GPO linked to `Lab-Workstations` can only target computer objects located in that OU or one of its child OUs.

---

## User Policy: Restrict Control Panel

I created the following GPO and linked it to `Lab-Users`:

`GPO - User - Restrict Control Panel`

The configured setting was:

```text
User Configuration
└── Policies
    └── Administrative Templates
        └── Control Panel
            └── Prohibit access to Control Panel and PC settings
```

I enabled the policy and signed into the Windows 11 client as Jordan Lee.

### Testing

Clicking Settings caused it to close without opening. To get a clearer test, I used Run and entered:

```text
control
```

Windows displayed:

```text
This operation has been cancelled due to restrictions in effect on this computer.
Please contact your system administrator.
```

**Jordan Lee blocked from opening Control Panel:**

<img width="1009" height="801" alt="643190022-8e582449-23a1-4fb9-adcc-38147840e1a6" src="https://github.com/user-attachments/assets/119db906-f175-4168-8ba9-bc8f58944b81" />



I then signed out of Jordan’s account and signed back in as the domain Administrator. Running `control` opened Control Panel normally.

This proved the restriction was following Jordan’s user object in `Lab-Users`. It was not blocking every account on the workstation.

---

## Computer Policy: Pre-Login Notice

I created another GPO and linked it to `Lab-Workstations`:

`GPO - Computer - Logon Notice`

I configured two settings under:

```text
Computer Configuration
└── Policies
    └── Windows Settings
        └── Security Settings
            └── Local Policies
                └── Security Options
```

The settings were:

* `Interactive logon: Message title for users attempting to log on`
* `Interactive logon: Message text for users attempting to log on`

The configured notice was:

> **LAB.LOCAL2 Authorized Access**
>
> This workstation is restricted to authorized LAB.LOCAL2 users. Activity may be monitored.

Unlike the Control Panel restriction, this notice appears before a user signs in. That is because it follows the `SUBARU` computer object rather than an individual user account.

**Computer-side logon notice displayed before sign-in:**

<img width="1040" height="864" alt="317694b4-d630-4a76-9c4e-f428e1126242" src="https://github.com/user-attachments/assets/c6f53f44-43fa-400d-b6d6-97faa9f58e4f" />



---

## Troubleshooting Log

### Problem 1: Computer Policy failed to update

**Symptom:**
After creating the computer GPO, I ran:

```powershell
gpupdate /force
```

User Policy completed successfully, but Computer Policy failed.

The error stated that Windows could not determine whether new Group Policy settings should be enforced because the workstation clock was not synchronized with a domain controller.

**Initial Group Policy failure caused by the domain clock mismatch:**

<img width="1000" height="829" alt="7be60099-a968-4331-8a0a-6b8192e4996a" src="https://github.com/user-attachments/assets/281143d7-6e6d-4d89-a0f3-bf65e2a8297f" />


**Diagnosis:**
I did not already have clock synchronization at the top of my troubleshooting checklist. The error message provided the clue, so I compared the clocks directly.

The systems were showing completely different dates:

* Domain controller: July 9, 2026
* Windows 11 client: August 29, 2026

Windows domain authentication is time-sensitive. With the two machines separated by several weeks, the client could not reliably authenticate to the domain controller and retrieve the new computer policy.

**Fix:**
I corrected the date and time on `dc02` using PowerShell:

```powershell
Set-Date "08/29/2026 6:43 PM"
```

I then resynchronized the client:

```powershell
w32tm /resync /force
```

The resynchronization command completed successfully.

**Takeaway:**
The important skill was not instantly guessing that the clock was wrong. It was reading the error closely, identifying the service it pointed toward, and verifying the clue by comparing both machines.

---

### Problem 2: Authentication errors remained after correcting the clock

**Symptom:**
Immediately after synchronizing the time, another `gpupdate /force` attempt still failed.

The new messages said:

* Windows could not resolve the computer name.
* The client could not authenticate to Active Directory.
* An LDAP bind operation failed.

**Diagnosis:**
Those messages pointed toward domain communication, particularly DNS and authentication.

I checked the domain controller with:

```powershell
ipconfig
```

The domain controller was using `10.0.2.3`. Earlier client testing showed that the Windows 11 machine was already using `10.0.2.3` as its DNS server.

Because the client was already pointing to the domain controller for DNS, I did not randomly replace the network configuration.

The Windows 11 session had been established before the clock was repaired, so I restarted the client to create a fresh domain authentication session and allow Computer Policy to process during startup.

**Fix:**
I restarted the Windows 11 client:

```powershell
shutdown /r /t 0
```

During startup, the new authorized-access notice appeared before the login screen.

After correcting a typo in the notice title, I refreshed policy again:

```powershell
gpupdate /force
```

The final result was:

**Successful policy refresh after repairing domain synchronization and authentication:**

<img width="1048" height="845" alt="148ed01f-e033-46ab-8b32-eaa8c2aaa9e9" src="https://github.com/user-attachments/assets/6314b0a7-2e46-4052-a67d-7bc9142751bf" />


```text
Computer Policy update has completed successfully.
User Policy update has completed successfully.
```

**Takeaway:**
An error mentioning name resolution does not automatically mean the DNS address must be changed. I first verified the existing configuration, found that it was already correct, and then refreshed the authentication session after repairing the underlying clock problem.

---

## Final Validation

The completed lab produced the expected results:

* Jordan Lee could not open Settings or Control Panel.
* The domain Administrator could still open Control Panel.
* The restriction followed the user account rather than affecting the entire workstation.
* The pre-login security notice appeared on `SUBARU`.
* The notice applied regardless of which user planned to sign in.
* Computer Policy and User Policy both updated successfully.
* Completed snapshots preserved the final working environment.

---

## What I Learned

* **What an OU actually does.**
  An OU is an Active Directory management container used to organize objects and control where policies are linked.

* **Why users and computers belong in separate OUs.**
  A person and a workstation are different AD objects with different policies. Their relationship is not one-to-one.

* **The difference between user and computer policy.**
  User Configuration follows the user account, while Computer Configuration follows the workstation.

* **How to test policy scope.**
  Testing Jordan and Administrator separately proved that the Control Panel restriction was targeted correctly.

* **Why creating a GPO is only part of the job.**
  A policy may be configured correctly and still fail because the client cannot communicate or authenticate properly.

* **Why domain time matters.**
  Active Directory authentication relies on synchronized clocks. A large mismatch can interrupt policy processing even when the GPO itself is correct.

* **How DNS supports Active Directory.**
  Domain clients must use the domain controller’s DNS service to locate AD services correctly.

* **How troubleshooting instinct develops.**
  It comes from reading the actual error, connecting it to a dependency, testing that dependency, and remembering the pattern the next time it appears.

---

## Possible Next Steps

* Generate and interpret a detailed `gpresult` report.
* Use Group Policy Results or Resultant Set of Policy to investigate applied and denied GPOs.
* Configure security filtering so a policy applies only to members of a specific security group.
* Create a workstation security-baseline GPO.
* Simulate a help-desk ticket involving an incorrectly scoped or missing policy.
* Use PowerShell to create users, OUs, and groups automatically.
