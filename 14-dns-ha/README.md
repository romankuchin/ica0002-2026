# Lab 14

In this lab we will install secondary DNS to provide DNS high availability.

## Task 1. Generate DNS key

You need to generate DNS key that will be used to authenticate secondary on primary.

Keys are generated with command on DNS server or any other server where `tsig-keygen` exists. Example:

    tsig-keygen example.key

Key name in your case should be `transfer.key`.

Generated output should be added to `named.conf.options`.

Obviously, key secret is secret data, use Ansible Vault to store it in your repo.

For more detailed explanation check section `TSIG` in the docs: https://bind9.readthedocs.io/en/v9.18.39/chapter7.html#tsig

## Task 2. Create secondary DNS

Install Bind9 on second VM.

Configuration file `named.conf.options` will be the same for primary and secondary, file with zone configuration `named.conf.local` will be different. Check docs how to configure zone as secondary: https://bind9.readthedocs.io/en/v9.18.39/chapter3.html#secondary-authoritative-name-server.

On primary DNS allow zone transfer only for those who have `transfer.key` set. 
On secondary DNS configure to use `transfer.key` when sending requests to primary: https://bind9.readthedocs.io/en/v9.18.39/chapter7.html#instructing-the-server-to-use-a-key.

After this step secondary should be able to resolve all your internal FQDNs. Command for checking:

    dig name[.domain] +short +search @secondary_dns_ip

Bind9 primary and secondary should be configured in one role. Role should be applied to group `dns_servers`. Define a name of VM that will be primary DNS server in group_vars, so you can use conditions like this:

    when: inventory_hostname == dns_primary

## Task 3. Update /etc/resolv.conf

/etc/resolv.conf now should contain IPs of all DNS servers.

Template example:

    # will be added to short names
    search {{ your_domain }}
    # should be a loop over all DNS servers
    nameserver {{ ip }}
    nameserver {{ ip }}

## Task 4. Rewrite Ansible bind role

Change the way how you create zone file and records.

Initial zone file since now should contain only minimum required set: SOA record, NS record for each DNS server and A record for each NS record.

All other records Bind9 will add there by itself. Problem that might happen with this approach: next Ansible run will overwrite the database file and delete all the records created by Bind9. Solution: database file should be uploaded by Ansible only if it's missing. If file already there, Ansible should not touch it. Check docs for `template` module how to achieve this: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/template_module.html

In Bind9 configuration allow zone updates only for those who have `nsupdate.key` set. Generate it same way as in task 1.

All other records should be added with Ansible `nsupdate` module. Docs: https://docs.ansible.com/ansible/latest/collections/community/general/nsupdate_module.html

Create A record for backup server in bind role. Make sure you create this record only once, no need to call nsupdate
from every DNS server you configure.

## Task 5. Create records for your services

CNAME records:
- grafana       # Points to vm-name with Grafana
- loki          # Points to vm-name with Loki
- prometheus    # Points to vm-name with Prometheus
- ns-1, ns-2    # Points to vm-names with Bind9
- www-1, www-2  # Points to vm-names with Agama containers

Create them in the end of respective roles. For example, `grafana` CNAME should be created at the end of `grafana` role.

Switch services configuration to CNAMEs where applicable, examples: Grafana datasources, logging destinations, etc.

Prometheus targets for prometheus-node-exporters should still use VM names.

## Task 6. Create PTR records for your VMs

Add new zone to your DNS servers: `168.192.in-addr.arpa`. It should have the same configuration as your main domain zone.

Reverse zone has the same mandatory fields: SOA, NS, A records for NS. PTR records look like this:

    166.42	IN	PTR	<vm1-name>.<your-domain>.
    31.43	IN	PTR	<vm2-name>.<your-domain>.

Hint: Dot at the end of your FQDN is very important. Recheck lectures 5 and 14 if not sure why.

## Task 7. Grafana dashboard

Make sure that secondary DNS metrics are gathered by Prometheus.

Add secondary DNS graphs to your Grafana dashboard (same as for primary DNS).

## Expected result

Your repository contains these files:

    infra.yaml
    roles/bind/tasks/main.yaml

Your Agama application is accessible on VM-1 public HA URL even if any of DNS servers is down.
