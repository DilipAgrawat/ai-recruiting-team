# Invoice template (files-only mode)

Fill every `{{field}}` from recorded data. If a field is unknown, ask for it. Never guess amounts, addresses or tax.

```
INVOICE {{invoice_no}}

From:   {{agency_name}}
        {{agency_address}}
        {{agency_email}} · {{agency_phone}}
        {{agency_tax_id_if_any}}

Bill to: {{client_legal_name}}
         {{client_address}}
         Attn: {{finance_contact_name}} ({{finance_contact_email}})

Invoice date: {{invoice_date}}          Due date: {{invoice_due}}
Payment terms: Net {{payment_terms_days}} days
Client reference / PO: {{po_number_if_any}}

| Description | Amount |
|---|---|
| Permanent placement fee: {{candidate_name}}, {{role_title}} (start date {{start_date}}) | |
| Fee basis: {{fee_pct}}% of first-year base salary {{currency}} {{salary}} | {{currency}} {{fee_amount}} |
| {{tax_label_if_any}} ({{tax_rate}}%) | {{currency}} {{tax_amount}} |
| **Total due** | **{{currency}} {{total}}** |

Guarantee: {{guarantee_days}}-day {{replacement_or_rebate}} guarantee from the start date, per our terms of business dated {{terms_date_if_known}}.

Payment details: {{bank_or_payment_instructions}}
Please quote {{invoice_no}} with your payment.

Thank you for working with {{agency_name}}.
```

## Covering email (short)

> Subject: invoice {{invoice_no}}, {{candidate_name}} placement
>
> Hi {{finance_first_name}},
>
> Please find attached invoice {{invoice_no}} for {{candidate_name}}'s placement as {{role_title}}, who started on {{start_date}}. The total is {{currency}} {{total}}, due {{invoice_due}}.
>
> Any questions, just reply here.
>
> {{sign_off}}
