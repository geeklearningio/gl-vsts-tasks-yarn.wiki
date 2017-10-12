# Angular and Ember CLI

**Issue [#17](https://github.com/geeklearningio/gl-vsts-tasks-yarn/issues/17)**

We noticed that yarn tends to hang when it is running in a nested process on windows running node 5.x or node 6.x

**Mitigation**

There are two ways to mitigate this issue:
* Switch to a Linux based build agent
* Upgrade to node 8.x using Node Tool Installer Task