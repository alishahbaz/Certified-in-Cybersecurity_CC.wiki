### Learning Objectives

* Select access controls that are appropriate in a given scenario.
* Relate access control concepts and processes to given scenarios.
* Compare various physical access controls.
* Describe logical access controls.
* Practice the terminology of access controls and review concepts of access controls.
 

### Key Topics Include

* Security Control Protocols.
* Access Control Strategies.
* User Privilege Administration.


## Security Controls

### What is Security Control?

A **control is a safeguard** or countermeasure designed **to preserve Confidentiality, Integrity and Availability of data**. This, of course, is the CIA Triad.

Access control involves limiting what **objects** can be available to what **subjects**
according to what **rules**. One brief example of a control is a firewall, which is included in a system or network to prevent something from the outside from coming in and disturbing or compromising the environment.
The firewall can also prevent information on the inside from going out into the Web where it could be viewed or accessed by unauthorized individuals


### Controls Overview

It can be argued that access controls are the heart of an information security program.

But in the end, security all comes down to who can get access to organizational assets (buildings, data, systems, etc.) and what they can do when they get access.

Access controls are not just about restricting access to information systems and data, but also about allowing access.

It is about granting the appropriate level of access to authorized personnel and processes and denying access to unauthorized functions or individuals.

### Access is based on three elements:

* Subjects
* Objects 
* Rules

* Subjects
**A subject can be defined as any entity that requests access to assets.** The entity requesting access may be a user, a client, a process, or a program, for example. A subject is the initiator of a request for service; therefore, a subject is referred to as “active."

**Subjects:**
* Is a user, a process, a procedure, a client (or a server), a program, or a device such as an endpoint, workstation, smartphone or removable storage device with onboard firmware.
* Is active: It initiates a request for access to resources or services.
* Requests a service from an object.
* Should have a level of clearance (permissions) that relates to its ability to successfully access services or resources

**Objects:**

**By definition, anything that a subject attempts to access is referred to as an object.**

An object is a device, process, person, user, program, server, client, or other entity that responds to a request for service. Whereas a subject is active in that it initiates a request for a service, an object is passive in that it takes no action until called upon by a subject. When requested, an object will respond to the request it receives, and if the request is wrong, the response will probably not be
what the subject really wanted either.

Note that by definition, objects do not contain their own access control logic. Objects are passive, not active (in access control terms), and must be protected from unauthorized access by some other layers of functionality in the system, such as the integrated identity and access
management system

An object has an owner, and the owner has the right to determine who or what should be allowed access to their object. Quite often the rules of access are recorded in a rule base or access control list.
An object:
* Is a building, a computer, a file, a database, a printer or scanner, a server, a communications resource, a block of memory, an input/output port, a person, a software task, a thread, or a process.
* Is anything that provides service to a user.
* Is passive.
* Responds to a request.
* May have a classification

**Rules:**

**An access rule is an instruction developed to allow or deny access to an object by comparing the validated identity of the subject to an
access control list.**

One example of a rule is a firewall access control list. By default, firewalls deny access from any address to any address, on any port. For a firewall to be useful, however, it needs more rules. A rule might be added to allow access from the inside network to the outside network.
Here we are describing a rule that allows access to the object “outside network” by the subject having the address “inside network.” In another example, when a user (subject) attempts to access a file (object), a rule validates the level of access, if any, the user should have to that file.

To do this, the rule will contain or reference a set of attributes that define what level of access has been determined to be appropriate.
A rule can:
* Compare multiple attributes to determine appropriate access.
* Allow access to an object.
* Define how much access is allowed.
* Deny access to an object.
* Apply time-based access


### Defence in Depth

All-access permissions includes access to buildings, server rooms, networks, applications and utilities. These are all
implementations of **access control** and are part of a **layered defense strategy, also known as defense in depth**, developed by an organization.

Defense in depth describes an information security strategy that integrates people, technology, and operations capabilities to
establish variable barriers across multiple layers and missions of the organization.

It applies multiple countermeasures in a layered fashion to fulfill security objectives. Defense in depth should be implemented to prevent or deter a cyberattack, but it cannot guarantee that an attack will not occur.

A technical example of defense in depth, in which multiple layers of technical controls are implemented, is when a username and
password are required for logging in to an account, followed by a code sent to the user’s phone to verify their identity. This is
a form of multi-factor authentication using methods on two layers: something you have and something you know. The combination of the two layers is much more difficult for an adversary to obtain than either of the authentication codes individually.

Another example of multiple technical layers is when additional firewalls are used to separate untrusted networks with differing security requirements, such as the internet from trusted networks that house servers with sensitive data in the organization


When a company has information at multiple sensitivity levels, it might require the network traffic to be validated by rules on more than one firewall, with the most sensitive information being stored behind multiple firewalls


For a non-technical example, consider the multiple layers of access required to get to the actual data in a data center. First, a lock
on the door provides a physical barrier to access the data storage devices. Second, a technical access rule prevents access to the data via the network. Finally, a policy or administrative control defines the rules that assign access to authorized individuals

* Physical Controls ( Tangible Controls)
* Logical/Technical Controls ( Passwords/Programming to limit access)
* Administrative Controls ( Policies and Procedures)
* Assets


### Examples of Least Privilege

To preserve the confidentiality of information and ensure that it is only available to personnel who are authorized to see it, we use privileged access management, which is based on the principle of least privilege. That means each user is granted access to only the
items they need and nothing further


**For example, only individuals working in billing will be allowed to view consumer financial data, and even fewer individuals will have**
**the authority to change or delete that data.**


This maintains confidentiality and integrity while also allowing availability by providing administrative access with
an appropriate password or sign-on that proves the user has the appropriate permissions to access that data. 

Sometimes it is necessary to allow users to access the information via a temporary or limited access, for instance, for a specific time period or just within normal business hours


Or access rules can limit the fields that the individuals can have access to. One example is a healthcare environment. Some workers might have access to patient data but not their medical data. Individual doctors might have access only to data related to their own patients. In some cases, this is regulated by law, such as HIPAA in the United States, and by specific privacy laws in other countries.

Systems often monitor access to private information, and if logs indicate that someone has attempted to access a database without the proper permissions, that will automatically trigger an alarm. The security administrator will then record the incident and alert the appropriate people to take action.

**The more critical information a person has access to, the greater the security should be around that access. They should definitely have multi-factor authentication, for example.**


### Logical Access Controls

****What are Logical Access Controls?
**These types of electronic tools limit who can get logical access to an asset, even if the person already has physical access.**

Whereas physical access controls are tangible methods or mechanisms that limit someone from getting access to an area or asset, logical access controls are electronic methods that limit someone from getting access to systems, and sometimes even to tangible assets or areas.
Types of logical access controls include:
* Passwords
* Biometrics (implemented on a system, such as a smartphone or laptop)
* Badge/token readers connected to a system


### Controls and Risks

**A control serves to reduce the risk according to where it falls within the risk tolerance of the individual or organization.**

* A physical control would be a seat belt.

* An administrative control would be a law requiring the use of the seatbelt.

* These controls together serve to reduce the risk of driving to a degree that is acceptable to the driver and to society



Another non-technical example is that of a tall bookshelf. Because there is a risk of a tall bookshelf toppling over and possibly hurting someone, local building codes or regulations might require bookshelves to be secured to a wall using a strap or a bracket.

In this case, the risk is the injury to people. An administrative control is the building code, and the actual attachment of the
shelf to the wall is the physical control. Both administrative and physical controls work together to mitigate the risk


### Controls Assessments
Risk reduction depends on the
effectiveness of the control. It must
apply to the current situation and
adapt to a changing environment


**Consider a scenario where**
**part of an office building is**
**being re-purposed for use**
**as a secure storage facility.**
**Due to the previous use of**
**the area, there are 5 doors**
**which must be secured before**
**confidential files can be**
**stored there. When securing**
**a physical location, there are**
**several things to consider.**


To keep the information the most secure,
it might be recommended to install
biometric scanners on all doors. A site
assessment will determine if all five doors
need biometric scanners, or if only one or
two doors need scanners. The remaining
doors could be permanently secured, or
if the budget permits, the doors could be
removed and replaced with a permanent
wall. Most importantly, the cost of
implementing the controls must align with
the value of what is being protected.

**If multiple doors secured by biometric**
**locks are not necessary, and the**
**access to the area does not need to**
**be audited, perhaps a simple deadbolt**
**lock on all of the doors will provide**
**the correct level of control.**


### Role-Based Access Control

Role-based access control works well in an environment with high staff turnover and multiple personnel with similar access requirements.

**Role-Based Access Control (RBAC) in the Workplace**

Privilege creep (or permissions creep) is the term which refers to someone inheriting expanded permissions that are not appropriate for their role in RBAC.

Role-based access control
provides each worker
privileges based on what role
they have in the organization.
Only Human Resources has access
to personnel files, for example; only
Finance has access to bank accounts;
each manager has access to their
own direct reports and their own
department. Very high-level system
administrators may have access
to everything; new employees
would have very limited access, the
minimum required to do their jobs

Monitoring these role-based
permissions is important because if one
person’s permissions are expanded for
a specific reason—say, a junior worker’s
permissions might be expanded so they
can temporarily act as the department
manager—but their permissions aren’t
changed back when the new manager is
hired, then the next person to come in
at that junior level might inherit those
permissions when it is not appropriate
for them to have them. This is called
privilege creep or permissions creep

Having multiple roles with different
combinations of permissions can
require close monitoring to make sure
everyone has the access they need to
do their jobs and nothing more. In this
world where jobs are ever-changing,
this can sometimes be a challenge to
keep track of, especially with extremely
granular roles and permissions

Upon hiring or changing roles, a best
practice is to not copy user profiles
to new users. It is recommended that
standard roles are established, and
new users are created based on those
standards rather than an actual user.
That way, new employees start with the
appropriate roles and permissions.


### Privileged Access Management

**Privileged access**
**management provides the**
**first and perhaps most**
**familiar use case. Consider**
**a human user identity that**
**is granted various create,**
**read, update, and delete**
**privileges on a database.**


Without privileged access management, the
system’s access control would have those
privileges assigned to the administrative
user in a static way, effectively “on” 24
hours a day, every day. Security would
be dependent upon the login process to
prevent misuse of that identity. Just-in-
time privileged access management, by
contrast, includes role-based specific
subsets of privileges that only become
active in real time when the identity is
requesting the use of a resource or service

**This scenario illustrates why privileged**
**access management is important:**

ABC, Inc., has a small IT department that
is responsible for user provisioning and
administering systems. To save time, the
IT department employees added their IDs
to the Domain Admins group, effectively
giving them access to everything within
the Windows server and workstation
environment. While reviewing an invoice
that was received via email, they opened
an email with a malicious attachment
that initiated a ransomware attack.

Since they are using Domain Admin privileges,
the ransomware was able to encrypt all
the files on all servers and workstations. A
privileged access management solution
could limit the damage done by this
ransomware if the administrator privileges
are only used when performing a function
requiring that level of access. Routine
operations, such as daily email tasks, are
done without a higher level of access.


## Privileged Accounts

**Privileged accounts are those with**
**permissions beyond those of normal users,**
**such as managers and administrators.**


Broadly speaking, these accounts have elevated privileges and are used by many different classes of users, including:
* Systems administrators, who have the
principal responsibilities for operating
systems, applications deployment,
and performance management.

* Help desk or IT support staff, who
often need to view or manipulate
endpoints, server, and applications
platforms by using privileged
or restricted operations.

* Security analysts, who may
require rapid access to the
entire IT infrastructure, systems,
endpoints, and data environment
of the organization

Other classes of privileged user accounts
may be created on a per-client or per-
project basis, to allow a member of that
project or client service team to have
greater control over data and applications.
These few examples indicate that
organizations often need to delegate
the capability to manage and protect
information assets to various managers,
supervisors, leadership, or support
staff with differing levels of authority
and responsibility. This delegation, of
course, should be contingent upon
trustworthiness, since misuse or abuse
of these privileges could lead to harm for
the organization and its stakeholders


**Typical measures used for moderating the potential for elevated risks from misuse or abuse of privileged accounts include the following:**

* More extensive and detailed logging than
regular user accounts. The record of
privileged actions is vitally important
as both a deterrent (for privileged
account holders that might be tempted
to engage in untoward activity) and
an administrative control (the logs
can be audited and reviewed to detect
and respond to malicious activity).
Other classes of privileged user accounts
may be created on a per-client or per-
project basis, to allow a member of that
project or client service team to have
greater control over data and applications.
These few examples indicate that
organizations often need to delegate
the capability to manage and protect
information assets to various managers,
supervisors, leadership, or support
staff with differing levels of authority
and responsibility. This delegation, of
course, should be contingent upon
trustworthiness, since misuse or abuse
of these privileges could lead to harm for
the organization and its stakeholders.

* More stringent access control than regular
user accounts. Even non-privileged users
should be required to use MFA methods
to gain access to organizational systems
and networks. Privileged users—or more
accurately, highly trusted users with
access to privileged accounts—should
be required to go through additional or
more rigorous authentication prior to
gaining those privileges. Just-in-time
identity should also be considered a way
to restrict the use of these privileges
to specific tasks and the times at
which the user is executing them.

* Deeper trust verification than regular
user accounts. Privileged account
holders should be subject to more
detailed background checks, stricter
non-disclosure agreements and
acceptable use policies, and be willing
to be subject to financial investigation.
Periodic or event-triggered updates
to these background checks may
also be in order, depending on
the nature of the organization’s
activities and the risks it faces.

* More auditing than regular user accounts.
Privileged account activity should be
monitored and audited at a greater
rate and extent than regular usage


**Explore Privileged Access Management Further**

Consider the Help Desk role. In order to
provide the level of service customers
demand, it may be necessary for Help Desk
personnel to reset passwords and unlock
user accounts. In a Windows environment,
this typically requires “domain admin”
privileges. However, these two permissions
can be granted alone, giving the Help
Desk personnel a way to reset passwords
without giving them access to everything in
the Windows domain, such as adding new
users or changing a user’s information.

These two actions should be logged and
audited on a regular basis to ensure that
any password resets were requested
by the end user. This can be done by
automatically generating a daily list of
password resets to be compared to Help
Desk tickets. This scenario allows the
Help Desk personnel to resolve password-
related issues on the first call while
doing so in a safe and secure manner

## Monitoring

The use of physical access controls,
monitoring personnel and equipment
entering and leaving, and auditing and
logging all physical events are primary
elements in maintaining overall
organizational security

**Monitoring Examples**

**Cameras** are normally integrated into the
overall security program and centrally
monitored. Cameras provide a flexible
method of surveillance and monitoring.
They can be a deterrent to criminal activity,
can detect activities if combined with
other sensors and, if recorded, can provide
evidence after the activity. They are often
used in locations where access is difficult
or there is a need for a forensic record.
While cameras provide one tool for
monitoring the external perimeter of
facilities, other technologies augment
their detection capabilities

A variety of motion sensor technologies
can be effective in exterior locations. These
include infrared, microwave, and lasers
trained on tuned receivers. Other sensors
can be integrated into doors, gates, and
turnstiles, and strain-sensitive cables
and other vibration sensors can detect if
someone attempts to scale a fence. Proper
integration of exterior or perimeter sensors
will alert an organization to any intruders
attempting to gain access across open
space or attempting to breach the fence line.

**Logs**

This section will concentrate on the
use of physical logs, such as a sign-in
sheet maintained by a security guard,
or even a log created by an electronic
system that manages physical access.
A log is a record of events that have
occurred. Physical security logs are
essential to support business requirements.
They should capture and retain information
as long as necessary for legal or business
reasons. Because logs may be needed to
prove compliance with regulations and
assist in a forensic investigation, the logs
must be protected from manipulation.
Logs may also contain sensitive data
about customers or users and should be
protected from unauthorized disclosure.
The organization should have a policy
to review logs regularly as part of their
organization’s security program.

As part of the organization’s log
processes, guidelines for log retention
must be established and followed. If the
organizational policy states to retain
standard log files for only six months,
that is all the organization should have.
A log anomaly is anything out of the
ordinary. Identifying log anomalies is often
the first step in identifying security-related
issues, both during an audit and during
routine monitoring. Some anomalies will
be glaringly obvious: for example, gaps
in date/time stamps or account lockouts.
Others will be harder to detect, such
as someone trying to write data to a
protected directory. Although it may seem
that logging everything to avoid missing
any important data is the best approach,
most organizations would soon drown
under the amount of data collected.

Business and legal requirements for log
retention will vary among economies,
countries, and industries. Some businesses
will have no requirements for data retention.
Others are mandated by the nature of their
business or by business partners to comply
with certain retention data. For example,
the Payment Card Industry Data Security
Standard (PCI DSS) requires that businesses
retain one year of log data in support of
PCI. Some federal regulations include
requirements for data retention as well.

If a business has no business or legal
requirements to retain log data, how
long should the organization keep it? The
first people to ask should be the legal
department. Most legal departments
have very specific guidelines for data
retention, and those guidelines may
drive the log retention policy.
Monitoring


**Alarm systems **are commonly found
on doors and windows in homes and
office buildings. In their simplest
form, they are designed to alert the
appropriate personnel when a door
or window is opened unexpectedly.
For example, an employee may enter a code
and/or swipe a badge to open a door, and
that action would not trigger an alarm.
Alternatively, if that same door was opened
by brute force without someone entering
the correct code or using an authorized
badge, an alarm would be activated

Another alarm system is a fire alarm,
which may be activated by heat or smoke
at a sensor and will likely sound an audible
warning to protect human lives in the
vicinity. It will likely also contact local
response personnel such as the closest
fire department.
Finally, another common type of alarm
system is a panic button. Once activated,
a panic button will alert the appropriate
police or security personnel

**Security guards** are an effective physical
security control. No matter what form of
physical access control is used, a security
guard or other monitoring system will
discourage a person from masquerading
as someone else or following closely on the
heels of another to gain access.

This helps prevent theft and abuse of
equipment or information.
Monitoring
Examples
Business and legal requirements for log
retention will vary among economies,
countries, and industries. Some businesses
will have no requirements for data retention.
Others are mandated by the nature of their
business or by business partners to comply
with certain retention data. For example,
the Payment Card Industry Data Security
Standard (PCI DSS) requires that businesses
retain one year of log data in support of
PCI. Some federal regulations include
requirements for data retention as well.
If a business has no business or legal
requirements to retain log data, how
long should the organization keep it? The
first people to ask should be the legal
department. Most legal departments
have very specific guidelines for data
retention, and those guidelines may
drive the log retention policy.
Monitoring.


