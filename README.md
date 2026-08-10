# TP-Link XZ005-G6 — Root CLI Access

This guide explains how to obtain access to the internal root CLI of the TP-Link XZ005-G6 through Telnet.

## 1. Create the Superadmin Account

The superadmin account must be created before setting the password for the regular user.

1. Perform a factory reset by holding the rear `RESET` button for a few seconds.

2. Open:

   http://192.168.1.1/superadmin

3. Set and confirm the superadmin password.

4. Then open:

   http://192.168.1.1

5. Set the password for the regular user.

   If you are still logged in as superadmin, log out first.

Web interfaces:

Regular user:
http://192.168.1.1

Superadmin:
http://192.168.1.1/superadmin

## 2. Connect via Telnet

Connect to the device using Telnet.

Make sure the CLI prompt looks like this:

```text
TP-Link(conf)#
```

## 3. Enable the Internal CLI

Run the following commands in order:

```text
sys nF0fadtl3r4=
```

Then:

```text
sys nnZz/j6atazxbzEWWQqMSimzarz17oy6v3Z/+/ARcSGIgYKaRBBHwlEFqRtXWRcxeW84jm32eXUxBfUm6lHy/mFJDjs9X799R7hxVSKxO9w=
```

After running both commands, disconnect from the current Telnet session.

## 4. Connect to Port 2323

Start a new Telnet session, this time using port `2323`:

```text
telnet 192.168.1.1 2323
```

You should now have direct access to the device's internal CLI.

From there, commands and utilities such as the following can be explored:

```text
omcicli
flash
```

and other commands available in the firmware.

## Notes

This procedure currently does not persist after a reboot.

After restarting the XZ005-G6, the internal CLI access may need to be enabled again.

Even without persistence, this access is useful for troubleshooting OMCI, VLAN, provisioning, and connectivity issues.
