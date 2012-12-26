I had attended a workshop on Oracle Tuxedo (from BEA now Oracle) last week and made some notes from it. Coming from a non-mainframe background, I could not grasp the intricate details on JCL Jobs etc but was able to understand legacy modernization from a replatforming perspective. The key tasks as I understand in replatforming are:

1. Analysis of the existing legacy application source code e.g. COBOL, C
2. Recompiling the source code for the target platform e.g. Red Hat Enterprise Linux
3. Migrating associated Jobs (e.g. JCL Jobs) to Shell scripts
4. Migrating database tables (e.g. DB2) to Oracle or an open database
5. Migrating UI screens
6. Deploying on the Tuxedo runtime
7. Running the app

Oracle Tuxedo provides a Workbench - a set of programs to perform the above tasks. There is no GUI available in the Workbench hence performing the above tasks means fiddling with scripts, which is not very intuitive. A GUI (Eclipse/JDeveloper-based) would make this a very compelling choice for organizations looking at modernizing their assets and moving away from mainframes.