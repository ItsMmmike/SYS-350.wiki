## Adding a NFS Share to vCenter
> For this Milestone, we add a new Datastore in vCenter that mounts to a class NFS Share that is hosted on the local network.
* To add a new Datastore to vCenter, first navigate over the vCenter Web GUI > Select the ESXi Hosts Tab > Select `Super13` (or the Host you wish to add the new Datastore) > Under Actions, navigate to Storage > Select "New Datastore"

![{39E7C6F6-553E-4191-ACAC-32BAF81C85D2}](https://github.com/user-attachments/assets/94c5da51-18ca-40d8-b3f3-3a7a5cb2c4c5)


* From here, I used the following specs for configuring my new NFS vCenter Datastore:

(chart here)

The completed configuration should look similar to below VV

![{EB6A7271-E4C2-40EC-AE51-AE91E42ACD31}](https://github.com/user-attachments/assets/0561b8ef-1148-4027-974c-c68f0388ba43)
