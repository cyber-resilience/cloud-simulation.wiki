# open and run Main_segmentation_hardening_demo.m file for demo

## function [reach_avg reach]=segment_harden(compromise_ratio,N,N2,K,num_removed_edges,num_modified_nodes,num_modified_edges,run,sample_den,topo_ratio,choice_seg,choice_edge,choice_node,AC,A,edgelist)

### Input 
* compromise_ratio: fraction of initially compromised hosts
* N: number of hosts in user-host graph
* N2: number of hosts in host-app graph NOTE: N and N2 should be the same
* K: number of applications
* num_removed_edges: number of segmented edges
* num_modified_nodes: number of hardened nodes
* num_modified_edges: number of hardened edges
* run: number of simulations
* sample_den: sparsity level of the compromise probability matrix P (between 0 to 1)
* topo_ratio: fraction of known access edges in user-host access graph for lateral movement (between 0 to 1)
*choice_seg:
% 1: segmentation w/o recal 
% 2: segmentation w recal 
% 3: segmentation user 
% 4: segmentation host
*choice_edge:
% 1: edge harden w/o recal 
% 2: edge harden w recal 
*choice_node:
% 1: node harden w/o recal 
% 2: node harden deg 
* AC: user-host access binary adjacency matrix
* A: host-application  binary adjacency matrix (see paper for definition)
* edgelist:  user-host access edgelist


### Ouput
* reach_avg: average reachability over "run" runs
* reach: ensemble reachability 
 
