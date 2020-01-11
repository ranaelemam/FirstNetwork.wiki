Cisco express forwarding (CEF)
to speed up the routing process
1- process switching: each packet must be analyzed,compared with the entire route table, and the frame that will carry the packet across the link to the next hop must be created.
2- fast switching:
building additional table that listed previously routed packet addresses,and the saved data-link information used to forward those packets on the next hop-link.
3- CEF : how tables are created , the tables are for all routing table destinations ahead of time (not only the ones that are needed), tables built using tree structure algorithm.
