# Mediator

Mediator is a desktop application for managing doctor–patient records. It provides separate login paths for **doctors**, **patients**, and **administrators**, lets doctors create and look up patient accounts, and gives doctors a drug-information lookup that shows medications, their effective alternatives, known conflicts, and the diseases they treat.

This README is based on a screen recording of the application (about 3 minutes, silent, 1920×1080).

---

## Features

- **Role-based login.** Users sign in with an email and password and select their role (Patient, Doctor, or Administrator) on the login screen.
- **Patient account creation.** Doctors can register a new patient by entering name, age, gender, phone number, and email, then clicking **Create**.
- **Patient search.** Doctors search by name and choose whether to search across patients or diseases. Matching records appear in a results table with each patient's name and ID.
- **Patient profile.** Selecting a result opens a profile page showing the patient's name, ID, gender, age, phone, and email, with **Add** and **Remove** actions.
- **Medication and disease lookup.** Doctors can search by disease. Results list the medication, its effective alternatives, known drug conflicts, and the disease it is used for.
- **Patient view.** Patients see their own profile and a table of their diseases, medicines, and sensitivities.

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
- *[Add the runtime or framework required, for example .NET version, Python version, or Java version]*
- *[Add the database system and version, if any]*

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd mediator

# Install dependencies
<install command>
```

### Configuration

*[Describe any configuration files, environment variables, or database connection strings here.]*

### Running the Application

```bash
<run command>
```

---

## Usage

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
   *(The administrator-specific screens are not shown in the demo. Add details here once they are documented.)*

---

## Project Structure

*[Replace with the actual folder layout, for example:]*

```
mediator/
├── src/
│   ├── login/
│   ├── doctor/
│   ├── patient/
│   └── admin/
├── assets/
│   └── images/
└── README.md
```

---

## Roadmap

- [ ] Administrator dashboard documentation
- [ ] Input validation on the Create Patient Account form
- [ ] Editable patient records
- [ ] Export of patient reports

---

## Contributing

Contributions are welcome. Please fork the repository, create a feature branch, and open a pull request with a clear description of your changes.

---

## License

*[Specify the license, for example MIT.]*

---

## Acknowledgments

- *[Credit any libraries, icons, or images used. The login screen uses a stock photograph that may require attribution or a license.]*
