# Quickstart

## Contents

* [ALT Linux quickstart](#alt-linux-quickstart)

* * *

## ALT Linux Quickstart

Add the repository and install the necessary packages (for p9):

```
apt-repo add 241549
apt-get update
apt-get install gpupdate oddjob-gpupdate
```

Then you have to start two services:

```
systemctl enable oddjobd.service
systemctl enable gpupdate.service
systemctl start oddjobd.service
systemctl start gpupdate.service
```

To enable policy update for user you have to run the following commands
from this user's account:
```
systemctl --user enable gpupdate-user.service
systemctl --user start gpupdate-user.service
```

When your machine is joined to Samba domain you just need to run
`gpupdate` command in order to update and apply policies.

