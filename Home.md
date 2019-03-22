# Welcome to the ODOO APS wiki!

Computer based planning and inventory control system using ODOO and external microservice.
The initial phase will include a material control system that attempts to keep adequate inventory levels to assure that required materials are available when needed. It would be applicable in situations of multiple items with complex bills of materials.

## Objectives

* Ensure availability of materials, components and products for planned production and customer delivery
* Maintain the lowest possible level of inventory
* Plan manufacturing activities, delivery schedules and purchasing activities

## Description

The demand for end items is scheduled over a number of time periods and recorded on a master production schedule (MPS). The MPS expresses how much of each item is wanted and when it is wanted. The Bill of Materials (BOM) contains information for part number, description, quantity per assembly, next higher assembly, lead times and quantity per end item. The Inventory Status Records (ISR) contain the status of all items in the inventory inlcuding on hand inventory and scheduled receipts. ODOO APS will determine from master production schedule and the product structure records the gross component requirements; the gross component will be reduced by the available inventory as indicated in the inventory status records.