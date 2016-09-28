# tango-controls migration from Sourceforge SVN to Github status

## Introduction
[tango-cs](https://sourceforge.net/projects/tango-cs) and [tango-ds](https://sourceforge.net/projects/tango-ds) Sourceforge projects are currently being moved to GitHub under the [tango-controls GitHub organization](https://github.com/tango-controls).
This page will present the current status of the migration.

## Migration status
### tango-cs
The following table will present the current status of the migration of the main tango kernel projects (from [tango-cs](https://sourceforge.net/projects/tango-cs) Sourceforge project).

| **svn directory** | **source code migration status** | **tickets migration status** | ** Commits on Sourceforge ** |
| --- | --- | --- | --- |
|distrib/source|migration in progress to https://github.com/tango-controls/TangoSourceDistribution|tickets not yet migrated|Allowed until next Tango release but all Sourceforge SVN commits shall be duplicated in Github. A warning message is displayed during svn commits.|
|api/cpp/log4tango|migrated to https://github.com/tango-controls/cppTango|tickets migrated|Allowed until next Tango release but all Sourceforge SVN commits shall be duplicated in Github. A warning message is displayed during svn commits.|
|api/cpp/cpp_test_suite|migrated to https://github.com/tango-controls/cppTango|tickets migrated|Allowed until next Tango release but all Sourceforge SVN commits shall be duplicated in Github. A warning message is displayed during svn commits.|
|api/cpp/cppapi|migrated to https://github.com/tango-controls/cppTango|tickets migrated|Allowed until next Tango release but all Sourceforge SVN commits shall be duplicated in Github. A warning message is displayed during svn commits.|
|api/cpp/cpp_test_ds|migrated to https://github.com/tango-controls/cppTango|tickets migrated|Allowed until next Tango release but all Sourceforge SVN commits shall be duplicated in Github. A warning message is displayed during svn commits.|
|classes/cpp/TangoTest|migrated to https://github.com/tango-controls/TangoTest|tickets not yet migrated|commits should probably be forbidden on svn (To be done)|
|api/java/client/tangorb|migrated to https://github.com/tango-controls/JTango|tickets not yet migrated|commits should probably be forbidden on svn (To be done)|
|classes/cpp/dbase|migrated to https://github.com/tango-controls/TangoDatabase|tickets not yet migrated|commits should probably be forbidden on svn (To be done)|
|classes/cpp/TangoAccessControl|migrated to https://github.com/tango-controls/TangoAccessControl|tickets not yet migrated|commits should probably be forbidden on svn (To be done)|
|classes/cpp/TangoAccessControl/AbstractClasses/AccessControl|migrated to https://github.com/tango-controls/TangoAccessControl|tickets not yet migrated|commits should probably be forbidden on svn (To be done)|
|idl|migrated to https://github.com/tango-controls/Tango-idl|tickets not yet migrated|commits should probably be forbidden on svn (To be done)|
|share/fandango|migrated to https://github.com/tango-controls/fandango|tickets not yet migrated|commits are forbidden on svn|
|bindings/PyTango|Github ownership transfer needed|tickets not yet migrated(Needed?)|
|gui/tgraphicsplot|Infos needed|tickets not yet migrated|
|gui/qtango|Infos needed|tickets not yet migrated|
|gui/qdddplot|Infos needed|tickets not yet migrated|
|gui/tau|Infos needed|tickets not yet migrated|
|gui/qgraphicsplot|Infos needed|tickets not yet migrated|
|gui/taurus|Infos needed|tickets not yet migrated|
|gui/atk|Infos needed|tickets not yet migrated|
|gui/qwt5-qt5|Infos needed|tickets not yet migrated|
|distrib/debian|will not be migrated|Not applicable|
|api/java/client/web/client|Infos needed|tickets not yet migrated|
|api/java/client/web/common|Infos needed|tickets not yet migrated|
|api/java/client/web/server|Infos needed|tickets not yet migrated|
|api/java/client/JTangoClientLang|Infos needed|tickets not yet migrated|
|api/java/common/JTangoParent|Infos needed|tickets not yet migrated|
|api/java/common/JTangoCommons|Infos needed|tickets not yet migrated|
|api/java/common/IDL|Infos needed|tickets not yet migrated|
|api/java/server/JTangoServer|Infos needed|tickets not yet migrated|
|api/java/server/TestDevice|Infos needed|tickets not yet migrated|
|api/java/server/JTangoServerLang|Infos needed|tickets not yet migrated|
|doc/guidelines|Infos needed|tickets not yet migrated|
|doc/manual|Infos needed|tickets not yet migrated|
|archiving/tool/XmlReaderCDMA|Infos needed|tickets not yet migrated|
|archiving/tool/snap/bensikinArchivingGUI|Infos needed|tickets not yet migrated|
|archiving/tool/ArchivingPluginCDMA|Infos needed|tickets not yet migrated|
|archiving/tool/AlarmArchivingGUI|Infos needed|tickets not yet migrated|
|archiving/tool/common/sgadArchivingGUI|Infos needed|tickets not yet migrated|
|archiving/tool/common/commonArchivingGUI|Infos needed|tickets not yet migrated|
|archiving/tool/PyTangoArchiving|Infos needed|tickets not yet migrated|
|archiving/tool/hdbtdb/mamboArchivingGUI|Infos needed|tickets not yet migrated|
|archiving/api/AlarmArchivingApi|Infos needed|tickets not yet migrated|
|archiving/api/hdbtdbArchivingApi|Infos needed|tickets not yet migrated|
|archiving/api/snapArchivingApi|Infos needed|tickets not yet migrated|
|archiving/api/commonArchivingApi|Infos needed|tickets not yet migrated|
|archiving/hdb++/libhdb++|Infos needed|no ticket to migrate|
|archiving/hdb++/gui/jhdbviewer|Infos needed|no ticket to migrate|
|archiving/hdb++/gui/java-configurator|Infos needed|no ticket to migrate|
|archiving/hdb++/hdbextractor/cpp|Infos needed|no ticket to migrate|
|archiving/hdb++/hdbextractor/java|Infos needed|no ticket to migrate|
|archiving/hdb++/doc/hdb++-design-guidelines|Infos needed|no ticket to migrate|
|archiving/hdb++/doc/meetings/2014.09.19|Infos needed|no ticket to migrate|
|archiving/hdb++/hdb++cm|Infos needed|no ticket to migrate|
|archiving/hdb++/libhdbmysql|Infos needed|no ticket to migrate|
|archiving/hdb++/libhdb++cassandra|Infos needed|no ticket to migrate|
|archiving/hdb++/libhdb++mysql|Infos needed|no ticket to migrate|
|archiving/hdb++/hdb++es|Infos needed|no ticket to migrate|
|archiving/server/hdbtdbArchivingServers|Infos needed|tickets not yet migrated|
|archiving/server/AutomaticLongTermTDB|Infos needed|tickets not yet migrated|
|archiving/server/snapArchivingServers|Infos needed|tickets not yet migrated|
|archiving/server/AlarmArchivingServers|Infos needed|tickets not yet migrated|
|archiving/server/HDBTDBArchivingWatcher|Infos needed|tickets not yet migrated|
|tools/test|Infos needed|tickets not yet migrated|
|tools/notifd2db|will not be migrated|Not applicable|
|tools/vacca|Infos needed|tickets not yet migrated|
|tools/astor|Infos needed|tickets not yet migrated|
|tools/weblauncher|Infos needed|tickets not yet migrated|
|tools/atktuning|Infos needed|tickets not yet migrated|
|tools/panels|Infos needed|tickets not yet migrated|
|tools/tango_admin|Infos needed|tickets not yet migrated|
|tools/classes2www|Infos needed|tickets not yet migrated|
|tools/pysynoptictree|Infos needed|tickets not yet migrated|
|tools/jive|Infos needed|tickets not yet migrated|
|tools/atkpanel|Infos needed|tickets not yet migrated|
|tools/tool_panels|Infos needed|tickets not yet migrated|
|tools/pogo|Infos needed|tickets not yet migrated|
|tools/pogo/pogo6|Infos needed|tickets not yet migrated|
|tools/logviewer|Infos needed|tickets not yet migrated|
|tools/devicetree|Infos needed|tickets not yet migrated|
|classes/cpp/starter|Infos needed|tickets not yet migrated|
|share/workbench|Infos needed|tickets not yet migrated|
|share/yat|Infos needed|tickets not yet migrated|
|share/nexuscpp|Infos needed|tickets not yet migrated|
|share/weblauncher|Infos needed|tickets not yet migrated|
|share/imagej|Infos needed|tickets not yet migrated|
|share/synoptictree|Infos needed|tickets not yet migrated|
|share/yat4tango
|share/nexus4tango
|bindings/igorpro
|bindings/c_binding
|bindings/matlab
|bindings/labview