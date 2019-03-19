## Installation of Apiman on WildFly Server

**Step 1.** To install an apiman, execute the following command:

`mkdir ~/apiman-1.2.9.Final`

`cd ~/apiman-1.2.9.Final`

`curl`

`http://download.jboss.org/wildfly/10.1.0.Final/wildfly-10.1.0.Final.zip`

 `-o wildfly-10.1.0.Final.zip`

`curl`

`http://downloads.jboss.org/apiman/1.2.9.Final/apiman-distrowildfly`

`10-1.2.9.Final-overlay.zip -o`

`apiman-distro-wildfly10-1.2.9.Finaloverlay.zip`

`unzip wildfly-10.1.0.Final.zip`

`unzip -o apiman-distro-wildfly10-1.2.9.Final-overlay.zip -d`

 `wildfly-10.1.0.Final`

**Step 2****.** To create a new server user, navigate to this directory:

`cd apiman-1.2.9.Final/wildfly-10.1.0.Final/bin`

**Step 3.** To execute the script:

`./add-user.sh`

**Step 4.** Select Management User

_**(NOTE: There are two types of users: Management User (mgmt-users.properties) and Application User (application-users.properties)**_

**Step 5.** After you define a username and password, you can safely take the default
values.

**Step 6.** Navigate back to the directory in which you installed the server to start the WildFly Server and execute these commands.

`cd apiman-1.2.9.Final/wildfly-10.1.0.Final`

`./bin/standalone.sh -c standalone-apiman.xml`

**Step 7.** When the server runs, you will find the following messages:

`"apiman-gateway.war")23:28:49,091 INFO [org.jboss.as] (Controller Boot Thread) WFLYSRV0060: Http management interface listening on http://127.0.0.1:9990/management`

`23:28:49,091 INFO [org.jboss.as] (Controller Boot Thread)`
`WFLYSRV0051:`

`Admin console listening on http://127.0.0.1:9990 23:28:49,091 INFO [org.jboss.as] (Controller Boot Thread) WFLYSRV0025:`

`WildFly Full 10.1.0.Final (WildFly Core 2.0.10.Final) started in`
`11891ms - `

`Started 1131 of 1543 services (616 services are lazy, passive or`
`on-demand)`