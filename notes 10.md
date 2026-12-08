The password for the user bandit10 is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters.

login as user bandit9

type ls command to show the file

run command strings data.txt | grep "="

strings data.txt scans the file data, txt and print out character sequences

and grep "=" to filter for key-value pairs

copy the clean text passwords
