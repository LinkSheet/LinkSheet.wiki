# Xiaomi/MIUI


Xiaomi ships a heavily modified version of Android called MIUI, which [implements non-standard restrictions](https://dontkillmyapp.com/xiaomi) of apps that may also affect LinkSheet. More specifically, various actions available from LinkSheet's bottom sheet (e.g. "Share link") may not work "out of the box".  

To disable these restrictions, LinkSheet has to be granted the "Open new windows in background" permission, which is available from the Settings app. 

LinkSheet will display an alert on Xiaomi devices, should the permission not be granted, and prompt the user to grant the permission.