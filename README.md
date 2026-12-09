# Mediator
[alt text](01-login.png)
Mediator is a desktop application for managing doctor–patient records. It provides separate login paths for **doctors**, **patients**, and **administrators**, lets doctors create and look up patient accounts, and gives doctors a drug-information lookup that shows medications, their effective alternatives, known conflicts, and the diseases they treat.

This README is based on a screen recording of the application (about 3 minutes, silent, 1920×1080).

---

## Features

- **Role-based login.** Users sign in with an email and password and select their role (Patient, Doctor, or Administrator) on the login screen.
- **Patient account creation.** Doctors can register a new patient by entering name, age, gender, phone number, and email, then clicking 
![alt text](02-create-patient.png)
**Create**.
- **Patient search.** Doctors search by name and choose whether to search across patients or diseases. Matching records appear in a results table with each patient's name and ID.![alt text](03-doctor-search.png)
- **Patient profile.** Selecting a result opens a profile page showing the patient's name, ID, gender, age, phone, and email, with **Add** and **Remove** actions.
- **Medication and disease lookup.** Doctors can search by disease. Results list the medication, its effective alternatives, known drug conflicts, and the disease it is used for.![alt text](05-disease-lookup.png)
- **Patient view.** Patients see their own profile and a table of their diseases, medicines, and sensitivities.![alt text](06-patient-dashboard.png)

---

## Screens

| Screen | Purpose |
|---|---|
| Login | Sign in as a Patient, Doctor, or Administrator |
| Create Patient Account | Doctor registers a new patient |
| Doctor Dashboard | Search patients or diseases and view results |
| Patient Profile (Doctor view) | View a patient's details, add or remove records |
| Medication / Disease Results | Browse medicines, alternatives, conflicts, and related diseases |
| Patient Dashboard | Patient views their own diseases, medicines, and sensitivities |

---

## Getting Started

### Prerequisites

- Windows 10 or later
- .NET
- SQLserver2024

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd mediator



### Doctor

1. Select **Doctor** on the login screen, enter your email and password, and click **Login**.
2. Use the search box and the dropdown on the dashboard to find a patient or disease.
3. Click a result to open the patient's profile.
4. Click **+** on the dashboard to create a new patient account.

### Patient

1. Select **Patient** on the login screen and sign in.
2. Review your personal details, diseases, medicines, and sensitivities.

### Administrator

1. Check **Administrator** on the login screen and sign in.
2. Add NEW doctors 
3. Add new medicines, diseases or  sensitivities.



## Roadmap

- [ ] Administrator dashboard documentation
- [ ] Input validation on the Create Patient Account form
- [ ] Editable patient records
- [ ] Export of patient reports

---


