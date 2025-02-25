# ADDS and Group Policy Lab

In this lab, we explored Organizational Units (OUs) and created them in our domain. We also set up various group policies that accomplished various tasks, such as removing the recycling bin from the desktop and removing who last logged on from the login screen. We applied these settings to different groups and computers in our new OU.

> definitions taken from the internet, not my words!!!!

# Important Terms
* **Organizational Unit**: way to organize objects in a directory or digital certificate
* **Group Policy**: Microsoft Windows feature that manages user and computer settings. It can be used to configure operating systems, applications, and user settings.
* **Default Domain Policy**: set of settings that apply to all users and computers in a domain. It's created automatically by Windows Server when a server is promoted to a domain controller
* **Group Policy Object (GPO)**: collection of settings that define how a group of computers or users should behave. GPOs are used to manage Windows operating systems and applications

# Important Commands
* **gpresult /r**: retrieves the summary of policies applied to your computer and user account
* **gpupdate /force**: initiates a forced Group Policy update, applying all policies without waiting for the next scheduled refresh
* **gpresult /scope computer /r**: displays a summary of the policies applied to a computer

# Lab Procedure

First, I opened up the Active Directory Users and Computers by pressing the Tools tab in Server Manager:

![tools tab](https://github.com/user-attachments/assets/27b692ad-3df6-49b4-9018-c75f9e75115e)

From here, I create an OU called "SYS255" and create children OUs: Accounts, Computers, and Groups.

![create OU](https://github.com/user-attachments/assets/75262ed6-b04c-40da-94a0-e0e5ff226a89)

![made OUs](https://github.com/user-attachments/assets/9fbe1bd4-4dc5-4ebe-9a19-b266890c0ff7)

Now that these are created, I made users in the SYS255\Accounts OU: Alice, Bob, and 

![new users](https://github.com/user-attachments/assets/17ee5dbb-37b6-4bcc-b1d8-b334345f980d)

Next, I dragged WKS01-laura from the laura.local\Computers folder into the SYS255\Computers OU. Doing this allows me to treat the SYS255 OU Computers differently from others.

Within the SYS255\Groups OU, I added a global security group called *custom-desktop* with Alice/Bob as members:

![create custom-desktop](https://github.com/user-attachments/assets/658c5df4-c98b-4676-bb38-e2508ad5881b)

![custom-desktop members](https://github.com/user-attachments/assets/19ea53be-92fd-4e57-97b4-f9c5e751ad48)

The next step is to create a group policy that defines dome User level settings:

![group policy management](https://github.com/user-attachments/assets/9d96eb2f-88fc-49d1-ba43-ffa5b0c5b834)

![gpm2](https://github.com/user-attachments/assets/d6e3e5c3-686e-41cc-9271-37c86e294d9c)

> the group policy window does not show the contents of an OU like accounts and computers, but allows you to apply policy to them

To create a new GPO, I select SYS255 OU and create one called sys255-desktop. To edit, I right click on the object and select Edit.

> this SYS255-desktop Group Policy should only apply to those users in this OU who are members of the custom-desktop security group!

1. Add the custom-desktop group to the security filter

![step1](https://github.com/user-attachments/assets/3196b5d0-c03d-46ef-96b7-64382d4fd9c1)

2. Remove Authenticated Users from the Security Filter

![step2](https://github.com/user-attachments/assets/53d79832-ba1a-4f04-a4a0-f80565be771f)

3. Add Domain Computers

4. Delegation tab -> Advanced (Uncheck Apply Group Policy, Select Deny)

![step4](https://github.com/user-attachments/assets/041bf0f0-ba94-4913-83a5-e96077284a53)

Now that I defined who the group belongs to, I can change what the policy does by right-clicking and editing.

>  COMPUTER settings are applied when workstations turn on, where USER settings apply after users login!

I am going to make this policy remove the Recycling Bin from the Desktop. I go to User Configuration, find Remove Recycle Bin, and click Edit Policy Setting from the group policy editor.

![remove recycling bin](https://github.com/user-attachments/assets/2b54b69b-6785-4b4c-ab48-0589428884ff)

I then enable this to remove the Recycle Bin icon. Click apply to confirm changes.

![enabled policy](https://github.com/user-attachments/assets/b1b1b488-fe96-497f-8117-87ebc20bb12c)

To see if my policy worked, I logged in as alice and ran gpresult /r. I both did not have the recycling bin on my Desktop, and the policy was properly added.

![deliverable1](https://github.com/user-attachments/assets/611c6ed9-1d47-4ecc-9cc0-edaa146f7a21)

I created another GPO within SYS255\Computers OU called DisableLastLogin. The point of this GPO is to remove the ability to see the previously logged-in users. The Security Filter on the policy will be applied to Domain Computers. I edited the policy so the "Do not display last user name" is enabled.

![disable policy](https://github.com/user-attachments/assets/b1913dcc-a8a2-4145-9a09-9ddbe932227f)

Once enabled, I went to an elevated command prompt and typed `gpupdate /force` and `gpresult /scope computer /r`.

![deliverable2](https://github.com/user-attachments/assets/104d7158-4f62-41ce-b34a-69c4a3dab75c)

From this, I could check if the policy was properly enforced by logging out:

![deliverable3](https://github.com/user-attachments/assets/748bd9e0-417f-4556-80c9-ca521176e205)

**This concludes my work for this lab!**

## Midterm Preparation

Create a detailed plan of how to prepare for next week’s assessment. This plan should include a Current Network Diagram (example tool: https://app.diagrams.net) containing at least devices, hostnames, IPs, services, and “cabling”.