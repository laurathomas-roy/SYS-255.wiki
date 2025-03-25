# Server Core & Remote Admin Tools Lab

## Configurations thus far

Domain: laura.local (laura.thomas-roy-adm)

ad02-laura
- 10.0.5.6/24

dhcp02-laura
- 10.0.5.33/24

wks02-laura
- auto-assigned IP config via DHCP

fw02-laura
- 10.0.5.2/24

fs01-laura
- 10.0.5.8/24
- admin name: Administrator

# Important Terms
* **

> definitions taken from the internet, not my words!!!!
# Important Commands
* **sconfig**: pulls up server configuration window


# Lab Procedure

I started this lab by booting up the file server VM. I am greeted by this interface:

![image](https://github.com/user-attachments/assets/122ee6ab-48cf-4b78-ab34-1f57a18c2ece)

I sign in, creating an Administrator password.

![image](https://github.com/user-attachments/assets/b0012ada-f574-4531-937e-5b3be0ec02b7)

Once signed in, I can use the `sconfig` command to access the Server Configuration window. In here, I:
- Select **Option 1** to change my domain to laura.local
- Select **Option 2** to change the computer name to fs01-laura
- Select **Option 8** to change the network settings as such: 

![image](https://github.com/user-attachments/assets/6955a977-35e2-4957-87d2-2832bd9b426c)

![image](https://github.com/user-attachments/assets/d4393571-9ef2-457e-b6de-d0b55e408478)

>As well as this, I change the preferred DNS server to 10.0.5.6.

Now, I can login as the domain admin, as the domain should be joined. 

![image](https://github.com/user-attachments/assets/082f3087-ccf4-44bc-ae4e-e0913698be01)

Switching over to ad01-laura, I want to navigate to the Add Roles and Features Wizard and install **File Server Resource Manager Tools**.

> Active Directory > Server Manager > Manage > Add Roles and Features

![image](https://github.com/user-attachments/assets/9df8b8c2-0cc5-4610-bb73-ac402592fe5c)

![image](https://github.com/user-attachments/assets/1bb9c8e9-79db-4e87-a9ab-c7e9e0cd4f50)

By right-clicking on All Servers > Add servers, I can find fs01 and select it. It should appear under my all servers. 

![image](https://github.com/user-attachments/assets/2962d06e-a556-4c6d-b770-8b4db587a366)

![image](https://github.com/user-attachments/assets/7a39083c-b64b-4cbf-ac6d-e646242acf38)

![image](https://github.com/user-attachments/assets/bfbf9e73-9954-4e80-ad09-33aa494f04eb)

### Creating SYS-255 OU

Now, I want to navigate to **Active Directory Users and Computers** to create a new OU called "SYS-255" with three sub-OUs: Computers, Users, and Groups. This is so I can create a share on the File Server with Authorized Users and Groups!

![image](https://github.com/user-attachments/assets/b7d23697-9249-4fd2-9d86-f78d7a67e2f8)

![image](https://github.com/user-attachments/assets/0288a493-21bd-4ffd-9c98-05ad4df5560a)

I added Bob and Alice to the Users OU:

![image](https://github.com/user-attachments/assets/d3ae0545-1bfd-4cbf-9a3c-02f2878e8adb)

I added the Sales-Users group to the Groups OU:

![image](https://github.com/user-attachments/assets/0eb037ac-f0ce-4838-9852-0b1a698bf129)

Lastly, I added Alice to the Sales-Users group:

![image](https://github.com/user-attachments/assets/903b9672-3be8-438d-ada1-4ef44c342c68)

### Adding RSAT

![image](https://github.com/user-attachments/assets/a6c4da55-ee62-4fe1-b89b-46720835697e)

![image](https://github.com/user-attachments/assets/852f7f9e-5449-46bd-b1bf-fe3d0f87b727)

![image](https://github.com/user-attachments/assets/11890877-a2bb-47e0-8884-0f1de730e560)

![image](https://github.com/user-attachments/assets/2d8edb30-efed-49ce-880a-cd39b8964a51)

![image](https://github.com/user-attachments/assets/7cd8ed75-e72a-4a1e-8b50-eb03b454c5b4)

![image](https://github.com/user-attachments/assets/6a26f863-5ef3-4d11-9c2c-07c18b37c1d5)

![image](https://github.com/user-attachments/assets/04bf1814-e1da-43ec-bbcd-df5c3a655b85)

![image](https://github.com/user-attachments/assets/e7ee46fc-2a9d-4db1-a3ec-ff768f5753d3)

![image](https://github.com/user-attachments/assets/3dc6aefc-4069-44a4-afd5-aafff07f92dc)

![image](https://github.com/user-attachments/assets/535aac5a-4d9e-47cf-b1ea-1e764a2df651)

![image](https://github.com/user-attachments/assets/2b33a5bb-5d7e-4f75-a314-59f7c33260dc)

![image](https://github.com/user-attachments/assets/8750ad95-4725-447a-b649-a3cde2c8b252)

![image](https://github.com/user-attachments/assets/097283d8-efc4-4a23-8dff-a1316de223d4)

![image](https://github.com/user-attachments/assets/d157eac7-cc37-4b4b-a750-7b246fb9fb43)

![image](https://github.com/user-attachments/assets/3c1f1cf2-a485-4940-875c-4c1b99a634d5)

![image](https://github.com/user-attachments/assets/a62bb207-eeb2-4d86-a5f5-02d02cca2b79)

![image](https://github.com/user-attachments/assets/a29c7e21-662d-4cd0-9ca4-b509abd1b78f)

![image](https://github.com/user-attachments/assets/61baf7a8-6d55-439f-b231-2583c31551f7)

![image](https://github.com/user-attachments/assets/f6785440-ec2b-49ef-b03b-5f4b1b8f4c33)

![image](https://github.com/user-attachments/assets/f7b72ae2-b6ab-4ef8-9990-8917aab57bea)

![image](https://github.com/user-attachments/assets/b9aa4798-5cd9-4068-9abe-f7335900fb55)




**This concludes my work for this lab!**

