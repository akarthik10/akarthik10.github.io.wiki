Travis CI for GNS and gigapaxos
===============================
Travis CI configuration file is available at `.travis.yml` in each repository. This file specifies Travis CI to build and run tests on our project, including installing any dependencies. Specifying `sudo: true` is important in the script. The exact documentation about attributes in this script is available at [Travis CI documentation page](https://docs.travis-ci.com/user/customizing-the-build)

Travis Check script
===================
This script is used to initiate test runs on Travis CI environment.
Script location and documentation: https://github.com/MobilityFirst/GNS/pull/54

wiki2 branch in GNS - for generating a wiki website
===================================================

This branch was created to run a Jekyll instance that automatically generates HTML from markdown files after doing appropriate processing. In addition to the regular Jekyll functionality, the script accepts two types of additional tags:

For example, see the markdown document: https://github.com/MobilityFirst/GNS/blob/wiki2/documentation/docs/Hello-world.md
WikiConstants are defined at `src/edu/umass/cs/wiki/WikiConstants.java` and WikiSamples are defined in source file between tags as it can be seen at https://github.com/MobilityFirst/GNS/blob/wiki2/test/edu/umass/cs/gnsclient/client/integrationtests/ServerIntegrationTest.java#L103

For example, the following defines a `tagname` WikiSample:

```
/*[@WIKI start tagname]*/
<Content of source file>
/*[@WIKI end tagname]*/
```

WikiConstants and WikiSamples can then be used in markdown as `{% wikiconstant EMAIL_VERIFICATION_OPTION %}` and `{% wikisample gnsclient %}` respectively.

To get a wiki website running locally, issue:
1. `ant wiki` to automatically generate a json file that contains all WikiConstants and WikiSamples. 
2. Navigate to  `documentation/website` and issue `jekyll serve` after installing jekyll as described [here](https://help.github.com/articles/setting-up-your-github-pages-site-locally-with-jekyll/#step-2-install-jekyll-using-bundler)

More notes:
-----------
1. Blueprint of Wiki pages: https://www.evernote.com/shard/s457/sh/b51275af-fe47-43c5-bb6c-5a8079febebc/3b0da25386b89bbe6d6159ba42be5eb9

iOS translation of GNSClient library
====================================
Translation script and generated files, generated iOS library
Documentation available at https://github.com/MobilityFirst/GNSClients_iOS

Campus Emergency App
====================
Documentation updated at https://github.com/akarthik10/emergency-notifier-app

Campus Emergency Android App
============================
In progress

Campus Emergency Portal
=======================
In progress

Campus Emergency Integration test
=================================
Documentation available at https://github.com/akarthik10/emergency-integration-test