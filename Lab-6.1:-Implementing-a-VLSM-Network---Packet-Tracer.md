The goal of this lab was to implement a VLSM Network by adjusting the 5.2 lab from last week. First, we had to configure a VLSM Subnetting Scheme. In order to do so there are many tricks but the most important step is to order the table/list/networks by the number of hosts in descending order (in this case we went from Joyce which had 30 hosts and a /27 CIDR to Skiff with 25 hosts and /27, to Foster with 15 hosts and /27, to Foster-to-Skiff with 2 and /30, to Joyce-to-Skiff with 2 and /30). You then do the same steps as with a regular subnetting table but with adjusting the start, finish, broadcast, etc, in descending order. As with the last lab, everything in this lab was quite clear. The presentation and the different tables helped me organize my thoughts more clearly by looking at them well organized. I made one small mistake by accidentally changing the SkiffLast IP to what should have been the FosterLast IP but I found the issue relatively quickly and it was not a difficult thing to fix. 

## Cisco IOS commands used
conf t
> puts you in control of the config tab of the router

hostname RSKIFF
> changes the hostname/prompt of the CLI

router rip
> takes you to the configuration of the router command

version 2
> changes the RIP version to (v2)

copy running-config startup-config    or    copy run start
> saves the config changes that we made since it doesn't save on its own. Without doing this command, RIP wouldn't still be in v2 if we had rebooted the router.

## Resources

Lab instructions:
https://docs.google.com/document/d/1ujdHVMvpIdLe_FTdau1Lc8G_LmVy1cXoiCrnTmnWcpw/edit?usp=sharing

Lab Lecture on VLSM:
https://docs.google.com/presentation/d/1SxtKfcR5gJseGmbw8GcYT_-H9HnhxB7hNKF7KzF_0YU/edit#slide=id.gc23204a8f7_0_9

Lab Turn-In:
https://docs.google.com/document/d/1GXLIPsr0RM11-g8zs2Oql4DNIvRtv1O2Xk1N1Gr30Ho/edit?usp=sharing