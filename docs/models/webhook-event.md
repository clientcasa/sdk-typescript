# WebhookEvent

## Example Usage

```typescript
import { WebhookEvent } from "@clientcasa/sdk/models";

let value: WebhookEvent = "testimonial_received";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"booking_created" | "booking_rescheduled" | "booking_cancelled" | "booking_completed" | "booking_no_show" | "booking_no_show_taken_back" | "invoice_sent" | "invoice_revised" | "invoice_due_soon" | "invoice_overdue" | "invoice_paid" | "invoice_payment_failed" | "invoice_disputed" | "invoice_dispute_closed" | "invoice_closed_payment_received" | "invoice_payment_reminder" | "payment_received" | "payment_refunded" | "payment_applied" | "payment_unapplied" | "payment_deleted" | "payment_chargeback" | "receipt_sent" | "schedule_deposit_ready" | "schedule_installment_due" | "schedule_installment_paid" | "schedule_completed" | "payment_plan_invoice_prepared" | "invoice_auto_drafted" | "payment_plan_reopened" | "payment_plan_sending_paused" | "document_processed" | "document_action_created" | "document_action_approved" | "document_needs_review" | "document_failed" | "client_created" | "newsletter_subscribed" | "newsletter_unsubscribed" | "contact_created" | "project_created" | "project_stage_changed" | "todo_created" | "todo_updated" | "todo_scheduled" | "todo_started" | "todo_completed" | "todo_reopened" | "todo_cancelled" | "todo_restored" | "todo_merged" | "plan_template_applied" | "project_event_date_changed" | "project_act_recorded" | "time_entry_created" | "lead_created" | "client_won" | "client_lost" | "lead_status_changed" | "invoice_viewed" | "milestone_approaching" | "timer_running_reminder" | "contract_sent" | "contract_viewed" | "contract_signed" | "contract_recipient_signed" | "contract_countersigned" | "contract_completed" | "contract_expired" | "contract_voided" | "form_submission_completed" | "smart_file_sent" | "smart_file_email_requested" | "smart_file_viewed" | "smart_file_accepted" | "smart_file_completed" | "smart_file_expired" | "subscription_payment_failed" | "payout_paid" | "payout_failed" | "event_day_created" | "event_day_published" | "event_day_archived" | "timeline_item_completed" | "timeline_reminder_sent" | "invoice_refunded" | "contract_amended" | "receipt_viewed" | "follow_up_due" | "payment_processing" | "client_reply" | "client_revision_requested" | "email_delivery_failed" | "sale_completed" | "sale_refunded" | "sale_disputed" | "sale_dispute_closed" | "sale_voided" | "sale_receipt_sent" | "sale_viewed" | "recurring_billing_restarted" | "auto_charge_skipped" | "smart_file_billing_reviewed" | "proposal_payment_terms_saved" | "credit_note_issued" | "credit_note_applied" | "credit_note_unapplied" | "credit_note_voided" | "tax_deadline_upcoming" | "reminder_sent" | "testimonial_received" | "testimonial_published" | "package_purchased" | "membership_started" | "membership_ended" | Unrecognized<string>
```