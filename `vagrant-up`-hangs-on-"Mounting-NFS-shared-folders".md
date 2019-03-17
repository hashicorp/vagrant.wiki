This is not a but, usually it's communication problem from the guest to the host. When the guest machine try to mount a NFS share it reach to the host, and in some environment users have firewall build in which prevent the incoming connection.

The is a long "issue" about this @here https://github.com/hashicorp/vagrant/issues/5802

for example, on Fedora you should add the vboxnetX interface and apply the internal policy to it, and then in the policy white-list the services are needed, in this case the nfs ports.

    # firewall-cmd --list-services --zone=internal 
    dhcpv6-client dns http https mdns mountd nfs nfs3 rpc-bind samba-client
    #                                    ^    ^   ^    ^
    #                             this is the one you need
    #
    firewall-cmd --permanent \
                 --zone=internal \
                  --add-service="nfs" --add-service="nfs3" --add-service=mountd --add-service=rpc-bind