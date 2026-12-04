# Week 2 — Evidence status after second upload

Planned dates: November 5–11. Actual attached evidence: November 17 and 21, 2026.

## Now supported

- DepartmentShares ACL before changes and HR_Group entry inherited broadly.
- Parent HR_Group entry corrected to This folder only.
- HR_Group explicit Modify on HR for this folder, subfolders and files.
- HR folder opened and later containing an HR FILE text document.
- Finance permission-block prompt; ordinary-user identity remains contextual and the administrative Continue action is not part of a clean denial test.
- Group Policy setup and computer-policy refresh.

## Still to add or confirm

- Saved membership state for the manual accounts if needed: the new images show two users per department and the corresponding membership lists, but some dialogs still show Apply available.
- Finance and IT1 final ACLs and the SMB share settings.
- Access tests with a visible whoami result in the same ordinary-user session.
- A disabled-account fresh-login test.

Local C:\ folder tests do not independently verify SMB share permissions. These are evidence gaps, not an instruction to recreate work already completed.

## Troubleshooting

HR_Group inherited Read & execute into child folders from DepartmentShares. Limit the parent entry to This folder only and grant Modify directly on HR. The new before/after images support this explanation.

## Added manual setup evidence

Third batch shows HR and Finance OU creation dialogs, HR/Finance/IT1 in the tree, two user objects for each department, HR_Group Global/Security setup, and all three group membership lists. These reduce the earlier manual-setup evidence gaps; no need to recreate these accounts just for screenshots. The disabled-login and offboarding tests remain undocumented.
