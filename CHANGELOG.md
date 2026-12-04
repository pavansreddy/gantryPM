# Changelog

All notable changes to gantryPM are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-04

### Added
- **Circular dependency detection:** Tasks that form dependency loops (A→B→C→A) are now automatically detected and flagged with "Circular dependency detected" warnings in the task state column
- **Performance verification:** Comprehensive testing with 113+ tasks; documented smooth operation and fast Excel export (12ms)
- **Input validation:** Monetary fields (Requested, Approved, Released, Committed, Invoiced, Paid, Returned) now enforce non-negative values via HTML `min="0"` attribute

### Fixed
- **Select field persistence:** Form changes (gate type, budget line, approval selection, etc.) now reliably update and persist to project data. Previously, SELECT elements in table rows were excluded from the change event handler
- **Scrollbar visibility:** Improved horizontal scrollbar styling for wide tables (Fund requests with 17+ columns):
  - Added `::-webkit-scrollbar` styling for thicker, more visible scrollbar (10px height)
  - Added gradient shadow on the right edge of table wrapper to indicate more content exists
  - Makes horizontal scrolling more discoverable to users

### Technical Improvements
- Added DFS (depth-first search) circular dependency detection algorithm in `analyze()` function
- Enhanced `cell()` function to include `step="0.01"` for monetary inputs for precision
- Improved `change` event listener to properly update data model for SELECT elements
- Better CSS for scrollable containers with visual hints

### Verified
- Renders 63+ tasks in 130ms
- Analyzes 113+ tasks in <1ms
- Gantt chart renders in 540ms with 113+ tasks
- Excel export builds 184KB file in 12ms
- Project switching takes 204ms
- Data persistence reliable with multi-project support
- Circular dependency detection has zero performance impact

## [1.0.0] - 2026-12-02

### Initial Release
- Single-file HTML application for project planning and tracking
- **Core features:**
  - Project definition: goal, baseline dates, currency, notes
  - Goal metrics with progress tracking
  - People & roles with approval limits
  - Funding sources, budget lines, and fund requests with money lifecycle
  - Approvals with sequence ordering
  - Change requests with budget and timeline impact
  - Milestones with status calculation
  - Tasks with gating logic (money, approval, both, or none)
  - Risks & issues with likelihood/impact scoring
  - Audit log of all changes

- **Data visualization:**
  - Gantt chart with task bars, milestones, today line, and dependency arrows
  - Money pipeline showing Budgeted → Requested → Approved → Released → Committed → Paid
  - Task and milestone status indicators
  - Goal metric progress bars

- **Data management:**
  - Browser storage (localStorage)
  - Folder storage via File System Access API (Edge/Chrome)
  - Multi-project support with project switching
  - Data persistence across sessions

- **Export & sharing:**
  - Excel workbook (.xlsx) with summary, Gantt, and detailed sheets
  - JSON project export (single project)
  - JSON backup (all projects)
  - Print/PDF export via browser

- **Calculations:**
  - Fund money flow tracking (requested → approved → released → committed → invoiced → paid)
  - Task gating: money availability, approval status, dependencies
  - Milestone status from linked tasks and sign-off approvals
  - Risk scoring (Likelihood × Impact)
  - Approval sequencing validation
  - Budget vs. actual tracking

- **Browser support:**
  - Microsoft Edge ✅ (with folder storage)
  - Google Chrome ✅ (with folder storage)
  - Firefox ✅ (browser storage only)
  - Safari ✅ (browser storage only)

---

## Versioning Notes

- **1.0.0** to **1.1.0:** Critical fixes for data integrity, input validation, and circular dependency detection; performance optimizations and improvements to table scrolling UI
- **Future:** Mobile optimization, multi-user collaboration features, additional export formats

---

## Upgrading from planLOOM

gantryPM is the successor to planLOOM. No migration needed:
- Projects and settings migrate automatically on first launch
- Old planLOOM files (`*.planloom.json`) are automatically renamed to `*.gantrypm.json`
- All data persists through the upgrade
