# Test Environment

## 1. Application Under Test

| Item | Details |
|---|---|
| Application | OrangeHRM Open Source |
| URL | https://opensource-demo.orangehrmlive.com/ |
| Application Version | 5.9.1 |
| Testing Type | Manual Functional Testing |
| Test Environment | Web Browser |

## 2. Hardware and Software Environment

| Component | Details |
|---|---|
| Operating System | Windows 10 |
| Browser | Google Chrome |
| Browser Version | 159.0.8154.59 (Official Build) (64-bit) |
| Testing Device | Desktop PC |

## 3. Testing Scope

The testing activities cover the following OrangeHRM modules:

- Admin
- PIM (Personnel Information Management)
- Leave

The project includes 79 high-level test scenarios and 16 detailed test cases.

## 4. Out of Scope

The following modules are excluded from this testing project:

- Time
- Recruitment
- My Info
- Performance
- Dashboard
- Directory
- Maintenance
- Claim
- Buzz

## 5. Testing Approach

Testing is performed manually through the web browser.

The testing activities include:

- Functional testing
- Positive testing
- Negative testing where applicable
- UI verification
- Search and filter verification
- Form validation
- Navigation verification
- Test execution and result documentation
- Defect reporting when confirmed
- Retesting and regression testing when applicable

## 6. Test Data

Existing demo application data is used during testing.

The following precautions are followed:

- Existing records are not intentionally modified or deleted.
- No new employee records are saved during Add Employee form inspection.
- No leave assignments are submitted during Assign Leave form inspection.
- Configuration settings are inspected without modification.
- Test results are documented according to observed application behavior.

## 7. Test Execution Status

The initial manual test execution cycle covered 16 detailed test cases.

| Module | Total | Passed | Blocked | Failed |
|---|---:|---:|---:|---:|
| Admin | 4 | 4 | 0 | 0 |
| PIM | 6 | 6 | 0 | 0 |
| Leave | 6 | 4 | 2 | 0 |
| **Total** | **16** | **14** | **2** | **0** |

### Execution Notes

- Admin testing: 4 test cases passed.
- PIM testing: 6 test cases passed.
- Leave testing: 4 test cases passed and 2 were blocked.
- The blocked Leave tests could not be fully verified because matching demo records were unavailable.
- No failed test cases were recorded.

## 8. Environment Limitations

- The project uses a publicly available demo application.
- Demo records may change or become unavailable.
- Some test scenarios depend on the availability of suitable records.
- Application behavior and available features may change between demo versions.
- Blocked test cases may require another execution attempt when suitable test data is available.

## 9. Current Environment Status

The environment was used successfully for the initial manual execution cycle.

The recorded results reflect the application behavior observed during that testing session.
