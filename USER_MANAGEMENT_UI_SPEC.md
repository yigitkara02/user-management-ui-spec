# User Management Screen - UI Specification

## 1. Overview
This document defines the user interface specification for the User Management screen.
The purpose of this screen is to allow administrators to view, create, edit, and manage users.

## 2. Page Layout
The page is divided into two main sections:
- Left section: User list table
- Right section: User details form

## 3. UI Components
- Button: New User
- Checkbox: Hide Disabled User
- Table: User List
- Input fields: Username, Display Name, Phone, Email
- Dropdown: User Roles
- Checkbox: Enabled
- Button: Save User

## 4. User List Table
The user list table displays the following columns:
- ID
- User Name
- Email
- Enabled

Users can be selected by clicking on a table row.

## 5. User Form (Create / Edit)
The form contains the following fields:
- Username (text input, required)
- Display Name (text input)
- Phone (text input)
- Email (text input, required)
- User Roles (dropdown: Guest, Admin, SuperAdmin)
- Enabled (checkbox)

## 6. Page Behavior
- Clicking "New User" clears the form and switches to create mode.
- Selecting a user from the table populates the form with the selected user's data.
- Clicking "Save User" saves the user information.
- Hide Disabled User checkbox hides users with Enabled = false from the list.

## 7. Initial State
- User list is loaded and displayed.
- No user is selected.
- User form is empty.
- Hide Disabled User checkbox is unchecked.

## 8. Validation Rules
- Username is mandatory.
- Email is mandatory.
- Save User button is disabled if required fields are empty.

## 9. Error and Success Messages
- Display validation errors below the related input fields.
- Show a success message after saving a user successfully.
