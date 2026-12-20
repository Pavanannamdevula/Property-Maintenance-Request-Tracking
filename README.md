# Property Maintenance Request Tracking

Salesforce Lightning project for Urbanedge Realty Group, a fictional property management company.

The app centralizes tenant repair requests, property and unit references, priority, technician assignments, and completion notes.

## Review materials

- [Problem statement and user stories](Property%20Maintenance%20Request%20Tracking%20-%20Problem%20Statement.md)
- [Implementation log, screenshots and observed test results](https://docs.google.com/document/d/18FfxA53sObNIiUIwyMvkse71o6o8w5CIWx_h3i70qhU/edit)
- [Demo video folder](https://drive.google.com/drive/folders/1n_JzGF9L8CVXeBAidF_METg69BBGKGI0)
- [Deployment metadata archive](Salesforce-Maintenance-Metadata.zip)

## Implemented features

- Maintenance Request custom object with an auto-generated request number and nine custom fields.
- Property Maintenance Lightning app and Maintenance Requests navigation tab.
- Status workflow of New, Assigned, In Progress, and Completed.
- Technician required after New, enforced by a validation rule.
- Completion notes required for Completed, enforced by a second validation rule.
- All Requests and Open Requests views, with property, category, priority, technician, and status columns.

## Verified demo results

Three fictional requests were created. MR-0001 (Maple Court, Plumbing) was assigned to Alex Morgan (Demo), moved to In Progress, then completed with a repair note. Both invalid status changes were blocked. MR-0001 remains in All Requests and is excluded from Open Requests. MR-0002 and MR-0003 remain open. Filtering by property, category and priority was also tested.

The tests used the System Administrator profile.

## Deployment

The metadata archive contains the reconstructed configuration based on the live, tested Salesforce app. It includes the application, tab, object with fields, validation rules and views, page layout, and deployment manifest. The XML was parsed locally. A fresh-org deployment has not been performed.

With Salesforce CLI installed, clone the repository and extract the metadata archive into a folder named `metadata` in the repo root. Validate the package in a development org before deployment.

```sh
sf org login web --alias maintenance-dev
sf project deploy start --metadata-dir metadata --single-package --target-org maintenance-dev --dry-run
sf project deploy start --metadata-dir metadata --single-package --target-org maintenance-dev
```

In Salesforce Setup, assign the Property Maintenance app and object access to the intended test profile, and confirm the Maintenance Request Layout is assigned. Launch the app and create fictional test records.

The ZIP can be extracted to inspect its individual XML files.
