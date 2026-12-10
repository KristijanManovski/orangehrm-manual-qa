
# Test Environment – OrangeHRM

## 1. Overview

This document describes the test environment used for manual testing of the OrangeHRM Open Source demo application.

It defines the application details, access information, browser environment, tools, and environment limitations.

## 2. Application Under Test

| Field | Details |
|---|---|
| Application | OrangeHRM Open Source Demo |
| Application URL | https://opensource-demo.orangehrmlive.com/ |
| Observed Application Version | 5.9.1 |
| Application Type | Web-based HR Management System |
| Testing Type | Manual Functional Testing |
| Selected Modules | Admin, PIM, Leave |

## 3. Test Environment Details

| Component | Details |
|---|---|
| Operating System | Windows |
| Device | Desktop Computer |
| Browser | Google Chrome |
| Browser Version | To be recorded before execution |
| Internet Connection | Required |
| Test Environment | Public OrangeHRM Demo |

The exact browser version and execution date will be recorded when test execution begins.

## 4. Testing Tools

| Tool | Purpose |
|---|---|
| Google Chrome | Accessing and testing the web application |
| GitHub | Storing and managing test documentation |
| Markdown | Creating test cases and test reports |
| Screenshot Tool | Capturing testing evidence |

## 5. Application Access

The application is accessed through the public OrangeHRM demo URL:

https://opensource-demo.orangehrmlive.com/

Testing will be performed using the available demo access and permissions.

Access availability may change depending on the public demo environment.

## 6. Supported Test Areas

The following modules are included in the test environment review:

- Admin
- PIM (Personnel Information Management)
- Leave

Testing will focus on the functionality documented in the test scenarios and detailed test cases.

## 7. Environment Limitations

The following limitations may affect test execution:

- The public demo environment may be reset.
- Existing records may be modified by other users.
- Application availability may change.
- User permissions may restrict access to certain features.
- Search results may differ between test sessions.
- Some operations may affect shared demo data.

Any environment-related issue that prevents execution will be documented as Blocked where appropriate.

## 8. Data and Configuration Safety

To avoid unintended changes to the shared demo environment:

- Existing records will be used whenever possible.
- Existing employee records will not be edited or deleted.
- New employee records will not be created during form inspection.
- Leave assignments will not be submitted during form inspection.
- Shared configuration settings will not be modified.
- Destructive actions will be avoided.
- Screenshots will not expose sensitive information.

## 9. Execution Environment Record

The following information will be completed during actual test execution.

| Field | Value |
|---|---|
| Execution Date | Pending |
| Operating System | Windows |
| Browser | Google Chrome |
| Browser Version | Pending |
| Application Version | 5.9.1 (observed during initial review) |
| Tester | Project Author |
| Execution Status | Not Started |

## 10. Current Status

The test environment has been identified and documented.

Final browser version and execution details will be recorded before the first test execution.
