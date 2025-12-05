firewall:
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False

set NODE_OPTIONS=--openssl-legacy-provider
npm start

ngrok http 3000 --host-header="localhost"


all credit goes here:https://github.com/supermedium/moonrider