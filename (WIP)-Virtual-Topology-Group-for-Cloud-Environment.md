# Abstract
As increasing number companies are moving toward cloud like AWS and Azure, the storage and media units should be able to adapt to the requirements imposed by those cloud providers. One of the main components that we are going to use in Azure is the concept of Virtual Machine Scale Set (VMSS). VMSS allows you to create and manage a group of load balanced VMs. These VMs are spread across fault domains, which we are about to discuss in this document.
We introduce the concept of virtual topology group, or virtual fault zone, as a virtualization layer on top of the physical fault domain. REST APIs are provided to users to set up or adjust the number of virtual zones. Application rolling upgrade will respect the virtual zone topology. While this virtualization layer does not give us more fault tolerance, this allows us for more control over the fault zone in cloud environments where direct change or override may not be supported.

![image](https://user-images.githubusercontent.com/19682637/154334336-9f22d1a5-1cf2-4bfd-9a8b-391e89c34227.png)

This design and solution is not restricted to Azure, but ideally universal to all cloud environments. Below we use Azure specific terms but note most are similar elsewhere. 
# Background & Motivation
Cloud environments (like Azure) have different assumptions and limitations compared to on-premises. Helix will have to adapt to these changes and continue to support applications on Azure and other cloud platforms. 
## Virtual Machine Scale Set (VMSS)
One of the limitations comes with VMSS. In VMSS, there are two concepts in regard to the fault domain. Soft Fault Domain (SFD) and hard fault domain (HFD). 
### Soft Fault Domain (SFD)
Each VMSS contains a maximum of 20 SFD. These SFD will be leveraged in a way that each of the VMs inside VMSS will be chosen from 20 racks/hosts. However, Helix and applications do not know about these SFDs. The SFD will be leveraged and is being respected for VM freeze and live migration.
### Hard Fault Domain (HFD)
HFD concept is the same concept of zone or domain, and it is visible to users and applications. SFD would not be respected for application deployment (rolling upgrade). In contrast, HFD would be used for application deployment and rolling mode. In Azure, each VMSS has 5 HFDs by default.


Some facts about SFD and HFD:
Each VMSS does provide 20 FDs but they are “soft” FDs. It means VMs select from 20 racks/hosts but users may not know about it. Explicitly, we still only can see 5 “hard” FDs.
VM freeze respects 20 “soft” FDs that take each “soft” FDs for VM freeze/live migration. It will guarantee no more than 5% of VMs be frozen at the same time.
SFD are transparent to application in case of app rolling upgrade or deployment, so it will be limited by 5 HFDs.
For the rest of this document, we use FD instead of HFD for simplicity. Since SFD is completely transparent to us this won't be covered in this design. 

## Limited Fault Domain
Helix currently assigns one resource partition replica per fault zone since zoneware assignment is trying to guarantee the availability of system through independent hardwares (different zones). If HFD is set to 5, applications can only have up to 5 replicas. Otherwise the rule will be violated according to the Pigeonhole principle, and Helix will not generate any assignment since zone awareness is a hard constraint as of now. 
We can always change the logic to support this case. But even if we do allow, replicas may have uneven distribution across fault zones and cause drop of availability during application rolling upgrade. Please also see the section Alternative approach. 

## Request Scattering
From the user's perspective, one big challenge is to make sure the fanout size is constrained when scaling the storage cluster horizontally. If we choose to blindly increase the total number of storage nodes without any special partition assignment, the fanout size will increase accordingly, which will decrease the cluster capacity significantly, which makes the cluster not horizontally scalable. There is a tight relationship between the fanout size and cluster capacity, when fanout size increases, the chance to hit long-tail latency will increase, which would eventually lead to more retries and more resource usage per request, the capacity won’t increase along with the cluster expansion.

To increase the capacity of the storage system, we could keep increasing the replication factor and the fault zones to scale the capacity linearly. In these large fanout clusters, we enforce that the replication factor will be the same as the total number of fault domains/zones, so when Helix assigns different replicas belonging to the same partition in different fault zones, it is guaranteed that each zone will take only one replica. Eventually each fault zone will keep a full replication for a given database, which will bound the size of fanout when serving a large batch-get request. 

It is of user interest to continue this pattern to scale cluster horizontally even if VMSS HFD can’t grow linearly as we do for on-premise cases and align the capability between on-prem and Azure.

# Problem Statement
With the upper bound and inflexibility of VMSS HFD and the invisibility of SFD to application, we need a way to override or change Azure topology configuration.

We need a solution for Helix to continue supporting increasing replication factor without environment-specific physical or hardware limitations as explained above. 

# Proposal
We propose a virtualization layer on top of physical fault zone so that we have control over the number of virtual FD no matter how the physical FDs are set up. Application team may need to adjust it from time to time for scaling purposes. 


This is not to increase fault tolerance, which is still bound by physical FDs.


We’ll need a REST API for control, and it’s a manual process whenever:
1. First time call for a cluster
2. Add more nodes to the virtual zones
3. Add more virtual zones
4. Cluster shrink

Helix will assign one replica per virtual group. Application rolling upgrade will respect the virtual group.

## Alternative approach
Theoretically, we can allow rebalancer to assign more than one replica per physical fault zone to ensure request scattering as an alternative.
This is an orthogonal approach to overcome the HFD limitation on the rebalancer side. In this way, multiple replicas may live on one fault zone, while the rebalancer will compute the ideal assignment for each resource partition. 
How Helix rebalancer should handle this case requires further evaluation on the impact. But even if we have this, application rolling upgrades can only respect the HFD (because SFD is invisible to the app), which means more than one replica may go down at a time during deployment. 

We conclude this approach is not applicable due to the fact that SFD is invisible to application, and the upper bound limit of HFD. Helix itself as of now doesn’t block us from taking this approach. 

## Scope

The solution is designed to unblock the immediate issue for onboarding Azure, but it should be universal to all "cloud environments". It does not indicate a specific cloud platform or even public cloud. As long as the cluster nodes can provide the necessary information, it is supporting the necessary cloud feature from Helix perspective.
This feature is NOT designed for and NOT supported in on-prem use cases, where fault zone assignment is manually done and rack and host information is not automatically populated. The replication factor and fault zones can keep in sync because SRE and sysops have control over the fault zone setup.

# Architecture/Implementation
## Related Helix Configs
### Instance config
The topology information of each instance exists inside instance config. As shown in the following code, Helix controller realizes to which fault domain each instance belongs by looking at the “DOMAIN” field of instance config. In our example, this instance belongs to zone_E.
```
{
    "id": "app1",
    "listFields": {},
    "mapFields": {},
    "simpleFields": {
        "DOMAIN": "zone=zone_E,instance=Participant_E_160",
        "HELIX_ENABLED": "true",
        "HELIX_HOST": "app1",
        "HELIX_PORT": "1234"
    }
}
```

### Cluster config
The simple fields in cluster config have two fields that are relevant to partition and replica placement. One of them is “TOPOLOGY” which shows the instance config domain is sorted based on what order. For example, in the code below, we see the instance config domain is sorted based on /zone/instance. The other important field is the "FAULT_ZONE_TYPE" field which tells rebalancers to use the "zone" information provided in the instance config to place the replicas of the partitions. So in the following example, each "zone" can have a maximum of one replica per partition.
```
"simpleFields": {
        ...
        "FAULT_ZONE_TYPE": "zone",
        "MAX_OFFLINE_INSTANCES_ALLOWED": "3",
        "NUM_OFFLINE_INSTANCES_FOR_AUTO_EXIT": "2",
        "PERSIST_BEST_POSSIBLE_ASSIGNMENT": "TRUE",
        "TOPOLOGY": "/zone/instance",
        "TOPOLOGY_AWARE_ENABLED": "TRUE",
    }
```

### CloudConfig
CloudConfig is associated with a cluster, it has information about whether the cluster is inside a cloud environment and the cloud provider etc. We’ll need this CloudConfig to validate the current environment.
```
{
  "id" : "CloudConfig",
  "simpleFields" : {
    "CLOUD_ENABLED" : "true",
    "CLOUD_PROVIDER" : "AZURE",
    "CLOUD_ID" : "..."
  },
  "mapFields" : { },
  "listFields" : { }
}
```

## System diagram
A system diagram as below and we will talk about some key steps.
![image](https://user-images.githubusercontent.com/19682637/154375556-8499547c-4eaa-4361-9959-9697972e9d75.png)

### Validation
We check against CloudConfig and only proceed if we are on a cloud environment. 
The number of virtual groups to assign should not exceed the number of instances in the cluster.
Cluster topology-aware rebalance should be enabled.
###Maintenance mode
We want to make sure the cluster is in maintenance mode while doing the critical configuration change. Controlled by a boolean param, we provides two modes for this:
1. Auto maintenance mode – Cluster enters and exit maintenance mode itself within the service
2. User Control – We let users control the maintenance mode either manually or automatically, while the service doesn’t modify it.
Either case, we ensure cluster maintenance mode is on before making any config changes to avoid unexpected intervention. If mode 1 is used and the cluster is already in maintenance mode, an exception will be thrown. 
