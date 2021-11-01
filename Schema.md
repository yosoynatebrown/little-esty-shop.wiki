customers -- no foreign keys, has_many invoices


invoice_items -- belongs to items and to invoices (many to many?)


invoices -- invoices belongs to customers (one to many), has many items through invoice_items, has many invoice_items, has many transactions


items -- has many invoices, through invoice items, has many invoice_items, belongs to merchant (one to many)

merchants -- has many items (no other relationship)

transactions -- belongs_to invoices
