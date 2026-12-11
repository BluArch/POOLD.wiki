# Functional Requirements

## Accounts and trust
* **FR-1 (Must):** Users sign up with a verified email. A university email (e.g., uvic.ca) badge is displayed on profiles to build trust
* **FR-2 (Must):** Profiles show display name, photo, and number of completed orders
* **FR-3 (Must):** Buyers must have access to the pickup time and location before contributing to an order so they can determine whether or not they are comfortable with meeting others at that location
* **FR-4 (Should):** Organizers can mark a group as "friends only" (invite link) or "open to community" (discoverable)
* **FR-5 (Should):** Members can rate organizers and organizers can rate members after each order
* **FR-6 (Should):** Users can report a member or organizer, and organizers can remove members from a group

## Group creation and discovery
* **FR-7 (Must):** An organizer can create a group order with: store (e.g., Costco, Walmart), order deadline, purchase date, pickup location and time, and maximum group size
* **FR-8 (Must):** Default and recommended maximum group size is 6, configurable up to 10
* **FR-9 (Must):** Members join through an invite link or by browsing open groups near them
* **FR-10 (Should):** Members can browse open groups filtered by store, pickup location, and date
* **FR-11 (Could):** Recurring groups (weekly or monthly) that auto-open each cycle, since many people shop on a fixed day

## Items, quantities, and splitting
* **FR-12 (Must):** The organizer adds items with name, price, pack size, and total pack count available. Members request a quantity of a share
* **FR-13 (Must):** Items support splittable shares, so a pack that is too big for one person (egg trays, meat, produce, milk) can be divided among members
* **FR-14 (Must):** The app shows each member's running cost
* **FR-15 (Should):** Items are labeled with a perishability indicator and recommended storage (freezer-friendly, shelf life), and the app warns when a share may spoil before use
* **FR-16 (Should):** The organizer can mark portioning responsibility, and the app lists portioning steps for the pickup
* **FR-17 (Could):** Item library of common staples (milk, eggs, chicken, rice, tissues, toilet paper, cereal) with typical pack sizes to speed up order creation

## Costs and payments
* **FR-18 (Must):** The app calculates each member's exact total automatically, including taxes and any shared fees, so no one needs to split a receipt manually
* **FR-19 (Must):** Members can see the amount owed, mark it as paid (e-transfer is the expected method), and the organizer can confirm the payment was received
* **FR-20 (Must):** Dashboard for the organizer showing who has committed, who has paid, and what is outstanding
* **FR-21 (Should):** Optional organizer compensation: a gas/travel share or a small service fee, split transparently across members
* **FR-22 (Should):** Option to collect payment before purchase (to reduce the organizer's upfront cost risk), with the final receipt reconciled afterward
* **FR-23 (Could):** After shopping, the organizer uploads the receipt and the app adjusts shares for price differences or unavailable items

## Changes after commitment
* ** FR-24 (Must):** If an item is out of stock or the price changes, the organizer can update the order and the app notifies all affected members and recalculates totals
* ** FR-25 (Should):** A minimum-participation threshold: the order only proceeds if enough shares are committed, otherwise it is cancelled automatically

## Pickup and logistics
* **FR-26 (Must):** The organizer sets a pickup location and time slot; members confirm they can attend
* **FR-27 (Should):** Suggested safe public pickup points, including UVic campus locations, and a note of walking time from the member's location
***FR-28 (Could):** Pickup check-in so the organizer can mark that a member has picked up their items

## Communication
* **FR-29 (Must):** Push or email notifications for: new group invites, deadline reminders, price or item changes, payment requests, and pickup reminders

## Quality of life features
* **FR-30 (Could):** One-tap reorder of a past group order, inspired by how quickly people reorder on Instacart
* **FR-31 (Could):** Estimated savings display comparing the group price per unit with a typical smaller-pack price