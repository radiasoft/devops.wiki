# How to Setup Gmail

Only certain users need Gmail POP3 setup.

### Gmail Settings

Click on the gear icon in the upper right hand corner of the gmail
inbox view, and select `Settings`:

![Go to Settings](i/gmail-settings.gif)

### Accounts and Import

Select the `Accounts and Import` tab on the Settings page:

![Accounts and Import](i/gmail-settings-tab.gif)

### Add a mail account

About the middle of the page, there will be a link called
`Add a mail account`. Click on that:

![Add a mail account](i/gmail-add-pop3.gif)

### Email address

Enter your bivio.biz email in the `Email address` input field in the gold popup window:

![Enter email](i/gmail-enter-pop3-email.gif)

Click on the `Next >>` button.

### Import emails from my other account (POP3)

Another gold popup will ask you to `Import emails from my other
account (POP3)`, just click `Next >>` buton:

![Import emails](i/gmail-pop3-import-next.gif)

Click on the `Next >>` button.

### Enter the email settings for xyz@bivio.biz

The last gold popup will tell you `Enter the mail settings`. You'll
need to enter your user bivio.biz Username and Password (given to
you). Also select Port `995` and `Always use a secure connection
(SSL)` and enter `mta.bivio.biz` for POP Server.

![POP3 Settings](i/gmail-pop3-settings.gif)

Do not check `Leave copy` or `Archive incoming`. You can label
messages if you like, but it's probably not necessary.

Click on the `Add Account` button. The gold popup will disappear.

### Check mail from other accounts

You will be in the main Gmail settings window at this point, and Gmail
will be `Checkin mail...`

![Checking mail...](i/gmail-pop3-checking.gif)

It may be stuck here. You shouldn't have any messages except for one
test message.

It will normally look like this:

![Last checked](i/gmail-pop3-last-checked.gif)

### Tell sysadmin mail is working

The sysadmin needs to convert your email address from going directly
to Gmail to bivio.biz. Once this is done, your mail will flow through
POP3.

### Delays checking mail

POP3 is polling protocol, which means that Gmail decides when to
pickup mail. With Gmail, you don't get to control the frequency. You
can only go back to `Accounts and Import` and click on the `Check mail
now` button (show above) and it will show:

![Check mail manually](i/gmail-pop3-checking-manually.gif)
