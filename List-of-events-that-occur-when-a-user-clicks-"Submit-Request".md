* Display system satisfaction survey. User fills out survey and submits. This creates - 
  - Response record
  - QuestionResponse records for each answer

* Survey results email sent to user

* ServiceRequest status changed from draft to submitted

* ServiceRequest submitted_at and original_submitted_date are set

* SubServiceRequest status is set to submitted. The following attributes are also set:
  * submitted_at
  * recent_submitted_by
  * org_tree_display

* PastStatus record created for the ServiceRequest draft status

* Arm minimum_visit_count and minimum_subject_count set

* Notification email sent to user containing ProjectRole and ServiceRequest details

* Notification email(s) sent to service provider(s) according to submission email configuration at each org level, containing details on:
  * ProjectRole
  * ServiceRequest
  * SubServiceRequest

* Confirmation page displays to user

* System checks Epic synchronization status and displays status indicator



