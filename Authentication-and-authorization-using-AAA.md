# Authentication, Authorization, and Accounting
* AAA is a framework for configuring three different security functions.
  * Authentication is the process of providing and verifying an identity.
    * May involve providing:
      * Something you know (a password)
      * Something you have (a key or token)
      * Something you are (your fingerprint)
  * Authorization enforces a policy
    * Enforcing privileges, level of access, scope, etc
  * Accounting is the process of tracking and recording activities
    * What and when something happened, like an audit log.

***

*  AAA can be directly deployed on Network devices (Eg. router, switches, and firewalls) however this is not scalable past a small network.
  * The administrator would need to modify the AAA configuration on each device when changes need to be made.

## Centralized AAA

* In Centralized AAA, a client device (router, switch, etc) performs AAA with a RADIUS / TACACS+ server.

## Radius VS TACACS+

  * RADIUS' primary purpose is to provide and control network access.
  * TACACS' primary purpose is to provide and control administration / management of network devices.

* Modern versions of RADIUS use UDP port 1812 for Authentication and Authorization, while using UDP port 1813 for Accounting.
  * Older versions of RADIUS use UDP port 1645 for Authentication and Authorization, while using UDP port 1646 for Accounting.
* TACACS+ uses TCP port 49 for AAA communication.

* RADIUS uses a pre-shared key / password for security while TACACS+ encrypts the entire traffic payload.

* RADIUS is designed to combine Authentication with Authorization, while TACACS separates all AAA functions.
  * Essentially when receiving a reply for RADIUS traffic, you will receive both Authentication and Authorization information.
  * With TACACS+, starting a session for Authentication, you may receive Authorization traffic later after the first Authentication reply, which does not occur with RADIUS.


* RADIUS is an industry standard created by the IETF and supports the EAP protocol.
* TACACS+ is a Cisco-proprietary protocol and does not support the EAP protocol.

