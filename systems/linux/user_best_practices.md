root should always be disabled.
multi-user admin accounts are not Hippa Compliant outside for use as a Glass Breaker (emergency access account)

On linux this plays out like this:

* install sudo
* create first sudo user
* generate a strong password for root
* log out of root and into the sudo user
* make a emergency access sudo account

* create a new user for each service you run on the same os instance. This isolates one projects compromise from gaining full control of all other services on the same os instance.
* pubkey authn alone is not good enough, if someone gets the client device they get immediate backend access. Layer both pubkey authn with password authn so it's multifactor. Do not use any of the same passwords for the backend as the client.
* if you need a service account like ansible, create a dedicated user/group for it and set a ssh rule so it only needs pubkeyauthn. Since its not a dynamic workstation environment the pubkey authn alone is enough.
* Lock down your external and internal ports in the linux firewall to only allow what is explicitly needed.
