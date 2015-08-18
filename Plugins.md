### Plugin legend

*  + - tests on 10 and 11 versions exist in CI job
*  x - plugin does not need tests / CI job
*  t - there are some tasks for plugin
*  * - high priority for the plugin

| Plugin                                                                       | CI Job           | Website        | Notes |
|------------------------------------------------------------------------------|------------------|----------------|-------|
| x [bulk-export](https://github.com/dbmaster/bulk-export)                       | |
| + [contact-links](https://github.com/dbmaster/contact-links)                   | [CI Job](http://ci.branegy.com/view/Plugins/job/plugins~contact-links/) | [Website](https://www.dbmaster.io/plugins/contact-links) 1.2.0 |
| t [database-sync](https://github.com/dbmaster/database-sync)                   | | | Slava: Need smtp parameters and two sample emails
| t [data-diff](https://github.com/dbmaster/data-diff)                           | [CI Job](http://ci.branegy.com/view/Plugins/job/plugins~data-diff/) | [Website](https://www.dbmaster.io/plugins/data-diff) 1.2.0 | Vitaly: Add one simple test that compares chinook dbs
| + [data-export](https://github.com/dbmaster/data-export)                       | [CI Job](http://ci.branegy.com/view/Plugins/job/plugins~data-export/)| [Website](https://www.dbmaster.io/plugins/data-export) 1.1.0 | 
| + [data-search](https://github.com/dbmaster/data-search)                       | [CI Job](http://ci.branegy.com/view/Plugins/job/plugins~data-search/) | [Website](https://www.dbmaster.io/plugins/data-search) 1.3.0 |
| x [data-tracker](https://github.com/dbmaster/data-tracker)                     | | | Library without tools
| t * [db-best-practices] (https://github.com/dbmaster/db-best-practices)          | [CI Job] (http://ci.branegy.com/view/Plugins/job/plugins~db-best-practices/) |  | Slava: find out why job fails
| + [db-landscape] (https://github.com/dbmaster/db-landscape)                    | [CI Job] (http://ci.branegy.com/view/Plugins/job/plugins~db-landscape/) | [Website](https://www.dbmaster.io/plugins/db-landscape) 0.1.0 |
| [dbmaster-api](https://github.com/dbmaster/dbmaster-api)                     | [CI job](http://ci.branegy.com/view/Plugins/job/plugins-dbmaster-api) | | **Maintained in the SUBVERSION**. Should be published. Do we need a CI job for dbmaster-api? |
| [dbmaster-root](https://github.com/dbmaster/dbmaster-root)                   | | | **Maintained in the SUBVERSION**. Should be published |
| [dbmaster-sync](https://github.com/dbmaster/dbmaster-sync)                   | | | Merge into dbmaster-tools |
| * [dbmaster-tools](https://github.com/dbmaster/dbmaster-tools)                 |
| [db-mover](https://github.com/dbmaster/db-mover)                             | |
| [db-query](https://github.com/dbmaster/db-query)                             | [CI Job](http://ci.branegy.com/view/Plugins/job/plugins~db-query/) | [Website](https://www.dbmaster.io/plugins/db-query) 1.4.0 |
| [db-script-user](https://github.com/dbmaster/db-script-user)                 | |
| * [detached-file-search](https://github.com/dbmaster/detached-file-search)     | |
| [dictionary-import](https://github.com/dbmaster/dictionary-import)           | | | TODO: Test export / import |
| [inventory-applications](https://github.com/dbmaster/inventory-applications) | |
| [inventory-databases](https://github.com/dbmaster/inventory-databases)       | |
| [inventory-import](https://github.com/dbmaster/inventory-import)             | |
| [job-history](https://github.com/dbmaster/job-history)                       | [**HOLD CI JOB**] |
| * [job-list](https://github.com/dbmaster/job-list)                             | | 
| [ldap-tools](https://github.com/dbmaster/ldap-tools)                         | | | **DEPRECATED**
| [login-audit](https://github.com/dbmaster/login-audit)                       | [**HOLD CI JOB**] |
| [load-tester](https://github.com/dbmaster/load-tester)                       | | |
| [model-export](https://github.com/dbmaster/model-export)                     | | [Website](https://www.dbmaster.io/plugins/model-export) 0.0.2 | Add a button, made embedded | 
| [permission-report](https://github.com/dbmaster/permission-report)           | [CI Job](http://ci.branegy.com/view/Plugins/job/plugins~permission-report/) |
| [schema-diff](https://github.com/dbmaster/schema-diff)                       | |
| [schema-diff-test](https://github.com/dbmaster/schema-diff-test)             | | | Should be merged into schema-diff |
| [script-runner](https://github.com/dbmaster/script-runner)                   | |
| + [sqlserver-server-info](https://github.com/dbmaster/sqlserver-server-info)   | [CI Job](http://ci.branegy.com/view/Plugins/job/plugins~sqlserver-server-info/) |
| * [sqlserver-space-info](https://github.com/dbmaster/sqlserver-space-info)     | [CI Job](http://ci.branegy.com/view/Plugins/job/plugins~sqlserver-space-info/) |
| [table-size](https://github.com/dbmaster/table-size)                         | [**HOLD CI JOB**] |
| [view-tester](https://github.com/dbmaster/view-tester)                       | | [Website](https://www.dbmaster.io/plugins/view-tester) 1.1.0 |
| * [wmi-query](https://github.com/dbmaster/wmi-query)                           | | [Website](https://www.dbmaster.io/plugins/wmi-query) 0.3.0 |
| [Application Ownership] | |
| [Contact Importer] | | | Should be merged into inventory-import |