# Logistics Management

A logistics and parcel management application built with **Zoho Creator**. It supports customer orders, shipment tracking, agent assignment, vehicle management, payments, cancellations, delivery updates, and operational reporting.

## Overview

The application provides separate workflows for customers and administrators. Customers can create shipment orders, track parcels, view payment details, and cancel orders. Administrators and delivery agents can manage assignments, update order statuses, record delays or issues, process payments, and monitor available or on-duty agents.

## Features

- Customer order booking and management
- Sender, receiver, pickup, and delivery details
- Parcel package dimensions and weight records
- Pickup and delivery accessorial services
- Courier type and delivery service selection
- Price calculation based on distance, weight, packages, and special services
- Tracking ID generation and shipment status tracking
- Order statuses including Booked, Picked, In Transit, Out for Delivery, Delivered, and Cancelled
- Agent information, vehicle details, availability, and leave applications
- Agent assignment to customer orders
- Payment mode and payment status management
- Cancellation requests, cancellation charges, and refund details
- Delay and delivery exception recording
- Order issue reporting
- OTP and notification integrations
- Admin dashboards and role-based reports

## Main Modules

- **Customer Order** — Create and manage parcel shipment orders
- **Package Details** — Store package quantity, dimensions, weight, and parcel value
- **Agent Master** — Maintain agent profiles, vehicle information, and availability
- **Agent Access** — Manage agent access and operational details
- **Track Your Parcel** — Search and view shipment progress using tracking information
- **Status Updating** — Update shipment progress and status timestamps
- **Delayed Status** — Record estimated and actual delivery dates
- **Cancel Order** — Manage cancelled shipments and refund calculations
- **Order Issue** — Record delivery or shipment problems
- **Payment Details** — Manage invoices, payment modes, and payment status
- **Agent Leave Application** — Submit and review agent leave requests
- **Kilo Metre (KM)** — Store distance and rate details for pricing

## Dashboards and Reports

The application includes customer-facing views and administrator reports for:

- All customer orders
- Personal order details
- Package details
- Agent information and availability
- On-duty and unavailable agents
- Scheduled orders
- Parcel payments
- Tracking information
- Cancelled orders
- Shipment statuses
- Delivery delays
- Order issues
- Leave applications

## Repository Structure

```text
.
├── README.md
└── Logistics_Management_Zoho Creator.ds
```

`Logistics_Management_Zoho Creator.ds` is the exported Zoho Creator application definition.

## Installation and Deployment

1. Sign in to your Zoho Creator account.
2. Open the Zoho Creator application import or migration option.
3. Import `Logistics_Management_Zoho Creator.ds`.
4. Review and configure app permissions, roles, forms, workflows, and reports.
5. Update any account-specific integrations, connections, or credentials.
6. Test the complete shipment lifecycle before publishing.

## Configuration

Before deployment, configure:

- Zoho Creator forms and user roles
- Customer and agent permissions
- Agent and vehicle master data
- Courier types and service rates
- Distance, weight, and package pricing rules
- Payment methods
- OTP and SMS settings
- Email notification settings
- Twilio or other external integration connections
- Workflow and notification permissions

## Typical Shipment Workflow

1. A customer creates a shipment order.
2. Pickup and delivery information is recorded.
3. Parcel details, dimensions, weight, and services are added.
4. The system calculates delivery charges.
5. An agent and vehicle are assigned.
6. Shipment status is updated from Booked to Delivered.
7. Payment details are recorded.
8. Exceptions, delays, cancellations, or issues are processed when required.

## Security

- Use role-based access for customers, agents, and administrators.
- Store passwords and API credentials only in secure Zoho connections or environment settings.
- Do not commit private keys, access tokens, or personal information.
- Restrict reports containing customer addresses and payment information.

## Contributing

Contributions are welcome. When proposing changes:

1. Fork the repository.
2. Create a feature branch.
3. Test all affected shipment, agent, payment, and tracking workflows.
4. Submit a pull request with a clear description of the changes.

## License

License information has not yet been provided in this repository.