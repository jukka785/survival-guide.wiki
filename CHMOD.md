# CHMOD

| Permission | File | Directory |
| ------------- | ------------- | ----- |
| Read | read a file | list files |
| Write | write a file | create/rename/delete a file |
| Execute | execute a script | execute/read/write file |

|  | User | Group | World |
| ------------- | ------------- | ----- | ------ |
| Read | 4 | 4 | 4 |
| Write | 2 | 2 | 2 |
| Execute | 1 | 1 | 1 |

`chmod 777 example.html` will set the file named example in the current directory to read write and execute for everyone

`chmod  755 *.cgi` will set all the files with the extension cgi in the current directory to read write and execute for the user read and execute for the group and world.

`chmod  777  directory` will set the permissions for all files and sub directories of the directory named directory to read, write and execute for everyone.

`-R` recursively will cause all files and directories within (underneath) the file/directory whose permissions are being changed to take those permissions

`stat directory` check permissions

### Summary

`chmod 644` to all files

`chmod 644` to all .htaccess files

`chmod 644` to all robots.txt files

`chmod 711` to all directories

`chmod 755` to all directories with directory listing (.htaccess Options +Indexes)

`chmod 755` to all directories that users can upload files to, (ex: /uploads/)