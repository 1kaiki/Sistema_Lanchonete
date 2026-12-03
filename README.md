# Snack Bar Management System

A React Native app for managing a snack bar, with order, table, staff and menu control and the kitchen production flow.

> Final project for the Mobile Solutions course in the IT Technician program at Colégio SATC (2026), built by a team of three. This project was the starting point for the [Restaurant Management System](https://github.com/1kaiki/Sistema-Gestao-Restaurante), my capstone project. The app's interface is in Portuguese.

**Team:** Gustavo Budny, João Gabriel and Kaiki Pereira Mariano

## Goal

Speed up service at snack bars by connecting waiter, kitchen and manager, bringing more organization, control and agility to order processing.

## Features

### Kitchen
- View incoming orders
- Update order status

### Waiter
- View tables (occupied or free)
- Place orders
- Edit orders
- Control table status

### Manager
- Create, edit and delete staff members
- Manage all tables
- Follow the snack bar's operations

## Tech stack

- React Native
- Expo
- JavaScript
- Firebase Authentication
- Firebase Firestore
- React Navigation

## How to run

1. Clone the repository:

   ```bash
   git clone https://github.com/1kaiki/Sistema_Lanchonete.git
   ```

2. Go to the project folder:

   ```bash
   cd Sistema_Lanchonete/Projeto-Mobile
   ```

3. Install the dependencies:

   ```bash
   npm install
   ```

4. Start the project:

   ```bash
   npx expo start
   ```

## Firebase setup

The project uses Firebase to store and manage data. Set your own project's credentials in `Projeto-Mobile/Services/FirebaseConfig.js`, using the values from your project in the Firebase Console.
