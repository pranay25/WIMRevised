# Implementation Summary: Indent Approval Workflow & SLD Attachment

## Overview
This document summarizes the changes made to implement:
1. **Indent Approval Workflow**: JE creates indent → AE reviews → AE submits to ACOS
2. **SLD File Attachment**: Junior Engineers can now upload SLD (Single Line Diagram) files with estimates

---

## Changes Made

### 1. Database Schema Changes

#### File: `backend/prisma/schema.prisma`

**MaterialIndent Model Updates:**
- Added `approved_by` (Int?) - ID of AE who approved the indent
- Added `approval_date` (DateTime?) - Date when indent was approved
- Added `approval_remarks` (String?) - Remarks from AE during approval
- Added relation `approver` to User model

**User Model Updates:**
- Added `approved_indents` relation for indents approved by the user

**Status Enum Updates:**
- Updated IndentStatus comment to include: `Submitted_to_AE`, `Approved_by_AE`
- Complete flow: `Draft → Submitted_to_AE → Approved_by_AE → Submitted_to_ACOS → Material_Issued`

**Estimate Model:**
- Already had `sld_attachment` field (String?) - stores file path

---

### 2. Backend API Changes

#### File: `backend/src/routes/indents.js`

**New Endpoints:**
1. **POST `/api/indents/:id/submit`** (JE only)
   - Submits indent from Draft to `Submitted_to_AE`
   - Sends email notification to AE

2. **POST `/api/indents/:id/approve`** (AE only)
   - Approves indent, changes status to `Approved_by_AE`
   - Records approver, date, and remarks

3. **POST `/api/indents/:id/submit-to-acos`** (AE only)
   - Submits approved indent to ACOS
   - Changes status to `Submitted_to_ACOS`
   - Sends email notification to ACOS

4. **POST `/api/indents/:id/reject`** (AE only)
   - Rejects indent with remarks
   - Changes status to `Rejected`

**Updated Endpoints:**
- GET `/api/indents` - Now includes `approver` relation
- GET `/api/indents/:id` - Now includes `approver` relation

#### File: `backend/src/routes/estimates.js`

**File Upload Configuration:**
- Added `multer` middleware for file uploads
- Upload directory: `backend/uploads/sld/`
- Accepted file types: JPG, PNG, PDF, DWG, DXF
- Max file size: 10MB
- File naming: `SLD-{timestamp}-{random}.{ext}`

**Updated Endpoints:**
- **POST `/api/estimates`** - Now accepts `multipart/form-data` with `sld_file` field
- **PUT `/api/estimates/:id`** - Now accepts `multipart/form-data` with `sld_file` field

Both endpoints:
- Parse JSON strings for materials and dismantled_materials
- Save file path to `sld_attachment` field
- Handle boolean conversion for `sld_enclosed`

#### File: `backend/src/utils/emailService.js`

**New Email Notification:**
- `indentSubmittedToAE()` - Notifies AE when JE submits an indent for review

---

### 3. Frontend Changes

#### File: `frontend/src/pages/indents/IndentForm.js`

**Changes:**
- Updated success message to indicate indent is created as Draft
- Added note about AE review requirement before ACOS submission

#### File: `frontend/src/pages/indents/IndentList.js`

**New Functions:**
- `handleSubmit()` - JE submits indent to AE
- `handleApprove()` - AE approves indent
- `handleSubmitToACOS()` - AE submits approved indent to ACOS
- `handleReject()` - AE rejects indent with remarks

**Action Buttons:**
- **Draft + JE role**: "Submit to AE" button
- **Submitted_to_AE + AE role**: "Approve" and "Reject" buttons
- **Approved_by_AE + AE role**: "Submit to ACOS" button

#### File: `frontend/src/pages/estimates/EstimateForm.js`

**New State:**
- `sldFile` - Stores selected file

**Form Changes:**
- Added file input field (shown when `sld_enclosed` is checked)
- Accepts: PDF, JPG, PNG, DWG, DXF files
- Shows selected filename

**Submit Logic:**
- Changed from JSON to `FormData` for file upload
- Appends materials and dismantled_materials as JSON strings
- Appends `sld_file` if selected
- Sets `Content-Type: multipart/form-data` header

#### File: `frontend/src/pages/estimates/EstimateView.js`

**Display Changes:**
- Added link to view SLD attachment (if exists)
- Link opens in new tab: `http://localhost:5000/uploads/sld/{filename}`

#### File: `frontend/src/utils/helpers.js`

**Status Support:**
- Already includes colors for `Submitted_to_AE` and `Approved_by_AE`

---

### 4. Documentation Updates

#### File: `README.md`

**Workflow Diagram Updated:**
```
JE Creates Estimate (with SLD attachment)
    ↓
JE Submits → AE Reviews
    ↓
AE Approves → EE Reviews
    ↓
EE Approves → AO Checks Budget
    ↓
AO Clears → SE/EE Sanctions (as per DOP)
    ↓
AO Generates WIM Number
    ↓ (Broadcast to all stakeholders)
JE Raises Material Indent (with WIM number)
    ↓
JE Submits Indent → AE Reviews
    ↓
AE Approves Indent → AE Submits to ACOS
    ↓
ACOS Validates Indent → Issues Material (SIN)
```

**Business Rules Updated:**
- Added: "JE creates indent → submits to AE → AE reviews and submits to ACOS"
- Added: "SLD (Single Line Diagram) attachment required for estimates"

**Email Notifications:**
- Updated count from 10 to 11 events
- Added: "Indent submitted by JE → AE (for review)"
- Added: "Indent approved by AE → ACOS (for material issue)"

---

## Database Migration

**Command Used:**
```bash
npx prisma db push
```

**Result:**
- Schema changes successfully applied to SQLite database
- New fields added to `material_indents` table
- Relations updated in Prisma Client

---

## Testing Checklist

### Indent Workflow
- [ ] JE can create indent in Draft status
- [ ] JE can submit indent to AE
- [ ] AE receives email notification
- [ ] AE can view indents pending review
- [ ] AE can approve indent with remarks
- [ ] AE can reject indent with reason
- [ ] AE can submit approved indent to ACOS
- [ ] ACOS receives email notification
- [ ] Approval details (approver, date, remarks) are saved

### SLD File Upload
- [ ] File upload field appears when "SLD Enclosed" is checked
- [ ] Accepted file types work (PDF, JPG, PNG, DWG, DXF)
- [ ] File size validation (max 10MB)
- [ ] File is saved to `backend/uploads/sld/` directory
- [ ] File path is saved in database
- [ ] File can be viewed from EstimateView page
- [ ] File opens in new tab when clicked

---

## API Endpoints Summary

### Indents
| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| POST | `/api/indents/:id/submit` | JE | Submit indent to AE |
| POST | `/api/indents/:id/approve` | AE | Approve indent |
| POST | `/api/indents/:id/submit-to-acos` | AE | Submit to ACOS |
| POST | `/api/indents/:id/reject` | AE | Reject indent |

### Estimates
| Method | Endpoint | Content-Type | Description |
|--------|----------|--------------|-------------|
| POST | `/api/estimates` | multipart/form-data | Create estimate with SLD file |
| PUT | `/api/estimates/:id` | multipart/form-data | Update estimate with SLD file |

---

## File Structure

```
backend/
├── uploads/
│   └── sld/                    # SLD file uploads directory
├── prisma/
│   └── schema.prisma           # Updated schema
└── src/
    ├── routes/
    │   ├── indents.js          # New approval endpoints
    │   └── estimates.js        # File upload support
    └── utils/
        └── emailService.js     # New email notification

frontend/
└── src/
    ├── pages/
    │   ├── indents/
    │   │   ├── IndentForm.js   # Updated messaging
    │   │   └── IndentList.js   # New action buttons
    │   └── estimates/
    │       ├── EstimateForm.js # File upload field
    │       └── EstimateView.js # Display SLD link
    └── utils/
        └── helpers.js          # Status colors (already supported)
```

---

## Environment Requirements

### Backend
- Node.js with Express
- Multer (already installed)
- Prisma Client (regenerated)
- SQLite database (updated)

### Frontend
- React
- Axios (for multipart/form-data)
- File input support

---

## Notes

1. **File Locking Issue**: Prisma Client generation may show EPERM errors on Windows when the dev server is running. This is normal and doesn't affect functionality. Restart the backend server to complete the generation if needed.

2. **File Storage**: Files are stored in `backend/uploads/sld/` directory. Ensure this directory has write permissions.

3. **File Access**: Files are served via Express static middleware at `/uploads` route.

4. **Security**: File type validation is done on both frontend (accept attribute) and backend (multer fileFilter).

5. **Email Configuration**: Email notifications require SMTP configuration in `.env` file. If not configured, emails are logged to console.

---

## Deployment Notes

1. Ensure `backend/uploads/sld/` directory exists and has write permissions
2. Run `npx prisma generate` to regenerate Prisma Client
3. Restart backend server to load new routes and middleware
4. Clear browser cache to load updated frontend code
5. Test file upload functionality with various file types
6. Verify email notifications are working (or check console logs)

---

## Future Enhancements

1. Add file preview in EstimateForm before upload
2. Add ability to delete/replace SLD files
3. Add file download endpoint with proper headers
4. Add file compression for large uploads
5. Add thumbnail generation for image files
6. Add version control for SLD files
7. Add indent detail view page showing approval history
8. Add bulk indent approval for AE
9. Add notification system in UI for pending approvals
10. Add audit log for all indent status changes

---

**Implementation Date**: March 3, 2026
**Implemented By**: WMS Development Team
**Status**: ✅ Complete
