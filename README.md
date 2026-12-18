# CampusFlow Student Management System

College CI/CD demonstration using GitHub, Jenkins, Docker and Postman/Newman.

Features: dashboard, student CRUD, attendance, marks, fees, timetable, reports, CSV export and DEV/TEST/PROD environment display. Data is persisted to a JSON file on a separate Docker volume per environment.

Local run: `npm install` then `npm start`; open http://localhost:3000.

Newman: `npx newman run tests/student-api.json --env-var "baseUrl=http://localhost:3000" --env-var "expectedEnvironment=development"`.

Jenkins deployment ports: DEV 3001, TEST 3002, PROD 3003. Pipeline deploys and tests DEV and TEST, waits for production approval, then deploys and tests PROD.

Academic demo only: JSON storage, no authentication or production database. Do not enter real confidential student data.
