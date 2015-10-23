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