# How to view IB traffic on Ganglia

`# rpm -ivh ganglia-ib-metric-1.0-0.src.rpm`
`1:ganglia-ib-metric      ###########################################[100%]`

At this, you should have a "rpmbuild" directory in your root's HOME.
You can compile the rpm  as this now:

`# rpmbuild -ba /root/rpmbuild/SPECS/ganglia-ib-metric.spec`
`Exécution_de(%prep): /bin/sh -e /var/tmp/rpm-tmp.eesykx`
`+ umask 022`
`+ cd /root/rpmbuild/BUILD`
`+ LANG=C`
`+ export LANG`
 `../..`
`Wrote: /root/rpmbuild/SRPMS/ganglia-ib-metric-1.0-0.src.rpm`
`Wrote: /root/rpmbuild/RPMS/noarch/ganglia-ib-metric-1.0-0.noarch.rpm`
`Executing(%clean): /bin/sh -e /var/tmp/rpm-tmp.XYCaDB`
`+ umask 022`
`+ cd /root/rpmbuild/BUILD`
`+ cd ganglia-ib-metric`
`+ rm -rf /root/rpmbuild/BUILDROOT/ganglia-ib-metric-1.0-0.x86_64`
`+ rm -rf /var/tmp/ganglia-ib-metric`
`+ rm -rf /root/rpmbuild/BUILD/ganglia-ib-metric`
`+ exit 0`

As you can see, the rpm was build in "/root/rpmbuild/RPMS/noarch/ganglia-ib-metric-1.0-0.noarch.rpm" .

You can now install this rpm in the master.
`# rpm -ivh /root/rpmbuild/RPMS/noarch/ganglia-ib-metric-1.0-0.noarch.rpm`
`Preparing...                ########################################### [100%]`
   `1:ganglia-ib-metric      ########################################### [100%]`

 And for the node, you should follow the documentation of Rocks:

[adding rpm](http://www.rocksclusters.org/roll-documentation/base/5.5/customization-adding-packages.html)