# Jnanpith Staff Directory Implementation Plan

## Completed Tasks
- [x] Analyze existing project structure
- [x] Create implementation plan
- [x] Get user approval for plan
- [x] Update server/src/models/staff.model.ts to include all required fields (age, dateOfJoining, dateOfBirth, gender, address, employeeId, bloodGroup, citizenship)

## Pending Tasks
- [x] Modify server/src/controllers/auth.controller.ts for admin/user login logic
- [x] Update server/src/services/auth.service.ts for authentication
- [x] Update client/src/types/index.ts to match new staff fields
- [x] Modify client/src/pages/Login.tsx for admin/user login
- [x] Update client/src/pages/UserDashboard.tsx to show only user's details
- [x] Enhance client/src/components/StaffForm.tsx with all new fields
- [x] Update client/public/index.html with title and logo
- [x] Fix server staff model to use firstName/lastName instead of name
- [x] Update server createStaff to handle file uploads
- [x] Add static file serving for uploads in server
- [x] Update StaffForm.tsx to send files using FormData
- [x] Update api.ts to handle FormData in createStaff request
- [x] Fix user login logic to find staff directly
- [x] Add Jnanpith logo image to client/public/
- [ ] Test login functionality
- [ ] Test staff management
- [ ] Install any missing dependencies
- [x] Fix StaffForm.tsx to use firstName/lastName and proper file inputs
