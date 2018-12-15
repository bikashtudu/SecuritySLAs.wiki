Setup the Openstack in the CSP and the neutron networking from the [tutorial](https://docs.openstack.org/devstack/latest/guides/neutron.html)

Cloud TestBed setup will use only one interface.

- **FLOATING_RANGE** is the public address that can be assigned to the VMS so that the end user can directly ssh into the instances, which will be public network.
- **IPV4_ADDRS_SAFE_TO_USE** is the local IP addresses that will be used by the VM, which will be private network.
- **Q_FLOATING_ALLOCATION_POOL** the pool from the public network from where IP addresses will be used.
- **PUBLIC_NETWORK_GATEWAY** is the public network gateway of the tenant network
- **PUBLIC_INTERFACE** interface to be used for the neutron networking.

To ping from the CSP to VM, network space to be used as neutron implement the networking with namespaces.
- First ping from CSP to the VM with private subnet IP address.
- Second ping from CSP to the VM with public subnet IP address.
