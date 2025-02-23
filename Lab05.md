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

### 

# Important Notes
- 