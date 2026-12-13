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

**Customer Dashboard View**

<img width="1917" height="873" alt="image" src="https://github.com/user-attachments/assets/12227a18-f720-408b-aace-ae7f4c851d46" />


- **Customer Order** — Create and manage parcel shipment orders

<img width="1917" height="878" alt="Screenshot 2026-12-13 012556" src="https://github.com/user-attachments/assets/4e213a4a-ad5c-4173-a99b-03397580b9f0" />

<img width="1917" height="877" alt="Screenshot 2026-12-13 012729" src="https://github.com/user-attachments/assets/8eef6dc0-190d-4849-bf2a-b0b1664195ab" />


- **Package Details** — Store package quantity, dimensions, weight, and parcel value

<img width="1917" height="888" alt="Screenshot 2026-12-13 164941" src="https://github.com/user-attachments/assets/183c76a9-3bd5-4566-83bc-6bb5aa86346c" />

<img width="1917" height="881" alt="Screenshot 2026-12-13 165140" src="https://github.com/user-attachments/assets/bc942258-21dd-41e0-8cf0-26274e66cb8b" />

 
- **Agent Master** — Maintain agent profiles, vehicle information, and availability

  <img width="1917" height="913" alt="image" src="https://github.com/user-attachments/assets/fa4df234-7adc-4ab1-9c04-3c591214844b" />

  <img width="1911" height="917" alt="image" src="https://github.com/user-attachments/assets/6040c174-268d-4c69-a9c3-7d4b2ca5cf2e" />


- **Agent Access** — Manage agent access and operational details

  <img width="1917" height="907" alt="image" src="https://github.com/user-attachments/assets/2dcbe3e8-2aa5-4bb8-b5a7-d4a7d4b750ed" />

- **Track Your Parcel** — Search and view shipment progress using tracking information

<img width="1907" height="906" alt="image" src="https://github.com/user-attachments/assets/be5f7c20-0ec0-4a88-ad68-3c86b5ddfea1" />

- **Status Updating** — Update shipment progress and status timestamps

- <img width="1912" height="911" alt="image" src="https://github.com/user-attachments/assets/69e3561b-1654-4996-a330-0c63c3037d08" />

- **Delayed Status** — Record estimated and actual delivery dates

  <img width="1912" height="908" alt="image" src="https://github.com/user-attachments/assets/29f3bc2f-3b0e-4501-a80c-9b20762a1862" />

- **Cancel Order** — Manage cancelled shipments and refund calculations

<img width="1917" height="915" alt="image" src="https://github.com/user-attachments/assets/2915273f-2e8e-42df-8292-e7dbe3955463" />

- **Order Issue** — Record delivery or shipment problems

<img width="1917" height="912" alt="image" src="https://github.com/user-attachments/assets/9f198766-5d3a-4e4e-a48f-b18159e66e37" />


- **Payment Details** — Manage invoices, payment modes, and payment status

<img width="1916" height="907" alt="Screenshot 2026-12-13 165724" src="https://github.com/user-attachments/assets/1d6031c5-bb3f-4d9e-9819-529879d9b222" />

<img width="1917" height="897" alt="Screenshot 2026-12-13 165819" src="https://github.com/user-attachments/assets/d3c1c7b4-8c8d-46c9-8112-65fa291d1d06" />


- **Agent Leave Application** — Submit and review agent leave requests

<img width="1917" height="911" alt="image" src="https://github.com/user-attachments/assets/286be7eb-ccbe-455e-bb06-baee54a53230" />

- **Kilo Metre (KM)** — Store distance and rate details for pricing

## Dashboards and Reports

The application includes customer-facing views and administrator reports for:

<img width="1900" height="912" alt="Screenshot 2026-12-13 182700" src="https://github.com/user-attachments/assets/0e08236d-6ca7-4769-9ee0-26c65fc6cb74" />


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
