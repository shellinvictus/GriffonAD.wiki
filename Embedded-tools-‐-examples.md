LDAP tools
===

getbyname.py
---

Read all attributes of the targeted object (excepted ACLs).

```
./tools/getbyname.py CORP.LOCAL/TRACY:Spring2025@10.0.0.2 -t KELLY
```

attr.py
---

Generic script to modify one LDAP attribute. Binary values like Security Descriptor are supported.

```bash
# Note: for memberOf you can use the script addmember.py
# and for servicePrincipalName you can use addspn.py

# read the attribute memberOf of KELLY
./tools/attr.py CORP.LOCAL/TRACY:Spring2025@10.0.0.2 -t KELLY -key memberOf

# add a group
./tools/attr.py CORP.LOCAL/TRACY:Spring2025@10.0.0.2 -t KELLY -key memberOf -add 'CN=Domain Admins,CN=Users,DC=CORP,DC=LOCAL'

# remove a group
./tools/attr.py CORP.LOCAL/TRACY:Spring2025@10.0.0.2 -t KELLY -key memberOf -rm 'CN=Domain Admins,CN=Users,DC=CORP,DC=LOCAL'

# rewrite all
./tools/attr.py CORP.LOCAL/TRACY:Spring2025@10.0.0.2 -t KELLY -key memberOf -w 'CN=Domain Admins,CN=Users,DC=CORP,DC=LOCAL'

# clear all
./tools/attr.py CORP.LOCAL/TRACY:Spring2025@10.0.0.2 -t KELLY -key memberOf -flush
```

addmember.py
---

Manage the attribute memberOf.

```bash
# read members
./tools/addmember.py CORP.LOCAL/TRACY:Spring2025@10.0.0.2 -t KELLY

# add a group
./tools/addmember.py CORP.LOCAL/TRACY:Spring2025@10.0.0.2 -t KELLY -add 'CN=Domain Admins,CN=Users,DC=CORP,DC=LOCAL'

# remove a group
./tools/addmember.py CORP.LOCAL/TRACY:Spring2025@10.0.0.2 -t KELLY -rm 'CN=Domain Admins,CN=Users,DC=CORP,DC=LOCAL'

# clear all
./tools/addmember.py CORP.LOCAL/TRACY:Spring2025@10.0.0.2 -t KELLY -flush
```

addspn.py
---

Manage the attribute `servicePrincipalName`. Same parameters as addmember.py

logonscript.py
---

Manage the attribute `msTSInitialProgram`. Same parameters as addmember.py

addGMSAReader.py
---

Add a password readder of GMSA.

```bash
# add the SID as a readder
./tools/addGMSAReader.py CORP.LOCAL/TRACY:Spring2025@10.0.0.2 -t 'SVC$' -sid S-1-5-21-1179969194-395012754-1003812570-1126
```

readgmsa.py
---

Script from gMSADumper.py: simplified and login parameters uniformization

```
# Read all passwords which TRACY can read
./tools/readgmsa.py CORP.LOCAL/TRACY:Spring2025@10.0.0.2
```

toggleNP.py
---

Enable or disable the donotpreauth flag

```bash
# Enable if disabled, disable if enabled
tools/toggleNP.py CORP.LOCAL/TRACY:Spring2025@10.0.0.2 -t KELLY
```

toggleDisable.py
---

Enable or disable a user (flag ACCOUNTDISABLE in userAccountControl)

```bash
# Enable if disabled, disable if enabled
tools/toggleDisable.py CORP.LOCAL/TRACY:Spring2025@10.0.0.2 -t KELLY
```

Misc
===

aesKrbKeyGen.py
---

Generate the AES key (login parameter uniformization like impacket)

```bash
./aesKrbKeyGen.py CORP.LOCAL/TRACY:Spring2025
```

GPO scripts
===

gpttmpl.py
---

Generate a GptTmpl.inf with correct encoding.

```bash
# Add 2 SIDs to the Domain Admins group
./tools/gpttmpl.py -m S-1-5-21-1179969194-395012754-1003812570-1126,S-1-5-21-1179969194-395012754-1003812570-1124 S-1-5-21-1179969194-395012754-1003812570-512

[Unicode]
Unicode=yes
[Version]
signature="$CHICAGO$"
Revision=1
[Group Membership]
*S-1-5-21-1179969194-395012754-1003812570-512__Memberof =
*S-1-5-21-1179969194-395012754-1003812570-512__Members = *S-1-5-21-1179969194-395012754-1003812570-1126,*S-1-5-21-1179969194-395012754-1003812570-1124
```

readpol.py
---

Read/create a Registry.pol.

```bash
# Read the .pol file and export it to pol.json
./tools/readpol.py --save pol.json Registry.pol

# Re-create the .pol from pol.json
./tools/readpol.py --save Registry2.pol pol.json
```

scriptsini.py
---

Generate a scripts.ini with correct encoding.

```
./tools/scriptsini.py --tag Logon calc.exe
./tools/scriptsini.py --tag Startup calc.exe
```

xmltask.py
--

Generate an xml for a schedule task (mimic a real xml with exact spaces and indentations).

```bash
# Create an immediate task
./tools/xmltask.py \
    --taskname "My super task" \
    --author 'CORP.LOCAL\Administrator' \
    --run-as-system \
    --logontype S4U \
    --runlevel h \
    --cmd 'C:\Windows\System32\cmd.exe' \    # full path required
    --version 1.1 \
    --start-at immediate

./tools/xmltask.py --help
usage: xmltask.py [-h] [--taskname TASKNAME] [--description DESCRIPTION] [--author AUTHOR]
                  [--run-as-system] [--run-as-user] [--no-run-on-battery] [--hidden]
                  [--logontype {InteractiveToken,S4U}] [--runlevel {h,l}] [--cmd CMD]
                  [--args ARGS] [--version {1.1,1.2,1.3}] [--start-at START_AT]
                  [--filter NAME] [--filter-sid SID]

options:
  -h, --help            show this help message and exit
  --taskname TASKNAME
  --description DESCRIPTION
  --author AUTHOR       By default the domain is NOT the fqdn
  --run-as-system
  --run-as-user
  --no-run-on-battery
  --hidden              default is false
  --logontype {InteractiveToken,S4U}
                        InteractiveToken = Run only when user is logged on (default)
                        S4U = Run whether user is logged or not
  --runlevel {h,l}      h = HighestAvailable
                        l = LeastPrivilege (default)
  --cmd CMD             Example: 'C:\Windows\System32\cmd.exe'
  --args ARGS           Example: '/c "cmd1 & cmd2 & cmd3"'
                        To add an admin you can intead modify the GptTmpl.inf to add a user in the administrator group.
  --version {1.1,1.2,1.3}
                        1.3: Windows 7 / Windows Server 2008R2
                        1.2: Windows Vista or Windows Server 2008 (default)
                        1.1: Windows Server 2003 or Windows XP or Windows 2000
  --start-at START_AT   Example: "2025-01-25T13:18:52" (time is UTC)
                        You can also set "--start-at immediate" for an immediate task
  --filter NAME         Execute the task only for the target (a user or a computer), add the $ at the end if it's a computer
  --filter-sid SID      Required only if filter is a user
```
