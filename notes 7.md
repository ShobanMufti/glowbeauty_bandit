Level 7
--------------------------------------
the password is stored for the user bandit7 is somewhere on the server and has all of the following properties; owned by user bandit7, owned by group bandit6, 33 bytes in size

login as user bandit6

then run find command using different parameters (find / -user bandit7 -group bandit6 -size 33c)

along with find command type 2>/dev/null to remove unnecessary output and only displays the real file which contains password

then use cat command to show password
