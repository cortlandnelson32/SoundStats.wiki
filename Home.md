# SoundStats

## Database Schema Design

![database schema](https://cdn.discordapp.com/attachments/1054485488561553439/1310680499475185715/DB-SCHEMA.png?ex=674619d6&is=6744c856&hm=4f41f0f361ffd5d97a2c06af8bb2bc67e4963bb2bcf38f0d09b2407495337d9e&)

---

# Project Overview

SoundStats is an innovative and interactive platform tailored for individuals and organizations interested in exploring, analyzing, and managing data from the music industry. This application provides users with access to comprehensive datasets, user-generated reports, and powerful data visualization tools to uncover trends, patterns, and insights within the music market. It empowers users to engage with music data through features like data entry, querying, and report generation while maintaining an intuitive design and robust functionality.

---

# User Stories

## Demo User

**As an unregistered and unauthorized user**, I would like a clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.  
**When I'm on either the `/signup` or `/login` pages**:
- I can click on a **Demo User** button to log me in and allow me access as a normal user.

---

## 1. User Authentication

**Routes:**  
`/login`, `/signup`, `/logout`, `/profile`

### Logged-Out User Capabilities:
- **Sign Up:** Create an account to access personalized features.
- **Log In:** Use credentials to access personalized reports and dashboards.

### Logged-In User Capabilities:
- **Log Out:** End the session securely.
- **View Profile:** Access and update account details like username and email.

---

### User Scenarios:

#### Sign-Up
- Navigate to `/signup`.
- Complete a form with a username, email, and password.
- Upon success, the user is redirected to the login page.

#### Log-In
- Navigate to `/login`.
- Input credentials (email and password).
- After successful authentication, the user is redirected to their dashboard.

#### Log-Out
- Click the "Logout" button.
- The session is terminated, and the user is redirected to the homepage.

#### Profile Viewing/Editing
- Navigate to `/profile`.
- View or update account details. Changes are saved upon form submission.

---

## 2. Music Data Management

**Routes:**  
`/music-data`, `/music-data/:id`, `/music-data/create`, `/music-data/edit/:id`, `/music-data/delete/:id`

### Logged-Out User Capabilities:
- View the list of music data entries for exploration.

### Logged-In User Capabilities:
- **Create new music data entries:** Add information like title, artist, genre, region, sales, streams, and release date.
- **Edit or delete entries that the user owns.** Users cannot edit or delete data created by others.

---

### Ownership Validation:

- **Creation Ownership:** Each music data entry includes an `owner_id` field tied to the user's ID upon creation.
- **Validation Rules:**
  - **Editing/Deleting Music Data:** Users can only modify or delete entries where `owner_id` matches their user ID.  
  - Unauthorized modification or deletion attempts result in an error message and no action performed.

---

### User Scenarios:

#### Adding New Music Data
1. Navigate to `/music-data/create`.
2. Fill out a form with attributes like title, artist, genre, region, sales, streams, and release date.
3. On submission, the data is saved with the `owner_id` tied to the current user, and the user is redirected to the listing page.

#### Viewing Music Data
1. Navigate to `/music-data`.
2. Access a list or table of all music entries.

#### Editing Music Data
1. Navigate to `/music-data/edit/:id`.
2. If the current user's ID matches the `owner_id`, they can edit relevant fields and save changes.
3. Unauthorized users attempting to edit are shown an error message and redirected.

#### Deleting Music Data
1. Navigate to `/music-data/delete/:id`.
2. If the current user's ID matches the `owner_id`, they can confirm deletion, and the entry is removed.
3. Unauthorized users attempting to delete are shown an error message and redirected.

---

## 3. Report Management

**Routes:**  
`/reports`, `/reports/:id`, `/reports/create`, `/reports/edit/:id`, `/reports/delete/:id`

### Logged-Out User Capabilities:
- View publicly available reports (if enabled).

### Logged-In User Capabilities:
- **Create custom reports:** Filter and query music data to generate reports.
- **Edit or delete reports that the user owns.** Users cannot modify or delete reports created by others.

---

### Ownership Validation:

- **Creation Ownership:** Each report entry includes an `owner_id` field tied to the user's ID upon creation.
- **Validation Rules:**
  - **Editing/Deleting Reports:** Users can only modify or delete reports where `owner_id` matches their user ID.  
  - Unauthorized modification or deletion attempts result in an error message and no action performed.

---

### User Scenarios:

#### Generate a New Report
1. Navigate to `/reports/create`.
2. Select filters like genre, sales, or region.
3. Generate and save a report, which is displayed for further analysis and stored with the `owner_id` of the current user.

#### Viewing Reports
1. Navigate to `/reports`.
2. View a list of all reports created by the current user.
3. Public reports (if enabled) are visible to logged-out users.

#### Editing Reports
1. Navigate to `/reports/edit/:id`.
2. If the current user's ID matches the `owner_id`, they can modify filters or update the report's description, then save changes.
3. Unauthorized users attempting to edit are shown an error message and redirected.

#### Deleting Reports
1. Navigate to `/reports/delete/:id`.
2. If the current user's ID matches the `owner_id`, they can confirm deletion, and the report is removed.
3. Unauthorized users attempting to delete are shown an error message and redirected.

---

## 4. Search Feature (Bonus)

**Routes:**  
`/search`, `/search/:query`

### Capabilities:
- **Logged-Out Users:** Can search music data entries with public filters.
- **Logged-In Users:** Can use advanced search filters and save queries.

---

## Summary of User Capabilities

| **Feature**           | **Logged-In User**                         | **Logged-Out User**                |
|------------------------|--------------------------------------------|------------------------------------|
| **Authentication**    | Log in, log out, view/edit profile         | Sign up, log in                   |
| **Music Data**         | Create, edit, delete, view data entries    | View only                         |
| **Reports**            | Create, edit, delete, view reports         | View publicly available reports   |
| **Search**             | Search and analyze data                   | Search and view data              |

---