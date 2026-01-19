Agri Service Request Portal — Mini AgriTech Project

This project enables farmers to submit agricultural service requests such as tractor booking, pest control, fertilizer supply, and labor hiring. Admin users can view all submitted requests through a separate dashboard. This mini project demonstrates a practical AgriTech solution for rural digitization.

Features

Farmer service request form

Admin dashboard to view requests

Real-time Firestore database storage

Mobile responsive layout

Tailwind CSS styling

Live deployed project (Netlify)

Use Case

A farmer can request services such as:

Tractor

Labour

Pest Control

Fertilizer Supply

Crop Advisory

The data is stored in Firebase Firestore and displayed to administrators through the dashboard.

Tech Stack
Layer	Technology
Frontend	HTML, Tailwind CSS
Database	Firebase Firestore
Hosting	Netlify
Fonts	Google Fonts
Live Demo

Live project link:
https://playful-creponne-c8d6be.netlify.app

Project Structure
frontend/
 ├── index.html        (farmer request form)
 └── dashboard.html    (admin data dashboard)

Firestore Structure

Collection Name: requests

Fields stored:

name
phone
service
location
notes

How to Use

Open live project link in browser

Submit a new farmer request using the form

Open the dashboard page to view all submissions

Future Enhancements

Possible extensions to increase functionality:

Service status (Pending, Assigned, Completed)

Admin authentication

WhatsApp or SMS notifications

Analytics and reporting

Multi-language support for rural areas

Purpose

This mini project is developed as part of an internship shortlisting task focused on demonstrating basic full-stack capability, database integration, UI/UX design, and deployment skills.
