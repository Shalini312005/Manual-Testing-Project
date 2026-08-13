# Manual-Testing-Project
Manual Testing Projects – Test scenarios, test cases, bug reports, and functional testing documentation for web application

Modules Tested


- Login / Registration
- Search Bus
-  Seat Selection
-  Passenger Details
-  Payment
-  Booking Confirmation
-  My Bookings
-  Cancellation
-  Refund
-  UI & Compatibility


Testing Techniques Used

| Technique                        | Purpose                                                        |
|----------------------------------|----------------------------------------------------------------|
| Functional Testing               | Verify each module works according to requirements             |
| Negative Testing                 | Verify application handles invalid inputs correctly            |
| Equivalence Partitioning (EP)    | Test valid and invalid input classes for key fields            |
| Boundary Value Analysis (BVA)    | Test edge values such as minimum and maximum limits            |
| Integration Testing              | Verify data flow between modules end-to-end                    |
| System Testing                   | Validate complete application against business requirements    |
| UI Testing                       | Verify layout, responsiveness and visual consistency           |


 Test Execution Summary

| Metric                        | Count  |
|-------------------------------|--------|
| Total Test Cases Designed     |50      |
| Total Test Cases Executed     | 50     |
| Test Cases Passed             | 40     |
| Test Cases Failed             | 5      |
| Test Cases Blocked            | 0      |
| Defects Found                 | 5      |
| **Pass Percentage**           | **88.4%** |


Defects Summary

| Defect ID  | Module        | Severity  | Status |
|------------|---------------|-----------|--------|
| D_RB_01    | Login         | Critical  | Open   |
| D_RB_02    | Search Bus    | Major     | Open   |
| D_RB_03    | Payment       | Critical  | Open   |
| D_RB_04    | Cancellation  | Major     | Open   |
| D_RB_05    | Refund        | Critical  | Open   |


Test Artifacts

| Artifact                        | Description                                              |
|---------------------------------|----------------------------------------------------------|
| Functional Test Cases           | 38 test cases covering all core modules                  |
| Integration Test Cases          | 8 test cases verifying module-to-module data flow        |
| System Test Cases               | 8 end-to-end test cases covering complete user journeys  |
| Defect Report                   | 5 defects with steps to reproduce and expected vs actual |
| Test Summary Report             | Complete summary of testing results and recommendations  |


Key Observations

*Login module fails with valid credentials — blocks all further functionality.
*Search Bus returns no results for valid routes — core booking flow is affected.
*Payment deducts amount but does not generate PNR or send confirmation email.
*Cancellation button is unresponsive — users cannot cancel bookings.
*Refund is not credited after successful cancellation — financial impact on users.
*Passenger Details Seat Selection, and UI modules passed all test cases with no defects.

Conclusion

The RedBus application was tested across **10 modules** using **7 testing techniques**.  
**5 critical/major defects** were identified and the application is **not recommended for release** in its current state.  
All defects must be resolved and regression testing must be completed before go-live.

Author : Aspiring QA Engineer--- Shalini.k.23dsgmail.com



