# RPA-10-Email-Automation---send-email
# NAME:DIVYA M
# REGISTER NUMBER:212223040043

# AIM:
To create a UiPath workflow that sends an email using a Gmail account through SMTP or Outlook activities.

# ALGORITHM:
Step 1:
Setup Gmail for SMTP Access Enable 2-Step Verification on your Gmail account. Go to https://myaccount.google.com/apppasswords Generate an App Password (e.g., for "Mail on Windows Computer"). Copy and save the app password securely — you’ll use it in UiPath.

Step 2:
Create a New UiPath Process Open UiPath Studio and create a new process named GmailSenderBot.

Step 3:
Use Send SMTP Mail Message Drag the Send SMTP Mail Message activity (found in UiPath.Mail.SMTP.Activities). Fill in the properties: Property Value To "recipient@example.com" Subject "Test Email from UiPath" Body "Hello! This is a test email from UiPath automation." Port 587 Server "smtp.gmail.com" Email "your_email@gmail.com" Password Paste your Gmail App Password securely SecureConnection StartTls.

Step 4:
Run the Workflow Save and run the bot. The email will be sent to the recipient from your Gmail account.

# PROGRAM:

<img width="1919" height="1021" alt="image" src="https://github.com/user-attachments/assets/50367a55-8693-45f0-a5fb-3b04b3250c20" />


<img width="1916" height="952" alt="image" src="https://github.com/user-attachments/assets/0395262d-7b27-4d8b-bed8-cd1ec230dfc7" />


# OUTPUT:
<img width="1919" height="1009" alt="image" src="https://github.com/user-attachments/assets/aec11c83-60b3-48da-9f82-711794189267" />

# RESULT:
The UiPath workflow successfully sends an email from a Gmail account using SMTP configuration.
