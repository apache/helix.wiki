# Overview
This page explains what kind of new modules will be added and which modules will be affected.

# Why?
The helix-core module has evolved and has become a hodgepodge of all Helix's core classes. The biggest motivation comes from the initiative to separate all metadata-related functionalities (ZooKeeper for example) into a separate module.

# New Structure

* helix-common
All classes that are common to Helix-related classes (such as ZNRecord, HelixException, etc.) and metric components will be moved to helix-common.

* zookeeper-api
ZkClient and the supporting classes thereof will all be placed in zookeeper-api.

# Existing Modules
Existing modules will get an update to the library imports in their respective pom.xml. Instead of just importing helix-core, the existing modules will import both helix-core and zookeeper-api.