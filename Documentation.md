Documentation roadmap
---------------------

### Non-technical documentation for users and submitters
The TreeBASE website contains information, from a non-technical user's perspective, on 
the [background](http://treebase.org/treebase-web/about.html) of the project, and the
[people](http://treebase.org/treebase-web/people.html), 
[organizations](http://treebase.org/treebase-web/partnership.html), and
[journals](http://treebase.org/treebase-web/journal.html) involved. The website also
describes how to 
[upload](http://treebase.org/treebase-web/submitTutorial.html) data and how doing this
can help satisfy
[data management](http://treebase.org/treebase-web/dataMan.html) requirements of funding
agencies.

### Technical documentation for data re-users
For users that are comfortable writing data mining scripts (e.g. in R or Python), there
is [introductory documentation on web service interfaces](https://treebase.org/treebase-web/urlAPI.html).
These interfaces include a [REST](https://github.com/TreeBASE/treebase/wiki/API) interface
based on the informal [PhyloWS](http://evoinfo.nescent.org/PhyloWS) pattern, and a
[OAI-PMH](http://www.openarchives.org/pmh/) [interface](https://github.com/TreeBASE/treebase/wiki/OAI-PMH).
Also of interest for data re-users might be the separate project to develop a
[NeXML file dump of TreeBASE](http://github.com/TreeBASE/supertreebase) and pipelines that
operate on this, and [code derivatives](https://github.com/TreeBASE/treebase-derivatives) that
operate on the database schema directly.

### Technical documentation for developers
The TreeBASE websites gives a 
[bird's eye view of the software stack](https://treebase.org/treebase-web/technology.html). The
code that the project has delivered to build up this stack is stored in a 
[github repository](https://github.com/TreeBASE/treebase). Instructions are available for
[building](https://github.com/TreeBASE/treebase/blob/master/BUILDING.md) the main artifacts, 
which are [stored](https://github.com/naturalis/treebase-artifact) in a separate repo for
automated provisioning of servers.

### Technical documentation for admins
The compiled artifacts are deployed by a [provisioning module](https://github.com/naturalis/role_treebase)
for Puppet, so that a new server can be bootstrapped and 
[deployed](https://github.com/TreeBASE/treebase/blob/master/DEPLOYING.md) easily. Potentially, an admin 
might also be interested in 
[setting up a server environment](https://github.com/TreeBASE/treebase/blob/master/INSTALL.md)
that can be used for loading data files. This functionality was developed for loading Nexus data files
such as existed in TreeBASE v.1 and is probably no longer needed: data loading is now done by
reading a postgres dump. In any case, the document on 
[data loading](https://github.com/TreeBASE/treebase/blob/master/LOADING.md) describes both procedures.