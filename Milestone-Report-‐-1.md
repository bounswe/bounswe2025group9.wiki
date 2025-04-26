# 📍 Milestone Report - 1

## Introduction
*(Insert an instructions text here.)*


## 1. Requirements

### 1.1 Requirements Specification
*(Insert a detailed list of functional and non-functional requirements here.)*

### 1.2 Elicitation Questions
*(Insert the questions asked during requirement elicitation and answers received.)*

### 1.3 Scenarios
*(Insert the user scenarios describing how the system will be used.)*

---

## 2. Design

### 2.1 Use Case Diagrams
*(Insert use case diagrams showing the system's functionalities.)*

### 2.2 Class Diagrams
*(Insert class diagrams representing system structure.)*

### 2.3 Sequence Diagrams
*(Insert sequence diagrams illustrating the workflow of major use cases.)*

---

## 3. Frontend

### 3.1 Frontend Architecture

The frontend of the Affordable and Healthy Hub project is a modern web application built with **Vite**, **React**, and **TypeScript**.  
It provides a fast and responsive interface for users to discover, browse, and interact with affordable healthy food options.

- **Framework:** React 18 + TypeScript
- **Build Tool:** Vite
- **Styling:** Tailwind CSS
- **Routing:** React Router
- **Mock API:** Mock Service Worker (MSW)
- **Testing:** Vitest + React Testing Library

The project structure is modular, with clear separation of concerns between pages, components, services, and utilities.

#### Key Architectural Points:
- **Mock Service Worker (MSW)** is used to simulate backend APIs during development and testing.
- **API Client** in `src/lib/apiClient.ts` handles all frontend API interactions centrally.
- **Tailwind CSS** enables rapid UI development with a utility-first approach.
- **Unit Testing** ensures component reliability and API interaction correctness.

---

### 3.2 Viewing Instructions

Follow these steps to view and run the frontend locally:

1. **Clone the repository**  
   ```bash
   git clone https://github.com/bounswe/bounswe2025group9.git
   cd bounswe2025group9/frontend
   ```

2. **Install dependencies**  
   ```bash
   npm install
   ```

3. **Run the development server**  
   ```bash
   npm run dev
   ```
   The app will be available at [http://localhost:5173](http://localhost:5173)

4. **Folder Structure Overview:**
   - `src/pages/` – main pages like Foods, Forum, Login
   - `src/components/` – reusable UI components
   - `src/mocks/` – MSW mock handlers and data
   - `src/lib/apiClient.ts` – centralized API interaction library
   - `src/styles/` – Tailwind and custom styles

5. **Important Notes:**
   - Mock API is active by default in development mode.
   - No backend setup is needed to explore features during development.
   - Unit tests can be run with:
     ```bash
     npm test
     ```

---

✅ After following these steps, the project will be fully functional for frontend development and testing.


## 4. Backend

### 4.1 Backend Architecture
*(Describe the backend structure: server, database, APIs, authentication methods, etc.)*

---

## 5. Mobile

### 5.1 Mobile Architecture
*(Explain how to run and view the frontend project locally. Include necessary setup steps.)*


### 5.2 Viewing Instructions
*(Explain how to run and view the mobile app locally. Include necessary setup steps.)*



