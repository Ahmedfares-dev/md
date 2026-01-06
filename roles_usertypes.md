# Madar Platform - User Roles & Types Guide

## Document Purpose

This guide provides a comprehensive overview of the different types of users in the Madar platform and the roles they can have. It serves as a reference for understanding who can do what within the system.

---

## Table of Contents

1. [Understanding User Types vs Roles](#understanding-user-types-vs-roles)
2. [User Types Overview](#user-types-overview)
3. [User Roles Overview](#user-roles-overview)
4. [Detailed User Type Descriptions](#detailed-user-type-descriptions)
5. [Role Descriptions](#role-descriptions)
6. [User Type and Role Relationships](#user-type-and-role-relationships)
7. [Shipment Lifecycle Actions by User](#shipment-lifecycle-actions-by-user)
8. [Quick Reference Tables](#quick-reference-tables)

---

## Understanding User Types vs Roles

### What is a User Type?

A **User Type** defines the primary category or identity of a user in the system. Think of it as "who you are" in the platform. Each user has exactly one user type that determines their fundamental relationship with the platform.

**Example:** A person working for a transportation company would have the "Fleet" user type.

### What is a Role?

A **Role** defines the specific permissions and capabilities a user has within their user type. Think of it as "what you can do" in the platform. A user can have one or more roles that grant them specific abilities.

**Example:** A Fleet user might have the "Fleet" role for basic operations, or additionally have a "Fleet_B2C" role for business-to-consumer operations.

### How They Work Together

```
User Type (Who you are) + Role (What you can do) = Complete Access Profile
```

A user's complete access in the system is determined by the combination of their user type and assigned roles. The user type sets the boundaries, and the roles fine-tune the specific permissions within those boundaries.

---

## User Types Overview

The Madar platform has **8 distinct user types** (6 active, 2 deprecated):

| User Type    | Primary Purpose                                     | Status       |
| ------------ | --------------------------------------------------- | ------------ |
| Admin        | Platform administration and operations management   | Active       |
| Super Admin  | Full system control with unrestricted access        | Active       |
| Customer     | Companies or individuals who need shipping services | Active       |
| Fleet        | Transportation companies that fulfill shipments     | Active       |
| Driver       | Individuals who physically transport goods          | Active       |
| Organization | Parent entities managing multiple customers         | Active       |
| Vendor       | B2C service providers and integrations              | Active (B2C) |
| Receiver     | End recipients of shipments                         | ⚠️ Deprecated |

---

## User Roles Overview

The platform has **19 active roles** that can be assigned to users (plus 2 deprecated):

### Administrative Roles

- Admin
- Super Admin
- Admin_B2C

### Operations Roles

- Operation Manager
- Operation
- Operation_B2C

### Sales Roles

- Sales Manager
- Sales

### Customer-Related Roles

- Customer
- Owner
- Organization Owner

### Fleet & Driver Roles

- Fleet
- Fleet_B2C
- Driver
- Unverified Driver

### Specialized Roles

- Supervisor
- Rental Manager
- Support
- Vendor Owner

### Deprecated Roles

> ⚠️ The following roles are no longer in active use:

- ~~ERP Customer~~ - Previously used for ERP integrations
- ~~Scanner~~ - Previously used for package scanning operations

---

## Detailed User Type Descriptions

### 1. Admin

**Who are they?**
Administrative staff members who manage the day-to-day operations of the platform.

**What can they do?**

- **Shipment Management**

  - Create shipments on behalf of customers
  - View all shipments in the system
  - Update shipment details and status
  - Assign shipments to fleets
  - Cancel or close shipments
  - Mark shipments as delivered or not fulfilled

- **User Management**

  - Create and manage user accounts
  - Assign roles to users
  - View user activity and history

- **Customer Management**

  - Add new customers to the platform
  - Update customer information
  - View customer performance metrics

- **Fleet Management**

  - Add and manage fleet companies
  - View fleet performance and availability
  - Manage fleet contracts and pricing

- **Driver Management**

  - Add and manage driver profiles
  - View driver assignments and history
  - Verify driver documentation

- **Reports & Analytics**
  - Access operational dashboards
  - Generate reports
  - View audit trails

**What are their limitations?**

- Some system-level settings may be restricted to Super Admin
- Cannot override certain business rules that Super Admin can

---

### 2. Super Admin

**Who are they?**
Senior administrators with full, unrestricted access to all platform features.

**What can they do?**

- **Everything an Admin can do, plus:**
  - Override any business rules or restrictions
  - Access all system settings and configurations
  - Manage release notes and system announcements
  - Perform any shipment action regardless of current status
  - Access rental management features
  - View and modify any data in the system

**Special Privileges:**

- Can bypass normal workflow restrictions
- Can perform actions that would normally be blocked
- Has access to sensitive financial data
- Can manage system-wide configurations

---

### 3. Customer

**Who are they?**
Companies or individuals who use the platform to ship goods. They are the clients who create shipping requests.

**What can they do?**

- **Shipment Management**

  - Create new shipments
  - View their own shipments
  - Track shipment progress
  - Cancel shipments (with certain conditions)
  - Close completed shipments
  - View shipment financial details

- **Receiver Management**

  - Add and manage their own receivers
  - Cannot access general/shared receivers

- **Financial**

  - View invoices for their shipments
  - Access wallet features (if enabled)
  - View transaction history

- **Reports**
  - Access customer dashboard
  - View performance metrics for their shipments

**What are their limitations?**

- Can only view and manage their own data
- Cannot see other customers' shipments
- Cannot assign shipments to fleets directly
- Cannot manage drivers or trucks
- Cannot access administrative features

---

### 4. Fleet

**Who are they?**
Transportation companies or logistics providers who have trucks and drivers to fulfill shipments.

**What can they do?**

- **Shipment Operations**

  - View shipments assigned to their fleet
  - Accept or decline shipment assignments
  - Assign drivers to accepted shipments
  - Start shipments
  - Mark shipments as delivered

- **Driver Management**

  - Add and manage their own drivers
  - View driver availability and assignments
  - Send login credentials to drivers

- **Truck Management**

  - Add and manage their fleet vehicles
  - View truck availability and status
  - Manage truck assignments

- **Financial**

  - View invoices for their services
  - Access fleet financial reports
  - View driver transactions

- **Mobile App Features**
  - View today's shipments
  - View upcoming shipments
  - Manage fleet profile

**What are their limitations?**

- Can only view shipments assigned to their fleet
- Cannot create shipments
- Cannot access customer data
- Cannot modify shipment pricing
- Limited to managing their own resources

---

### 5. Driver

**Who are they?**
Individual drivers who physically transport goods from pickup to delivery locations.

**What can they do?**

- **Shipment Execution**

  - View shipments assigned to them
  - Accept driver assignments
  - Update shipment status during transit:
    - Arrive at pickup location
    - Confirm goods loaded
    - Start journey
    - Arrive at drop-off location
    - Confirm goods delivered

- **Mobile App Features**

  - View assigned shipments
  - Navigate to pickup/delivery locations
  - Update real-time status
  - View truck information

- **Personal**
  - View their own profile
  - View their transaction history

**What are their limitations?**

- Can only see shipments assigned to them
- Cannot create or modify shipments
- Cannot manage other drivers or trucks
- Cannot access financial or administrative features
- Must be the assigned driver to perform actions

---

### 6. Organization

**Who are they?**
Parent entities that manage multiple customer accounts. They provide oversight across several related customers.

**What can they do?**

- **Multi-Customer Management**

  - View shipments for all customers in their organization
  - Create shipments for any organization customer
  - Manage customer relationships within organization

- **Shipment Operations**

  - Perform all shipment actions for organization customers
  - View organization-wide dashboards
  - Access consolidated reports

- **Administrative**
  - Add or remove customers from organization
  - Update organization settings
  - Manage organization users

**What are their limitations?**

- Can only access data for customers within their organization
- Cannot access data outside their organization
- Cannot manage fleets or drivers directly

---

### 7. Vendor (B2C)

**Who are they?**
External B2C (Business-to-Consumer) service providers integrated with the platform for last-mile delivery and consumer-facing operations.

**What can they do?**

- **B2C Operations**

  - Handle consumer delivery shipments
  - Receive status updates for B2C shipments
  - Integrate with external B2C systems via webhooks
  - Process consumer delivery notifications

- **Integration Features**

  - Connect with external delivery platforms
  - Receive automated status updates
  - Access vendor-specific B2C reports

**What are their limitations?**

- Limited to B2C-specific operations
- Cannot access B2B shipment data
- Cannot manage fleets or drivers directly
- Access controlled through Vendor Owner role

---

### 8. Receiver ⚠️ DEPRECATED

> **Note:** This user type is deprecated and no longer actively used in the system.

**Previous Purpose:**
End recipients who receive shipments at delivery locations.

**Current Status:**
This user type remains in the system for historical data but should not be assigned to new users. Receiver functionality is now handled through other mechanisms in the platform.

---

## Role Descriptions

### Administrative Roles

#### Admin

Standard administrative access for platform management. Can manage users, customers, fleets, and shipments.

#### Super Admin

Highest level of access with no restrictions. Can override any system rule and access all features.

#### Admin_B2C

Administrative role specifically for B2C (Business-to-Consumer) operations.

---

### Operations Roles

#### Operation Manager

Senior operations staff who oversee shipment operations. Can access dashboards, reports, and manage operational aspects.

#### Operation

Standard operations staff with access to day-to-day operational tasks.

#### Operation_B2C

Operations role specifically for B2C shipment handling.

---

### Sales Roles

#### Sales Manager

Senior sales staff who manage customer relationships and sales activities. Can access sales reports and customer data.

#### Sales

Standard sales staff with access to customer-facing activities.

---

### Customer-Related Roles

#### Customer

Standard customer role for creating and managing shipments.

#### Owner

Customer account owner with full access to customer features. Can manage other users within their customer account.

#### Organization Owner

Owner of an organization with access to manage multiple customers.

---

### Fleet & Driver Roles

#### Fleet

Standard fleet operator role for managing shipment assignments and drivers.

#### Fleet_B2C

Fleet role specifically for B2C delivery operations.

#### Driver

Standard driver role for executing shipments.

#### Unverified Driver

Driver who has not yet completed verification process. Limited access until verified.

---

### Specialized Roles

#### Supervisor

Oversight role for monitoring operations and team performance.

#### Rental Manager

Manages truck rental operations and contracts.

#### Support

Customer support role with access to help customers and resolve issues.

#### Vendor Owner

Owner of a vendor account with access to vendor-specific features.

---

## User Type and Role Relationships

### Which Roles Apply to Which User Types?

| User Type    | Typical Roles                                                                   |
| ------------ | ------------------------------------------------------------------------------- |
| Admin        | Admin, Super Admin, Operation Manager, Operation, Sales Manager, Sales, Support |
| Super Admin  | Super Admin                                                                     |
| Customer     | Customer, Owner, Organization Owner                                             |
| Fleet        | Fleet, Fleet_B2C                                                                |
| Driver       | Driver, Unverified Driver                                                       |
| Organization | Organization Owner                                                              |
| Vendor       | Vendor Owner                                                                    |
| Receiver     | ⚠️ Deprecated - No longer assigned                                              |

### Role Hierarchy Concept

```
Super Admin (Highest Access)
    ↓
Admin / Operation Manager / Sales Manager
    ↓
Operation / Sales / Support
    ↓
Customer Owner / Fleet / Organization Owner / Vendor Owner
    ↓
Customer / Driver
    ↓
Unverified Driver (Limited Access)
```

---

## Shipment Lifecycle Actions by User

### Shipment Journey and Who Can Do What

| Action                   | Admin | Super Admin | Customer | Fleet | Driver | Organization |
| ------------------------ | ----- | ----------- | -------- | ----- | ------ | ------------ |
| Create Shipment          | ✅    | ✅          | ✅       | ❌    | ❌     | ✅           |
| View Shipment            | ✅    | ✅          | Own      | Own   | Own    | Org          |
| Assign to Fleet          | ✅    | ✅          | ❌       | ❌    | ❌     | ❌           |
| Accept Fleet Assignment  | ❌    | ✅          | ❌       | ✅    | ❌     | ❌           |
| Assign Driver            | ✅    | ✅          | ❌       | ✅    | ❌     | ❌           |
| Accept Driver Assignment | ❌    | ✅          | ❌       | ❌    | ✅     | ❌           |
| Arrive at Pickup         | ✅    | ✅          | ✅       | ❌    | ✅     | ✅           |
| Confirm Goods Loaded     | ✅    | ✅          | ✅       | ❌    | ✅     | ✅           |
| Start Shipment           | ✅    | ✅          | ✅       | ✅    | ✅     | ✅           |
| Arrive at Drop-off       | ✅    | ✅          | ❌       | ❌    | ✅     | ✅           |
| Confirm Goods Delivered  | ✅    | ✅          | ✅       | ✅    | ✅     | ✅           |
| Close Shipment           | ✅    | ✅          | ✅       | ❌    | ❌     | ✅           |
| Cancel Shipment          | ✅    | ✅          | ✅       | ❌    | ❌     | ✅           |
| Mark Not Fulfilled       | ✅    | ✅          | ❌       | ❌    | ❌     | ✅           |

**Legend:**

- ✅ = Can perform this action
- ❌ = Cannot perform this action
- Own = Can only perform on their own shipments
- Org = Can perform on organization's shipments

---

## Quick Reference Tables

### User Type Access Summary

| Feature             | Admin | Super Admin | Customer | Fleet | Driver | Organization |
| ------------------- | ----- | ----------- | -------- | ----- | ------ | ------------ |
| Dashboard Access    | ✅    | ✅          | Own      | Own   | ❌     | Org          |
| User Management     | ✅    | ✅          | Limited  | Own   | ❌     | Org          |
| Customer Management | ✅    | ✅          | ❌       | ❌    | ❌     | Org          |
| Fleet Management    | ✅    | ✅          | View     | Own   | ❌     | ❌           |
| Driver Management   | ✅    | ✅          | ❌       | Own   | ❌     | ❌           |
| Truck Management    | ✅    | ✅          | ❌       | Own   | View   | ❌           |
| Invoice Access      | ✅    | ✅          | Own      | Own   | ❌     | Org          |
| Audit Trail Access  | ✅    | ✅          | Own      | Own   | ❌     | Org          |
| Contract Management | ✅    | ✅          | ❌       | ❌    | ❌     | ❌           |
| System Settings     | ✅    | ✅          | ❌       | ❌    | ❌     | ❌           |
| Mobile App Access   | ❌    | ❌          | ❌       | ✅    | ✅     | ❌           |

### Application Access by User Type

| User Type    | Web Portal | Mobile App (Transporter) | Mobile App (Customer) |
| ------------ | ---------- | ------------------------ | --------------------- |
| Admin        | ✅         | ❌                       | ❌                    |
| Super Admin  | ✅         | ❌                       | ❌                    |
| Customer     | ✅         | ❌                       | ✅                    |
| Fleet        | ✅         | ✅                       | ❌                    |
| Driver       | ❌         | ✅                       | ❌                    |
| Organization | ✅         | ❌                       | ❌                    |
| Vendor (B2C) | ✅         | ❌                       | ❌                    |

---

## Deprecated Items

> ⚠️ **Important:** The following user types and roles are deprecated and should not be used for new accounts.

### Deprecated User Types

| User Type | Previous Purpose                    | Status                                  |
| --------- | ----------------------------------- | --------------------------------------- |
| Receiver  | End recipients of shipments         | No longer actively used                 |

### Deprecated Roles

| Role         | Previous Purpose                    | Status                                  |
| ------------ | ----------------------------------- | --------------------------------------- |
| ERP Customer | ERP integration capabilities        | No longer actively used                 |
| Scanner      | Package scanning for drivers        | No longer actively used                 |

**Why are these deprecated?**

These user types and roles were part of earlier system versions. Their functionality has either been:
- Integrated into other user types/roles
- Replaced by newer, more efficient mechanisms
- Discontinued due to changing business requirements

**What if I see these in the system?**

Existing accounts with these types/roles may still exist for historical data purposes. However:
- Do not create new users with deprecated types
- Do not assign deprecated roles to users
- Contact your administrator if you need equivalent functionality

---

## Frequently Asked Questions

### Q: Can a user have multiple roles?

**A:** Yes, a user can have multiple roles assigned to them. For example, an Admin user might have both "Admin" and "Operation Manager" roles.

### Q: Can a user change their user type?

**A:** No, a user's type is set when their account is created and represents their fundamental relationship with the platform. A new account would need to be created for a different user type.

### Q: What happens if a user doesn't have any roles?

**A:** The user would have very limited access based only on their user type. Roles grant specific permissions within the user type's boundaries.

### Q: Can a Customer see Fleet information?

**A:** Customers can view basic information about fleets assigned to their shipments, but cannot access fleet management features or see other customers' fleet assignments.

### Q: Can a Fleet create shipments?

**A:** No, fleets cannot create shipments. They can only accept and fulfill shipments created by customers or administrators.

### Q: What's the difference between "Owner" and "Customer" roles?

**A:** The "Owner" role has additional permissions to manage other users within their customer account, while the "Customer" role has standard access to create and manage shipments.

### Q: What is the Vendor user type used for?

**A:** The Vendor user type is specifically for B2C (Business-to-Consumer) operations. It allows external service providers to integrate with the platform for consumer delivery services and last-mile logistics.

### Q: Why are some user types and roles marked as deprecated?

**A:** Deprecated items (Receiver user type, ERP Customer role, Scanner role) are no longer actively used. They remain in the system for historical data but should not be assigned to new users.

---

## Document Information

- **Version:** 1.1
- **Last Updated:** January 2026
- **Purpose:** Reference guide for understanding user types and roles in the Madar platform
- **Changes in v1.1:** Marked Receiver user type, ERP Customer role, and Scanner role as deprecated. Clarified Vendor as B2C-specific.

---

_For technical implementation details, please refer to the technical documentation or contact the development team._
