SaaS IAM Connectors and Integrations

1. Introduction

A few years ago, before cloud applications became widespread, most organizations hosted their IT infrastructure and identity solutions on-premises.

IAM solutions relied primarily on local systems, databases, and directories to manage employee identities and access permissions.

As organizations moved towards cloud-based environments, IAM integrations evolved to support cloud applications, REST APIs, and ready-made connectors.

To understand how modern IAM integrations work, we first need to understand the foundational components of an IAM architecture.

2. The Main Components of an IAM Architecture

A traditional IAM implementation consists of three main components:

1. HR System (Identity Source)
2. IAM Solution (Central Identity Management)
3. Directory (Identity and Access Target)

Additional application integrations extend the IAM solution to other business applications.

2.1 HR System (Identity Source)

The HR system is the primary source of employee information within an IAM environment.

It contains information about employees, such as:

* First and last name.
* Employee ID.
* Department.
* Job title.
* Manager.
* Employment status.
* Start and end dates.

The IAM solution uses this information to create and maintain user identities.

There are several ways to integrate an HR system with an IAM solution.

Option 1: CSV Files

The simplest integration method is using a CSV file.

For example:

* Employee information is stored in an Excel spreadsheet.
* The spreadsheet is exported as a CSV file.
* The CSV file is imported into the IAM solution.
* The IAM system processes the employee information and creates or updates identities.

This approach is relatively simple but may require manual imports and additional processes to keep information up to date.

Option 2: SQL Database

A more advanced approach is storing employee information in a SQL database.

The IAM solution can connect to the database using a JDBC (Java Database Connectivity) connector.

JDBC allows the IAM solution to communicate with databases and retrieve employee information.

Example:

* Employee records are stored in a SQL database.
* The IAM solution connects to the database using JDBC.
* Employee information is retrieved.
* User identities are created or updated based on the retrieved information.

Option 3: Dedicated HR Systems

Larger organizations often use dedicated HR platforms to manage employee information.

Examples include:

* Workday.
* Salesforce (when used for relevant employee or business data).

These platforms provide more advanced integration capabilities, such as:

* REST APIs.
* Prebuilt or out-of-the-box connectors.
* Automated data synchronization.

These integration methods allow IAM solutions to retrieve employee information and respond to changes in the HR system.

Key takeaway: The HR system acts as the authoritative source of employee information that drives identity creation and lifecycle management.

2.2 IAM Solution (Central Identity Management)

The IAM solution acts as the central hub for managing identities, roles, and access permissions.

It receives employee information from the HR system and uses that information to manage user identities throughout their lifecycle.

Its responsibilities include:

* Creating user identities.
* Updating user information.
* Assigning roles and entitlements.
* Managing access requests.
* Provisioning accounts.
* Revoking access when necessary.
* Managing identity lifecycle events.

For example, when a new employee joins the organization, the IAM solution receives their information from the HR system and initiates the account provisioning process.

2.3 Directory (Identity and Access Target)

The third major component is the directory, which stores user accounts and identity-related information.

A common example is Microsoft Active Directory (AD).

Active Directory is widely used in traditional on-premises environments to manage:

* User accounts.
* Groups.
* Authentication.
* Device access.
* Access to network resources.

The IAM solution connects to the directory to create accounts and manage permissions.

For example:

1. A new employee joins the organization.
2. The HR system sends the employee information to the IAM solution.
3. The IAM solution creates the employee’s identity.
4. An account is provisioned in Active Directory.
5. The employee is assigned the appropriate groups and permissions.
6. The employee can access authorized company devices and resources.

When an employee changes departments or leaves the organization, the IAM solution can update or disable the corresponding directory account.

Key takeaway: The directory is an important target system where user accounts and access permissions are provisioned.

3. Integrating Additional Applications

Organizations require access to more than just company devices and internal directory resources.

Employees also need access to business applications, such as:

* CRM platforms.
* ERP systems.
* Financial applications.
* Collaboration tools.
* Cloud-based business applications.

This is where additional application integrations become necessary.

IAM solutions commonly integrate with these applications through:

* REST APIs.
* Prebuilt connectors.
* Application-specific integration protocols.

These integrations allow the IAM solution to provision, modify, and revoke user access across multiple applications.

Example

Imagine an employee joins the finance department.

The IAM solution can:

1. Receive employee information from the HR system.
2. Create the employee’s identity.
3. Provision an account in Active Directory.
4. Assign the appropriate directory groups.
5. Create or update accounts in relevant business applications.
6. Assign application permissions based on the employee’s role.

This allows access to be managed centrally instead of manually configuring every application.

4. Traditional IAM Architecture Overview

The following diagram illustrates how the main components communicate.

             HR SYSTEM
        (Source of Employee Data)
                  |
                  |
          CSV / JDBC / REST API
                  |
                  v
            IAM SOLUTION
       (Central Identity Management)
                  |
          -------------------
          |                 |
          v                 v
    DIRECTORY          APPLICATIONS
   (Active Directory)  (Cloud / On-Prem)
          |                 |
          v                 v
     User Accounts      App Accounts
     Groups             Permissions
     Device Access      Entitlements

5. Traditional vs. Modern Cloud-Based IAM Integration

Component	Traditional On-Premises	Modern Cloud-Based
HR System	CSV files and SQL databases	Workday and other cloud HR platforms
Integration	File imports and JDBC	REST APIs and prebuilt connectors
IAM Solution	Locally hosted IAM platform	Cloud-based IAM or IGA platform
Directory	Active Directory	Active Directory and cloud directories
Applications	Internal business applications	SaaS and cloud applications
Provisioning	Local account provisioning	Automated provisioning across cloud and on-premises systems

Modern IAM environments often combine both approaches because many organizations still operate hybrid infrastructures.

6. Key Concepts Summary

Concept	Description
HR System	Primary source of employee information.
IAM Solution	Central platform for managing identities and access.
Directory	Stores user accounts, groups, and identity information.
Active Directory (AD)	Microsoft’s directory service commonly used in on-premises environments.
CSV	File format used to exchange employee information.
SQL	Database technology used to store structured employee data.
JDBC	Technology that allows Java applications to communicate with databases.
REST API	Interface that allows different applications to communicate over HTTP.
Connector	Integration component that enables an IAM solution to communicate with another system.
Provisioning	Creating or updating user accounts and permissions in target systems.
SaaS	Software as a Service; applications hosted and delivered through the cloud.

7. Key Takeaways

1. HR is the identity source: Employee information typically originates from an HR system.
2. IAM is the central hub: It manages identities, roles, entitlements, and access lifecycle processes.
3. Directories are important targets: Active Directory is commonly used to manage user accounts and device access.
4. Different integration methods exist: CSV, JDBC, REST APIs, and prebuilt connectors enable communication between systems.
5. Additional applications require integration: IAM solutions connect to business applications to manage access centrally.
6. Cloud integration has evolved: Modern IAM solutions support SaaS applications and automated API-based integrations.
7. Hybrid environments are common: Organizations can manage both on-premises and cloud-based applications through IAM integrations.

Conclusion

IAM connectors are essential for connecting identity sources, IAM platforms, directories, and business applications.

The HR system provides employee information, the IAM solution manages identities and access, and directories and applications act as targets where accounts and permissions are provisioned.

As organizations adopt cloud-based applications, connectors and REST APIs make it possible to extend centralized identity management beyond traditional on-premises infrastructure.

Remember: The purpose of IAM connectors is to enable different systems to communicate so that identities and access permissions can be managed consistently across the organization.