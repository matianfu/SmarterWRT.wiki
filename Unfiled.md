```
# Config Methods
# List of the supported configuration methods
# Available methods: usba ethernet label display ext_nfc_token int_nfc_token
#   nfc_interface push_button keypad virtual_display physical_display
#   virtual_push_button physical_push_button
# For WSC 1.0:
#config_methods=label display push_button keypad
# For WSC 2.0:
#config_methods=label virtual_display virtual_push_button keypad
```

```
On Thu, Oct 25, 2012 at 09:20:02AM +0530, Nishant Sharma wrote:
> Now I am doing the following steps
> 
> 1. On device A::  p2p_prov_disc <addr> keypad   (command)
> 2. On device B::  P2P-PROV-DISC-ENTER-PIN event is received
> 3. On device A::  P2P-PROV-DISC-SHOW-PIN event is received
> 4. On device B::  p2p_connect <addr> #pin  keypad      (command)
> 5. On device A::  P2P-GO-NEG-REQUEST    event is received
> 6. On device A::  p2p_connect <addr> #pin auth    (command)

That should be p2p_connect <addr> #pin display
```

http://lists.shmoo.com/pipermail/hostap/2012-October/026790.html

http://processors.wiki.ti.com/index.php/Connect_to_Secure_AP_using_WPA_Supplicant

If config_methods is not set or set to keypad:

```
<3>P2P-PROV-DISC-SHOW-PIN fe:19:10:34:ef:f4 26993218 p2p_dev_addr=fe:19:10:34:ef:f4 pri_dev_type=10-0050F204-5 name='Galaxy Tab S' config_methods=0x188 dev_capab=0x25 group_capab=0x0
...
<3>P2P-GO-NEG-REQUEST fe:19:10:34:ef:f4 dev_passwd_id=1
...
p2p_connect fe:19:10:34:ef:f4 26993218 display
```

If config_methods is set to virtual_push_button

```
<3>P2P-PROV-DISC-PBC-REQ fe:19:10:34:ef:f4 p2p_dev_addr=fe:19:10:34:ef:f4 pri_dev_type=10-0050F204-5 name='Galaxy Tab S' config_methods=0x188 dev_capab=0x25 group_capab=0x0
...
<3>P2P-GO-NEG-REQUEST fe:19:10:34:ef:f4 dev_passwd_id=4
...
p2p_connect fe:19:10:34:ef:f4 pbc
```

If config_methods is set to physical_display or virtual_display

```
<3>P2P-PROV-DISC-ENTER-PIN fe:19:10:34:ef:f4 p2p_dev_addr=fe:19:10:34:ef:f4 pri_dev_type=10-0050F204-5 name='Galaxy Tab S' config_methods=0x188 dev_capab=0x25 group_capab=0x0
<3>P2P-GO-NEG-REQUEST fe:19:10:34:ef:f4 dev_passwd_id=5
...

# Here There will be a dialog on Android, saying 

Invitation Sent 
To: 
AcerUbuntuPC
Pin:
79869690

Don't know how to proceed.

> p2p_connect fe:19:10:34:ef:f4 95146799
OK
<3>P2P-FIND-STOPPED 
<3>P2P-GO-NEG-SUCCESS role=GO freq=2412 ht40=0 peer_dev=fe:19:10:34:ef:f4 peer_iface=fe:19:10:34:6f:f4 wps_method=Keypad
<3>P2P-GROUP-FORMATION-SUCCESS

```
