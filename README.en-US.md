

# Toutiao Batch Publishing Management System

## Features

### Core Functional Modules

- **Toutiao Account Management**: Manage multiple Toutiao accounts, view statistical data such as revenue and read counts, and support batch operations
- **Content Management**: View and manage content across all accounts, with support for filtering and batch operations
- **Asset Publishing**: Manage creative assets, support batch multi-threaded publishing across multiple accounts and articles, and use an intelligent allocation algorithm based on account and article tags
- **Task Management**: Manage publishing tasks, view progress, results, and other task information
- **Software Settings**: Theme settings, log settings, and software information
- **Runtime Logs**: View system operation logs

### System Features

- **🎨 Theme Switching**: Supports light/dark theme switching to adapt to different usage environments
- **⚙️ System Settings**: Comprehensive settings page with automatic saving of theme preferences
- **📊 Data Statistics**: Real-time display of key metrics such as revenue and read counts
- **🔧 Batch Operations**: Supports batch management features such as multi-select, select all, and invert selection

### Toutiao Account Management

##### Interface
<img width="1616" height="898" alt="image" src="https://github.com/user-attachments/assets/a5410e1a-d5e9-4471-92ed-16fd91b36b9d" />

##### Add Account

Automatically launches the browser to open the Toutiao login page. After logging in, the account is automatically imported.

<img width="1884" height="887" alt="image" src="https://github.com/user-attachments/assets/7d29e003-a428-4e1c-9f77-9afe572f703b" />


##### Set Tags

Double-click the account tag column to set type tags for the corresponding account, facilitating intelligent allocation of assets with matching tags.

<img width="1613" height="895" alt="image" src="https://github.com/user-attachments/assets/7b256039-687b-4561-b516-66051dca9a74" />


##### View Account

Right-click on an account to open its Toutiao backend in the browser without requiring a separate login.

<img width="1606" height="891" alt="image" src="https://github.com/user-attachments/assets/30004f00-ab51-4b07-af60-53b2e1c5f44e" />


##### Credit Score

Double-click the credit score to view the account's status information and details of any violating articles.

<img width="1613" height="893" alt="image" src="https://github.com/user-attachments/assets/883792cf-a618-4eae-9e8f-2cbefe8a4966" />


### Content Management

##### Interface

<img width="1616" height="898" alt="image" src="https://github.com/user-attachments/assets/39febbd8-5248-47c8-9371-742de9189f0c" />


##### View Violations

Double-click on the violation status to view detailed information about the content violation.

<img width="1614" height="894" alt="image" src="https://github.com/user-attachments/assets/1bfe429e-2edc-461f-9f4d-0a46648b6a98" />


### Asset Publishing

Note: The asset publishing feature depends on the selected accounts from the Toutiao Account Management page. You must select accounts on the management page before entering the asset publishing page.

##### Import Assets

Click to select a folder to import all docx files from that directory as assets pending publication.

<img width="1616" height="898" alt="image" src="https://github.com/user-attachments/assets/e5a57c56-a144-4460-a21c-8b861a6e6669" />


##### Equal Allocation

If "Enable tag-matched publishing" is unchecked, articles will be distributed equally based on the number of articles and selected accounts.

<img width="387" height="218" alt="image" src="https://github.com/user-attachments/assets/213b9b1c-f301-45bf-a8f5-d04c7cddcc34" />


##### Smart Allocation

Check "Enable tag-matched publishing" and click Start Allocation to perform intelligent distribution based on tags.

<img width="1614" height="895" alt="image" src="https://github.com/user-attachments/assets/1ed8714c-2124-48fc-8bba-416a35af79ae" />


##### Manual Allocation

After smart or equal allocation, you can manually select which account each article should be published to, allowing for flexible adjustments.

<img width="779" height="364" alt="image" src="https://github.com/user-attachments/assets/739341d0-45cb-4b7d-b18c-00520877b758" />


##### Publishing Configuration

Publishing Type: Choose between Article or Micro-post

<img width="514" height="92" alt="image" src="https://github.com/user-attachments/assets/0488ead2-8100-477d-b2cd-a381a8cb3b34" />


Modify the basic settings in the publishing configuration to limit the maximum number of publications per account and the number of publishing threads.

<img width="477" height="79" alt="image" src="https://github.com/user-attachments/assets/6bb88843-2f75-4fd8-a1f7-880a4af9d1fe" />


Modify the content settings in the publishing configuration to set specific parameters for article publication.

<img width="477" height="175" alt="image" src="https://github.com/user-attachments/assets/97655d44-ad6f-46ee-9088-0bc913af7ae2" />



##### Start Publishing

Click Start Publishing to proceed with the specific publishing confirmation.

<img width="1614" height="897" alt="image" src="https://github.com/user-attachments/assets/5f573163-753f-4088-96d1-9c13c17d7fac" />


After clicking Confirm, a task is created and you are redirected to the Task Management page. The task starts immediately, launching the browser to automatically publish according to the configured settings.

<img width="580" height="272" alt="image" src="https://github.com/user-attachments/assets/66b4c75f-819c-45b9-8aea-f0e996348c18" />


### Task Management

##### Interface

<img width="1616" height="898" alt="image" src="https://github.com/user-attachments/assets/ed4c29dc-fa43-4a41-bac7-1827e9ce52aa" />


Select a task to view its details.

<img width="1373" height="320" alt="image" src="https://github.com/user-attachments/assets/fe67fb3a-5402-49fd-8239-90d643a8c3c8" />



### Software Settings

<img width="1616" height="898" alt="image" src="https://github.com/user-attachments/assets/f1fdc7f1-954d-4916-ab82-b2b349063a1d" />


### Runtime Logs

<img width="1616" height="898" alt="image" src="https://github.com/user-attachments/assets/460c7780-1458-4e42-8fc4-7e5667c5755a" />



### WeChat Group

You can join the WeChat group for discussions on software usage and other information.

<img width="1110" height="1491" alt="image" src="https://github.com/user-attachments/assets/23169c87-02a2-4359-b609-26fa44048d35" />
