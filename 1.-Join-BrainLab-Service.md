# Join Brainlab Service

- [Join Brainlab Service](#join-brainlab-service)
  - [Eligibility](#eligibility)
  - [Get a credential](#get-a-credential)
  - [The first thing to do once the credential is received](#the-first-thing-to-do-once-the-credential-is-received)


## Eligibility

If you are a member of AIT Brainlab, you are eligible.

## Get a credential

Please contact the system admin for a credential.

## The first thing to do once the credential is received

You should SSH to `Cairo` (Read [SSH to servers](#ssh-to-servers)). By login to `Cairo`, the system creates your `home` directory. Then, you should create your `/work` and `/.ssh` now.

```sh
mkdir ~/work
mkdir ~/.ssh
chmod 700 ~/.ssh
```

(If you miss this step, these folders will be created by `root` during container creation. Thus, these folders will be owned by `root` not you.)

While you are here, you should reset your password too.

```sh
passwd
```