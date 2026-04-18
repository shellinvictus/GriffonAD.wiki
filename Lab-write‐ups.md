# Lab write-ups

## Initialization

    $ cd lab/json

First, create the owned file with `TRACY`'s password:

    $ cat owned
    Tracy:password:Spring2025


## General analysis

Take a look first on `TRACY`'s rights. We can see that she is in the group `MARKETING` and she inherits the right GenericAll on `WEBSITE$`.

    griffon *.json --select tracy

<img width="240" alt="tracy" src="https://github.com/user-attachments/assets/a61ba07f-ca97-4828-a8a2-341f32f8852c" />

By visualizing the ACL graph (`griffon *.json --graph`), we can see that the computer `WEBSITE$` is not very interesting.

<img width="500" alt="graph" src="https://github.com/user-attachments/assets/193dce3d-fe2d-4822-bb4c-5b8bee8ee258" />

It's also possible to view user descriptions (`griffon *.json --desc`). Sometimes we can find interesting things, ... but there is nothing here. We need another entrypoint!

Let's go deeper in the analysis. If we list groups, we have two high value groups: `SYS` and `MAINTENERS`. They are both in yellow so it means there is a path to domain admin if are in one of these groups. Moreover `SYS` has a GenericWrite on a GPO. Actually Griffon doesn't propagate ACLs from GPOs (TODO), so we don't know here if we modify the GPO we will find a path to DA.

    griffon *.json --groups [--members]

<img width="709" alt="sys" src="https://github.com/user-attachments/assets/2cd8a829-7e5d-465c-9677-4fac00d2e94c" />
<img width="241" alt="mainteners" src="https://github.com/user-attachments/assets/d1a003fe-548c-4542-9f47-a3f291a64eec" />

If we list OUs, we can see that the GPO is applied on the OU `SERVERS`. There 3 computers: `PROD$`, `DATABASE$` and `PREPROD$`. They are all in yellow too.

    griffon *.json --ous --members

<img width="607" alt="ou" src="https://github.com/user-attachments/assets/cba85a12-5d27-4690-a1bd-584147a2122c" />

Now re-list users. `PREPROD$` has a contrained delegation with protocol transition (flag `T`) to `DATABASE$` and can also read the password of the service user `SVC$`. It means that with `PREPROD$` we have two possible scenarios. `PROD$` is practically the same as `PREPROD$`. The difference is that `PROD$` doesn't have the flag `T` so this is a constrained delegation without protocol transition (this delegation is bit more complicated to exploit). Finally, `DATABASE$` has only an unconstrained delegation. The keyword `many` is set by Griffon to tell that the user can impersonate everyone.

    griffon *.json

<img width="780" alt="preprod" src="https://github.com/user-attachments/assets/f2fcbf22-d3b9-49b4-8e98-5811bba89398" />

<img width="767" alt="prod" src="https://github.com/user-attachments/assets/51542fd9-243e-48e2-9923-969b817acf75" />

<img width="265" alt="database" src="https://github.com/user-attachments/assets/0306f9a5-df56-4092-ad46-74e0bf270b19" />

If we look again on user's rights, we can see that two users have an interesting flag: `AGENT` is kerberoastable (`K`) and `PREPROD_USER` has the flag PASSWORD_NOTREQUIRED (`!R`). The last flag means that the user can set his password to <empty> but this is not always the case. We have then two possible entrypoints.

<img width="715" alt="agent" src="https://github.com/user-attachments/assets/7a1d70ec-da12-4033-bf93-2ad0241ee60f" />
<img width="256" alt="preprod_user" src="https://github.com/user-attachments/assets/2de7c0d9-989f-4cd4-9661-169a233d505e" />

## Exploitation

There are many possibilities in this lab. We will exploit only tree paths that cover all the rights excepted the ReadGMSAPassword. In this lab our entrypoints are `AGENT` and `PREPROD_USER`. We can use the option `--fromv` (from vulnerables) to achieve this. In other labs we could have used `--fromo` (from owned users set in the file) or `--from <USER>` (test a path from a user)

    griffon *.json --fromv --da

You can generate automatically the commands to exploit the path:

    griffon *.json --fromv --da --script <NUMBER>


## Scenario 1: blank password

We will exploit this path:

<img width="500" alt="1" src="https://github.com/user-attachments/assets/3bc30f08-67d6-4858-9bc6-413d4c65a15c" />

<img width="985" alt="path_blank" src="https://github.com/user-attachments/assets/c77de883-fa74-4d28-9708-05d3dd4b163b" />

- we need to check if `PREPROD_USER` has its password empty
- perform an RBCD on `PREPROD$` by adding a new computer. Other scenarios are possibles, take a look into config.ml: you can comment the line you don't want.
- constrained delegation with protocol transition from `PREPROD$`
- unconstrained delegation from `DATABASE$`
- dcsync


## Scenario 2: kerberoasting and RBCD

We will exploit this path:

<img width="500" alt="2" src="https://github.com/user-attachments/assets/807c2f5b-4246-46d1-9289-da629833376d" />

<img width="985" alt="path_kerb_svc" src="https://github.com/user-attachments/assets/cfc85acc-8f3c-41d4-bb16-7bb3ce49bfd5" />

- kerberoast `AGENT` and crack the TGS to retrieve its password
- add `AGENT` in the group `MAINTENERS`
- change the password of `SVC$` (more scenarios in config.ml)
- perform an RBCD on `PROD$`. It's not necessary to add a computer here because we already have a user with a SPN, it's less intrusive.
- constrained delegation without propagate transition from `PROD$` (you may not be able to execute this line if your DC >= 2022 [TODO])
- unconstrained delegation from `DATABASE$`
- dcsync


## Scenario 3: kerberoasting and GPO

We will exploit this path:

<img width="500" alt="3" src="https://github.com/user-attachments/assets/db6c570c-437f-4c6a-a3fe-cd6e23230253" />

<img width="985" alt="path_gpo" src="https://github.com/user-attachments/assets/eb713a66-ccba-4db4-8948-1f4a582ff3d1" />

- kerberoast `AGENT` and crack the TGS to retrieve its password
- modify the GPO and choose the scenario the shortest scenario with GPOAddLocalAdmin
- unconstrained delegation from `DATABASE$`
- dcsync