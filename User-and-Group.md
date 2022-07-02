# Add a new user
`$ adduser user_name`

`$ cat /etc/passwd | grep vmail`
***
`vmail:x:105:106:vmail:/var/mail/domains:/sbin/nologin`
***

# Add a new group
`$ addgroup -g 5000 vmail`

# Modify existing user named vmail
`$ apk add shadow`
`$ usermod -g 5000 -u 5000 vmail`

`$ cat /etc/passwd | grep vmail`
***
`vmail:x:5000:5000:vmail:/var/mail/domains:/sbin/nologin`
***