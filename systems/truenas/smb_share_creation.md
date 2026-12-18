How to set up Truenas Scale SMB Share properly:
1. Create DataSet:
    
    Set ShareType as SMB but do not create smb share yet
    
2. Create Group:
    
    Only name it & check samba authentication, then save
    
3. Create User:
    1. Fill both name and pass fields at top
    2. Turn off ‘Create New Primary Group’ switch
    3. In ‘Auxiliary Groups’ add the group you created
    4. In ‘Primary Group’ set to nogroup
    5. In ‘Shell’ set to nologin
    6. Only permit Samba Authentication
4. Set Permissions:
    1. Go the datasets permissions widget, ensuring it prints that its in NFS or SMB mode and not Unix mode and if so go into the permissions widget
    2. Delete both builtin groups
    3. Click ‘Add Item’
    4. Set ‘who’ to ‘Group’
    5. Add the group you created
    6. Modify advanced sharing type IF NECESSARY
    7. Click ‘Save Access Control List’
5. Create Share from DataSet
    1. Create the share with all defaults