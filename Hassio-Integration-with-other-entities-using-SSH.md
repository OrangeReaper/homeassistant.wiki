cf: [Home Assistant Wake on Lan](https://www.home-assistant.io/components/wake_on_lan/)

Prerequisites: [SSH add on](https://github.com/home-assistant/hassio-addons/tree/master/ssh)

# Setup SSH
from hassio (terminal) switch to the config directory, Generate a passphraseless SSH key and push it to entity (eg 192.168.1.185).

`$ cd /config  `<br>
`$ mkdir .ssh`<br>
`$ ssh-keygen -t rsa -b 2048`<br>

Response:

`Generating public/private rsa key pair.`
`Enter file in which to save the key (/root/.ssh/id_rsa): `
`Enter passphrase (empty for no passphrase): `
`Enter same passphrase again: `
`Your identification has been saved in /root/.ssh/id_rsa.`
`Your public key has been saved in /root/.ssh/id_rsa.pub.`
`The key fingerprint is:`
`==== CUT ====`

Next copy the files to _/config/.ssh_

`$ cp /root/.ssh/* .ssh/`

This is what we end up with:

`$ ls .ssh`
`authorized_keys  id_rsa           id_rsa.pub       known_hosts8`

Next Copy your keys to the target server(s); ie for device at 192.168.1.185:

$ ssh-copy-id root@192.168.1.185
root@192.168.1.185.local's password: 

This basically makes your server trust any ssh connection able to authenticate using this key!

_You may need to change the user from root depending on your application; in my case I want root access._

Now try logging into the machine, with ssh like this (eg)

_ssh root@192.168.1.185_

If everything worked then you should get an ssh connection to 192.168.1.185

In this case, as we are connecting as root we can issue any command we like from home assistant like this (eg):

## Shell Command

`shell_command:`
  `turn_off_defiant: 'ssh -o UserKnownHostsFile=/config/.ssh/knownhosts -o StrictHostKeyChecking=no -i /config/.ssh/id_rsa root@192.168.1.185 sudo shutdown -Ph now'`

## Switch

`switch:`
  `- platform: wake_on_lan`
    `name: defiant_wol`
    `mac_address: "AA:BB:CC:DD:EE:FF"`
    `host: "192.168.1.185"`
    `turn_off:`
      `service: shell_command.turn_off_defiant`

## Automation

`alias: NAS Drive OFF`
`initial_state: false`
`trigger:`
  `platform: state  `
  `entity_id: group.computers`
  `from: "on"`
  `to: "off"`
  `for: "00:05:00"`
`action:`
  `- service: switch.turn_off`
    `entity_id: switch.defiant_wol`
