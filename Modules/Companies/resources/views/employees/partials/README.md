# Modules/Companies/resources/views/employees/partials

## Overview
Nine Blade tab partials rendered inside the company employee profile view covering summary metrics, payroll concepts, contract version history, attendance, digital documents, vacations, medical leaves, payroll history, and audit logs.

## Interface
- `tab_resumen.blade.php`: Renders employee summary cards and personal/labor/previsional details with trigger for parent Alpine `isEditModalOpen` [tab_resumen.blade.php:isEditModalOpen].
- `tab_conceptos.blade.php`: Renders Alpine sub-tabs (`haberes`, `descuentos`, `creditos`) for employee payroll items (`CLP`, `UF`, `UTM`, `PERCENTAGE`; `fixed`/`variable`) calling parent `filteredCatalog`, `filteredItems`, `saveItem`, and `deleteItem` [tab_conceptos.blade.php:itemTab].
- `tab_contratos.blade.php`: Displays `EmploymentContract` version table and amendment form posting to `companies.employees.contracts.amend` [tab_contratos.blade.php:showAmendment].
- `tab_asistencia.blade.php`: Displays overtime, absence, delay, and optional `$administrativeDayBalance` KPIs, attendance table, and Alpine modal helpers `openAddModal()`/`openEditModal(record)` [tab_asistencia.blade.php:openAddModal].
- `tab_documentos.blade.php`: Lists `$employee->documents` with signature badges (`sin_firma`, `pendiente_colaborador`, `pendiente_empresa`, `firmado_completamente`), download/delete actions, and upload modal (`isUploadModalOpen`) [tab_documentos.blade.php:isUploadModalOpen].
- `tab_vacaciones.blade.php`: Displays Chilean annual leave balances (`$vacationBalance`, `VacationService::formatDays`, `WorkingDayCalendar::hasCalendarFor`), direct registration form (`companies.employees.vacations.store`), balance settings form (`companies.employees.vacations.settings`), and approve/reject/cancel forms [tab_vacaciones.blade.php:showSettings].
- `tab_licencias.blade.php`: Displays `$medicalLeaveSummary`, `MedicalLeave` registration form (`companies.employees.medical-leaves.store`), resolution/recalculation/cancellation forms, and subsidy breakdown [tab_licencias.blade.php:resolving].
- `tab_liquidaciones.blade.php`: Displays historical `$employee->payrolls` with totals, payslip modal trigger (`selectedPayslip`, `isPayslipModalOpen`), and PDF download links (`companies.employees.payrolls.pdf`) [tab_liquidaciones.blade.php:statusMap].
- `tab_historial.blade.php`: Renders `$employee->logs` audit timeline with expandable `old_values`/`new_values` diffs via `EmployeeLog::$typeLabels` [tab_historial.blade.php:openDetail].

## Invariants
- Each partial's visibility is gated by parent Alpine `tab` state (`resumen`, `conceptos`, `contratos`, `asistencia`, `documentos`, `vacaciones`, `licencias`, `liquidaciones`, `historial`) [tab_resumen.blade.php:x-show] [tab_contratos.blade.php:x-show].
- In `tab_asistencia.blade.php`, setting `status === 'licencia'` forces `isJustified = true` and `justificationType = 'licencia_medica'`, while switching to `'ausente'` resets `'licencia_medica'` to `'inasistencia_injustificada'` [tab_asistencia.blade.php:x-effect].
- Contract amendments, vacation settings, and medical leave mutations require `@can('manageEmployees', $company)`, while vacation registration and approval/rejection/cancellation require `@can('manageRequests', $company)` [tab_contratos.blade.php:@can] [tab_vacaciones.blade.php:@can] [tab_licencias.blade.php:@can].
- Form validation errors are read from named error bags `amendment`, `vacation`, and `leave` [tab_contratos.blade.php:amendmentErrors] [tab_vacaciones.blade.php:vacationErrors] [tab_licencias.blade.php:leaveErrors].

## Side Effects
- Submits `POST`, `PATCH`, and `DELETE` HTTP forms to company employee routes for contract amendments, document deletion, vacation lifecycle/settings, and medical leave lifecycle/subsidy recalculation [tab_contratos.blade.php:route] [tab_documentos.blade.php:route] [tab_vacaciones.blade.php:route] [tab_licencias.blade.php:route].
- Triggers parent Alpine AJAX calls `saveItem()` and `deleteItem(ei.id)` [tab_conceptos.blade.php:saveItem].

## Verification
- Run: `php artisan test`
