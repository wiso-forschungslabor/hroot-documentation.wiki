<p align="center">
  <img src="https://raw.githubusercontent.com/wiso-forschungslabor/hroot/master/app/assets/images/hroot_logo_social_preview.svg" alt="HROOT - Hamburg Registration and Organization Online Tool" width="640">
</p>

<h1 align="center">HROOT Documentation</h1>
<p align="center"><strong>Hamburg Registration and Organization Online Tool — Version 4.0</strong></p>

<p align="center">
  A web-based recruitment and management platform for experimental research laboratories and academic institutions.
</p>

---

Welcome to the documentation for **HROOT** (Hamburg Registration and Organization Tool) — a web-based platform for organizing and administering laboratory and online experiments, recruiting participants, and managing subject pools.

> [!NOTE]
> This documentation covers **HROOT version 4.0**, including Docker-based deployment, Shibboleth SAML Single Sign-On, online survey integrations, dynamic site settings, staff scheduling, flexible payments, and multi-pool support.

---

### Table of Contents

0. Introduction
   1. [[About the hroot project]]
   2. [[Features]]
   3. [[Some terms and concepts in hroot]]
   4. [[Software project overview]]

1. [[Installation]]
   1. [[Docker Deployment]]
   2. [[Manual Deployment]]
      * [[Ruby and the RVM]]
      * [[MySQL]]
      * [[Git]]
      * [[Production server with Phusion Passenger]]
      * [[Cronjob for background task]]
   3. [[Environment Configuration]]
   4. [[Backup and Maintenance]]
   5. [[Starting a local server and running automated tests]]
   6. [[Basic configuration]]
   7. [[Language configuration and timezone]]
   8. [[Custom field definitions]]

2. [[Updating an existing installation]]

3. [[Overview]]
   1. [[Roles: Users, Admins, Experimenters]]
   2. [[Experiments, Sessions, session types]] 

4. Subject pool and user management
   1. [[Browsing the pool]]
   2. [[Exporting data]]
   3. [[Adding users]]
   4. [[Deleting users]]
   5. [[Finding duplicate users]]
   6. [[More user management]]

5. Experiment management
   1. [[Managing Experiments]]
   2. [[Adding Sessions]]
   3. [[Assign participants from the pool]]
   4. [[Inviting participants]]
   5. [[Session management]]
   6. [[Waiting list]]
   7. [[Invitations Scheduling and Digests]]

6. [[Entrance]]
   1. [[QR Code Admission]]
   2. [[Online Waiting Room]]
   3. [[Online Surveys and Completion Links]]

7. [[Calendar]]

8. [[Sending messages]]
   1. [[Invitation emails]]
   2. [[Confirmation emails]]
   3. [[Session reminder emails]]
   4. [[Default locale and date formats]]
   5. [[SMS and Push Notifications]]

9. [[Settings]]
   1. [[Shibboleth Integration]]
   2. [[Kimai Integration]]

10. [[Staff Management]]

11. [[Finance]]

12. [[Pools Management]]
