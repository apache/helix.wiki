# Problem Statement
Helix supports different state models,  e.g. "MASTER/SLAVE", "ONLINE/OFFLINE", etc. But each Helix cluster can only be associated with a single state model. All the resources on that cluster will use the same state model specified for that cluster. At any time, each replica of a partition of a resource can only be in one of the states defined in the state model. To support a better view of the states, Helix provides CURRENT_STATE at participant level, and EXTERNAL_VIEW at cluster level. CURRENT_STATE is a per resource aggregation of states for each participant, denoting what is the current state for a particular resource across all partitions on a certain participant. CURRENT_STATE, although already aggregated per resource, is still inconvenient for Helix customers to get an overview of all partition states. Helix provides a further aggregated view called EXTERNAL_VIEW. EXTERNAL_VIEW provides the aggregation of CURRENT_STATE across all Helix participants, still per resource, though. The possible states in EXTERNAL_VIEW are exactly the same as those in CURRENT_STATE.

However, in many scenarios, a Helix partition can not be fully described by a single state. There are increasing requests from our customers to have a mechanism to store their own defined customized states for different purposes. And in many cases, customers would also like an aggregated view of these states instead of raw inputs for easier consumption. Helix, as a centralized control engine for customer's clusters, would be a good fit to store the per partition customized states, aggregate them, and provide the results to customers.

# Helix High Level Solution
Helix aims to provide a generic solution for all the customers to support customized state. Helix will work as a tunnel for customers to provide inputs, and generate an aggregated outputs based on the inputs, both in a defined format. Then customers then can consume these aggregated views according to their needs. This section will provider a high level overview of the solution and compare Helix based solution and customer application based solution in different aspects. The implementation details is described in the following section. 

## Customized Per Partition State
Helix will provide all customers the ability to define their own states for each partition, which are independent of Helix states. As these states are not in Helix state model, they will not participate in any Helix state transition either. The only requirement from Helix is that the customized state should be a per partition state, meaning each replica of a partition of a resource needs a corresponding state. This is to ensure the aggregation logic works properly on the customized states to generate an aggregated view. The state itself can be any arbitrary string. If a customer would like to use a json node instead of a simple string as the state, e.g., to support a state history record, it will need to encode the json file as a string, and decode it when using it. 

## System Architecture and Components

![](https://user-images.githubusercontent.com/56051770/80921967-ba30e500-8d2e-11ea-93f7-7cdb6d5b2159.jpeg)
The above figure shows the whole pipeline of Helix customized state view aggregation. 

To use Helix customized state and aggregated view, customers should firstly call a Helix REST API or directly call a Helix java API to set a cluster level config, called aggregation config. If the customer does not config this field, they can still use Helix to record their customized states, but Helix will by default skip the aggregation process, as the aggregation will take a fair amount computing and storage resources. Only when customers specifically notify Helix that they want the aggregation by adding the state name in the aggregation config, Helix will do the aggregation and output the results to Zookeeper.

Then customers will be responsible for updating customized states in their application code. Helix provides a singleton factory, and customers can instantiate it when it needs to update customized state. After instantiation, customers will call the function in the factory with user defined parameters to build a customized state provider object, which is also a singleton. Helix has a detailed implementation for customize state provider which mainly store customized states to corresponding Zookeeper path in an efficient way. Customers only need to call the "update" function in customized state provider to update customized state to Zookeeper whenever they want.

After customers output their raw data to Zookeeper, Helix will listen to the changes of those states that need to be aggregated according to the aggregation config. Once there is any change, Helix will pass the raw data to aggregation service for aggregating them. Please note that Helix will only provide an aggregation function instead of any particular application specific logic, like merging states, filtering states, doing calculation, etc. This is to ensure the generality of the feature. Customers may perform their own logic before or after the state aggregation. 

Finally, Helix will write the aggregated data back to Zookeeper, and the format is similar to existing EXTERNAL_VIEW, which is aggregated per resource. Helix will have a snapshot service which provides output for customers to consume. Currently, routing table provider can be leveraged to realize snapshot function. 

There are a couple of scenarios that should be noted.

When a customer would like to drop a certain instance by calling Helix delete instance API, Helix will delete the instance as well as all subpaths under it with recursive deletion. Therefore, the CUSTOMIZED_STATE will also be deleted, and CUSTOMIZED_VIEW will be updated with the instance gone.

When a customer would like to drop a certain resource by calling Helix delete resource API, customer will be responsible for deleting CUSTOMIZED_STATE of all partitions for that resource across all instances.

When Helix rebalance happens, and a certain partition on a certain instance will be moved to another instance, customers will handle the cleanup in the callback function currently provided by Helix in the state transition logic. 

When an unexpected disconnection happened in client side from Zookeeper, but does not trigger rebalance, Helix will still keep the CUSTOMIZED_STATE as it is and wait for the connection to be reset. 

