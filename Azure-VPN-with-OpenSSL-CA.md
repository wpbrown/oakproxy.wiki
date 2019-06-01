**This needs to move to [azentlab](https://github.com/wpbrown/azentlab).**

There are instructions for setting up certificates with [PowerShell](https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-certificates-point-to-site) and [StrongSwan](https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-certificates-point-to-site-linux) in the docs. If you just want to use OpenSSL on Linux to run your CA for Azure VPN, here's how.

# Setup Your CA
The [Easy-RSA](https://github.com/OpenVPN/easy-rsa) tool from the OpenVPN project makes running a CA extremely simple. You can simply follow the [quick start](https://github.com/OpenVPN/easy-rsa/blob/master/README.quickstart.md) to setup.
```Shell
$ easyrsa init-pki
$ easyrsa build-ca
```
Before you create any client certs, edit `x509-types/client` in your Easy-RSA installation and change keyUsage to `keyUsage = digitalSignature, keyEncipherment`. 

# Setup Azure VPN Gateway
The contents of `pki/ca.crt` should be set in Azure VPN as the root public cert as described [here in step 9](https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-point-to-site-resource-manager-portal#uploadfile).

# Create Certs for Users
```Shell
$ easyrsa gen-req $NEWUSER 
$ easyrsa sign-req client $NEWUSER
```
You now have a CA public cert, client private key, and client public cert signed by the CA. We now combine them in to a pfx similar to what the PowerShell instructions would produce.
```Shell
$ openssl pkcs12 -inkey pki/private/$NEWUSER.key -in pki/issued/$NEWUSER.crt -export -out $NEWUSER.pfx -CAfile pki/ca.crt -chain
```
Securely deliver `$NEWUSER.pfx` to the client.

# Setup Azure VPN Client
Install the pfx as described [here](https://docs.microsoft.com/en-us/azure/vpn-gateway/point-to-site-how-to-vpn-client-install-azure-cert).  
Download and install the client package as described [here](https://docs.microsoft.com/en-us/azure/vpn-gateway/point-to-site-vpn-client-configuration-azure-cert).

Connect to the VPN!