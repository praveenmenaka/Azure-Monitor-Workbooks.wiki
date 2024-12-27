The below are my Azure Monitor Workbook Creations

Gallery Teamplates can be found here - [https://github.com/praveenmenaka/Azure-Monitor-Workbooks](https://github.com/praveenmenaka/Azure-Monitor-Workbooks)

# 1.AMA Health check 

The image below is a workbook created for Tracking the AMA extension across subscriptions
[Workbook link](https://github.com/praveenmenaka/Azure-Monitor-Workbooks/blob/main/Azure%20Monitor%20Healthcheck)

![image](https://github.com/user-attachments/assets/d5ec1e71-c147-4ec3-b33f-4da77b3d4cc6)



# 2. IP Details for Servers
[Workbook link](https://github.com/praveenmenaka/Azure-Monitor-Workbooks/blob/main/IP%20config%20details)
![image](https://github.com/user-attachments/assets/d12b2af8-a729-47af-a12d-cda4d61227dc)



# 3.Metrics Search
The below workbook is created as the user wants to just search for the Server(just copy paste and enter) to view the Metrics like CPU, Mem below
### Instead of going through metrics Explorer and Selecting multiple Servers one by one, you can have the list from Excel / notepad
[Workbook link](https://github.com/praveenmenaka/Azure-Monitor-Workbooks/blob/main/Metrics%20Search)


![image](https://github.com/user-attachments/assets/b6927d77-a90c-465f-9fb8-a2ee8cd8b171)

# 4. Self Server Dashboard
[Workbook Link](https://github.com/praveenmenaka/Azure-Monitor-Workbooks/blob/main/Self%20Serve%20Dashboard)
There was an ask to prepare a Workbook for Platform team to view their Systems Performance based on the ServerType(App, DB, TWS, etc) and SID(SAP System)
TAGs are used to classify VMs accordingly and the dropdowns are used to select the VMs dynamically

![image](https://github.com/user-attachments/assets/90083e0d-6520-4613-aa0f-40fc2263187a)

# 5. Service Health
[Workbook Link](https://github.com/praveenmenaka/Azure-Monitor-Workbooks/blob/main/Service%20Health)
![image](https://github.com/user-attachments/assets/289e4754-67e1-47ba-823c-5f1bad3f2089)

# 6. Snapshot
Snapshot for OS disks are been taken automatically using Azure Automation and retained for 3 days and deleted automatically- but to keep track of the count and summary of this, the below workbook has been created
[Workbook link](https://github.com/praveenmenaka/Azure-Monitor-Workbooks/blob/main/Snapshot)
![image](https://github.com/user-attachments/assets/d8fc4c3e-6125-4a48-a1ea-ea3672ad403b)

# 7. Tag Compliance
There are few mandatory tags that needs to be available for VMs and ResourceGroups, to track the compliant status, below workbook is created
[Workbook link](https://github.com/praveenmenaka/Azure-Monitor-Workbooks/blob/main/TAG%20Compliance)
![image](https://github.com/user-attachments/assets/8ebeecf9-160a-459c-80dd-ea8346a4ff23)

# 8.VM uptime
There is no proper mechanism in Azure to see VM availability exactly
But when we use KQL we can keep track of the VM's heartbeat ( In some cases the VM will go into hung mode, where it shows Server is up and running in console, but at the OS level, this seems to be down) the dates are updated dynamically everyday and data is available for Last 30 days

[Workbook link](https://github.com/praveenmenaka/Azure-Monitor-Workbooks/blob/main/VM%20Uptime)
![image](https://github.com/user-attachments/assets/92dffa02-44d1-4d45-97b8-c15b47392c0d)

