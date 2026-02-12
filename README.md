# Fake-Email Using GoPhish and Kali Linux
##Prerequisites
[]Kali Linux in a VM or in a dual boot setup
[]The Organization you want to spoof has no/ a weak DMARC policy ( Over 80% of organisations have a weak DMARC policy )
[]A working mail server ( We will use Google )


##Steps invloved
[*]Start Kali Linux
[*]Open up GoPhish
[*]Insert your credentials for GoPhish
[*]Select the email template you want to use
  [*]Customize it to better suit the target
[*]Create the sending profiles
  [*]For the sending profile password
    [*]Open up accounts.google.com
    [*]Search App Passwords
    [*]Enter the App name 
    [*]Then create a new passowrd 
    [*]Copy it and paste it to the password field 
    [*]Ensure the used email matches the one you used to generate the password
[*]Add the users you want to victimize
  [*]Their email address and their relevant information
[*]launch the campaign
