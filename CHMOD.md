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

------------

```
drwxr-xr-x    4 matt  staff      136 Jun 23  2010 Documents

drwxr-xr-x  143 matt  staff     4862 Dec 30  2009 Desktop

-rw-r--r--    1 matt  staff        4 Feb  7 11:16 README.txt
```

The very first character in the permissions column tells you what kind of file it is. A `-` means it's a regular file. A `d` means it's a directory.

The next nine characters come in three classes of three characters each. The three classes are owner permissions, group permissions and world permissions.

Inside a permission class, `r` means that class can read the file; `w` means that class can write the file; `x` means that class can execute the file.

If a file is a directory, `x` grants the permission to access inside the directory, while `r` grants permission to list its contents.

-------------

### Memes

`chmod 644` to all files

`chmod 644` to all .htaccess files

`chmod 644` to all robots.txt files

`chmod 711` to all directories

`chmod 755` to all directories with directory listing (.htaccess Options +Indexes)

`chmod 755` to all directories that users can upload files to, (ex: /uploads/)