On this page is the main features found within the POOLD app, their implementation, and functional requirement justification. This page will update as the project progresses.

### Order Creation
- When creating an order, the organizer specifies the order deadline, shopping date and pickup location/time. By communicating these details to the buyers, they have the transparency to decide for themselves whether they are comfortable with the pickup location and can make the pickup time (FR-3, FR-7).

- When creating an order, the organizer has the option to select a store (currently only Costco), then search that branch's loaded products. This saves the organizer from typing item details by hand and speeds up order creation (FR-7, FR-12, FR-17). Manual entry is always available for users.

- Orders have a minimum spending of $333 because of the break-even minimum.

- The organizer can choose whether to claim a share of their own order. Organizer shares are optional, so buyers can claim every share. The organizer's compensation is set by the app: $50, or 10% of buyers' groceries if that is more. It is built into the price shown to buyers rather than negotiated per order (FR-21).

- Organizing and buying are separate sides of the app, each with its own home screen and tabs, so a user can switch between running an order and joining one.

### Joining an Order
- Buyers find orders on the Discover tab and can see the order's pickup details before committing (FR-3, FR-9).
- Buyers claim shares of the items in an order. Splitting items into shares lets a pack that is too big for one person be divided among several buyers (FR-12, FR-13).
- When joining, a buyer saves a test card. Nothing is charged while the order is open as the project is in its MVP form.

### Order Confirmation
- When the deadline passes and shares close, each buyer's card receives a hold for the cost of their shares plus a 5% service fee. This collects payment commitment before the organizer buys anything, which reduces the organizer's upfront cost risk (FR-22).
- Buyers receive a pickup code, which the organizer sees on the hand-out screen to confirm each buyer collected their items (FR-26, FR-28).

### Individual Receipts
- Once finished shopping, the buyer must upload the receipt of the grocery order, as well as an image of the shopping cart. This reinforces the trust between buyers and organizers.
- During pickup, each buyer shows the organizer their personal receipt to easily communicate the shares of each user (FR-14).

### Money Management
- Stripe is intended to be used for transactions, all payments currently are test-mode only. Stripe was chosen as it allows immediate withdrawal of money. 
- Buyers pay the store price plus a 15% markup, plus a 5% service fee on that total to cover card processing.
- Starting shopping charges the card holds and pays the organizer the store cost of the buyers' shares. The organizer pays for their own share at the store.
- After hand-out, the organizer earns $50 or 10% of buyers' groceries, whichever is greater. POOLD breaks even at about $333 of groceries for four paying members (FR-21).
- A buyer who misses pickup receives a no-show mark. If the organizer never reaches pickup, the order is cancelled and every buyer is fully refunded.

### Account Verification
- Accounts require an @uvic.ca email address, which ties every user to the university community and builds trust between strangers meeting for pickup (FR-1). Local demo accounts are the only exception.
- "Forgot password?" emails a six-digit code.
- Sign-in attempts are rate-limited per person rather than per network.