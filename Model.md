# Terminology

**User**

A Human Being 

**Host**

A Nas Device

**Device**

A computer, tablet, mobile phone, usb drive, digital cameras. A Device can have two roles: it's a data generation device, and a host browsing device.

**Cloud**

The cloud service

**Cloud User Account**

An user account for User accessing cloud.

**Host User Account**

A Host Account for User accessing Host.

**Host Device Account**

A Host Account for Device accessing Host.

A Device Account abstraction is required because there are devices cannot be assigned to one user, such as mobile devices (tablets for example) or digital cameras, which are shared by several users.

**Resource**

A resource can be any data file or record, including a contact, a phone call record, etc.

A Digest is calculated for each resource, to uniquely identify this resource. It's globally unique.

**Library**

A library is a collection of Resources.

**Stream**

A stream is a stream of Resources. 

Streams can be published and subscribed.

**Group**

A group is a group of Resources. Group can be shared to multiple users for adding, removing, editing etc.

**Drive**

A File System, containing a root directory, sub-directories, and files. A Drive can reside in both host and device.

**Folders & Files**

Folders and Files resides only in Drive. 

Each folder or file will be assigned to a UUID when stored in Host.

Each folder or file can be assigned to a **Permission**. A Permission contains one or more Host User Account lists, each list corresponding to a specific **Operation**, such as Write, Read, etc.

Files should be considered as a binding of location and permission to resource. Or we can say files are **Instance** of resource.

File UUID should not be confused with resource Digest. If a file is updated (written). It's UUID is not changed (location and permission), but the Digest should be re-calculated, indicating that the File is now binding to another resource.

**Backup, Source & Sink**

Data flows from device to host (source to sink).

Noting that for mobile devices, it's not a bi-directional sync model. It's a uni-directional model. Photos and Videos always go to Host and then user browsing the host. The latter has nothing to do with data sync. It's just browsing and data caching.

There are two different backup strategy:

1) Data flows from Device to Host. If data is deleted from Device locally, the corresponding copy won't be deleted on Host, unless the user explicitly do so. This is suitable for media backup on mobile devices.

2) Data flows from Device to Host. If data is deleted from Device locally, the corresponding copy will be deleted on Host. This is the traditional uni-directional backup. The purpose is when Device is reset, the data can be **Restored** to it's latest version.

2.1) If version control is implemented on Host, the Device can be restored to any previous copy.

**Sync**

Sync is bi-directional data flow. It happens between Device and Host, or even Host to Host. Multiple device data sync requires a central server to record all operation histories. Essentially it's a multiple client pub-sub. 

Peer-to-peer sync is also possible (like git) but requires each device has roomy storage space, which is seldom the case in our situation. So this won't be considered in near future.






