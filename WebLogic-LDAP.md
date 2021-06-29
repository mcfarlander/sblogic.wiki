There is an free on-line LDAP server that can be used for testing with. Launch the server and set the parameters with the connection information. See the screen captures for configuration examples, ldap_step_1.png, ldap_step_2.png and ldap_step_3.png.

Open LDAP service:
https://www.forumsys.com/tutorials/integration-how-to/ldap/online-ldap-test-server/

LDAP Server Information (read-only access):

Server: ldap.forumsys.com  
Port: 389

Bind DN: cn=read-only-admin,dc=example,dc=com
Bind Password: password

All user passwords are password.

You may also bind to individual Users (uid) or the two Groups (ou) that include:

ou=mathematicians,dc=example,dc=com

riemann
gauss
euler
euclid

ou=scientists,dc=example,dc=com

einstein
newton
galieleo
tesla

WebLogic configuration instructions:
https://docs.oracle.com/en/middleware/enterprise-data-quality/12.2.1.3/secure/configuring-weblogic-use-ldap.html#GUID-E64A4A4E-C1ED-4ACE-A936-DFF2CDD9C9E7
