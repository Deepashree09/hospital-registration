Features
🔐 Register / Login Page (register.jsx)

Login & Register tab switching
Full Name, Mobile Number with country code selector, Password fields
Password strength indicator (Weak / Fair / Good / Strong)
Show/hide password toggle
OTP sent confirmation screen
Active navbar with dropdown menus for all nav links:

Find Doctors, Video Consult, Medicines, Lab Tests, Surgeries
For Corporates, For Providers, Security & Help


Form validation with inline error messages
All UI content driven by formSchema JSON object

👤 Doctor Profile — Step 1/6 (DoctorProfile.jsx)

Fixed sidebar with 10 navigation icons
Dynamic greeting: "Hello Dr. [Name]! Let's build your profile"
JSON-driven form fields: Name + Title, Specialization, Gender, City
Live preview card — updates in real time as you type
Shows doctor avatar, credentials, rating, verified badge, clinic listings
Form validation on all fields

📋 Medical Registration — Step 2/6 (MedicalRegistration.jsx)

Step progress bar (Step 2 of 6 — 33% filled)
Registration Number (text input)
Registration Council (dropdown — 12 councils)
Registration Year (dropdown — 1985 to 2025)
Info card explaining why verification matters
Verified badge preview card
Back and Next navigation buttons
All fields driven by medicalRegSchema JSON object
