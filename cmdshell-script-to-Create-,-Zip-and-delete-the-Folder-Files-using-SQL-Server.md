Below is the cmdshell script example to Create , Zip and delete the Folder/Files. Details are as below -  
1. Create .csv files based on some condition in specific folder .Folder will be created on server where your SQL instance is hosted.
2. Zip the folder using windows  compressed folder.
3. Delete the base folder to clear up server space. 


Attachments Details
1. DB Configure.SQl : To Execute cmdshell script, we need to do some server configuration . This script will enable the 
                      setting required to execute above task 	(create ,zip and delete )
 
2. Create_CSV_Files.sql : This script is to create multiple .csv files based on category name. Comment is added where ever 
                          required. 
3. CompressFile Script : This is to zip the base folder using Microsoft compressed folder. 
4. Delete_Folder : Using this script we delete the base folder . 