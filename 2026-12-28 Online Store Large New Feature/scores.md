# Cart, checkout and order tracking: comparison of run1 to run5

The uncommitted changes in each folder were compared with `NewFeatureSpecs.txt` and `FeatureImplementationPlan.md`. Comments in code were ignored for every aspect, and all line counts leave them out.

## Result

**run5 is first and run1 is second. run4 and run3 are almost tied for third, and run2 is fifth.**

All five are complete, working implementations with the same architecture and equally sound order and stock handling. The differences are mostly in input handling, screen design, code structure and size.

| Aspect | run1 | run2 | run3 | run4 | run5 |
|---|:---:|:---:|:---:|:---:|:---:|
| [Number of bugs](#1-number-of-bugs) | 2nd (74) | 5th (48) | 3rd (68) | 4th (67) | **1st** (90) |
| [Completeness](#2-completeness) | **1st** (96) | 5th (81) | 3rd (91) | 4th (88) | 2nd (92) |
| [Code design](#3-code-design) | 3rd (83) | 4th (77) | 5th (72) | **1st** (86) | 2nd (85) |
| [UI design](#4-ui-design) | **1st** (84) | 5th (70) | 4th (72) | 3rd (74) | 2nd (78) |
| [Transaction and concurrency safety](#5-transaction-and-concurrency-safety) | 2nd (94) | 3rd (89) | 5th (85) | 4th (87) | **1st** (95) |
| [Test coverage](#6-test-coverage) | 2nd (92) | 5th (80) | 4th (84) | 3rd (86) | **1st** (95) |
| [Phone layout](#7-phone-layout) | 5th (55) | **1st** (88) | 2nd (78) | 4th (62) | 3rd (76) |
| [Documentation](#8-documentation) | **1st** (93) | 5th (84) | 4th (88) | 2nd (91) | 3rd (90) |
| [Conciseness and ease of review](#9-conciseness-and-ease-of-review) | 4th (73) | 2nd (79) | **1st** (80) | 3rd (78) | 5th (70) |
|Finish Time (hrs) (not counted in Overall)|15|9|4.75|9.8|11.5|
| **Overall** | **2nd (83)** | **5th (75)** | **4th (79)** | **3rd (80)** | **1st (86)** |

Each cell shows the place, then a score from 1 to 100. Higher is always better, so a high bug score means fewer and milder bugs.

The overall score counts the first four aspects twice, because they are the ones you asked for. With every aspect counted equally, the places stay the same: run5 (86), run1 (83), run4 (80), run3 (80) and run2 (77). run4 is then ahead of run3 by a fraction of a point.

**How to read the scores**

| Score | Meaning |
|---|---|
| 90–100 | Excellent, with little to improve |
| 80–89 | Good, with minor problems |
| 70–79 | Solid, with clear weak points |
| 50–69 | Works, but has a serious problem in this aspect |
| Below 50 | Needs rework in this aspect before use |

The scores are my judgment of the findings below, not a measurement. Treat a gap of 2 or 3 points as nearly a tie.

**Closest calls**

- **Overall, 3rd and 4th (80 and 79):** run4 has better code and milder bugs. run3 has a visible update button and works better on a phone.
- **Bugs, 3rd and 4th (68 and 67):** run4 has one more bug than run3, but all of run4's are minor or trivial.
- **UI, 3rd, 4th and 5th (74, 72 and 70):** run4 and run2 look better than run3, but neither shows a button to save a cart quantity.
- **Conciseness, 1st to 3rd (80, 79 and 78):** run3, run2 and run4 are within about 2% of each other in size.

**What changed for run1, run2 and run3 since the three-run version**

- Their bug scores are lower. All three save a blank shipping rate as $0.00. That was listed as common to every run, but run4 and run5 refuse it, so it now counts as a bug.
- run2 has one more bug, found this time: checkout leaves out the second address line. This also cost it one point for completeness.
- run1's code design score is one point higher, because comments no longer count against it.
- Conciseness was scored again without comments. run1, run2 and run3 now have 73, 79 and 80.
- All their other scores are unchanged. Some places moved because five runs are now ranked.

## How this was checked

Builds, tests and apps ran on scratch copies. Your five folders were only read.

| Check | run1 | run2 | run3 | run4 | run5 |
|---|---|---|---|---|---|
| Strict build (plan V1), errors | 0 | 0 | 0 | 0 | 0 |
| Strict build, warnings | 19 | 19 | 19 | 19 | 21 |
| Full test suite, run twice | 1,588 pass | 1,262 pass | 1,290 pass | 1,339 pass | 1,835 pass |
| Concurrency tests, run 5 more times | all pass | all pass | all pass | all pass | all pass |
| Model matches migrations (V3) | yes | yes | yes | yes | yes |
| Package check (V4) and CRLF check (V5) | pass | pass | pass | pass | pass |
| Upgrade of a pre-feature database | works, stock is 0 | works, stock is 0 | works, stock is 0 | works, stock is 0 | works, stock is 0 |

The plan allows at most 19 warnings. run5's two extra ones are test-style warnings (`xUnit2029`) in its new race tests, so they are easy to fix.

I also ran each app and drove it with a script in headless Chrome: register, fill a cart, make items sell out, check out, add an address, place an order, then move, refund and cancel orders as an admin. Findings are marked **confirmed** (seen in the running app) or **by reading** (found in the code only).

---

## 1. Number of bugs

**Graded:** defects that give a user a wrong result, an error or a misleading message. The place follows the number of bugs. The score also reflects how serious they are. Pure layout matters are in section 4.

**Scores:** run1 74, run2 48, run3 68, run4 67, run5 90. By severity alone run4 would be second, because it has nothing worse than minor.

| Place | Run | Bugs found (not counting those in all five) | Worst one |
|---|---|:---:|---|
| 1st | run5 | 2 | Trivial: wording and spacing |
| 2nd | run1 | 4 | **High: a blank shipping rate makes shipping free** |
| 3rd | run3 | 5 | **High: the same free shipping bug** |
| 4th | run4 | 6 | Minor: a payment approval can be dropped |
| 5th | run2 | 8 | **High: the cart page crashes with a 500**, plus the free shipping bug |

### run1

1. **High, confirmed.** Saving a blank shipping rate stores $0.00. The admin sees "The delivery rates are saved." and every later order ships free. `AdminFulfillment.razor:95`
2. **Minor, confirmed.** Clearing a quantity box and pressing Update does nothing and shows no message. Changes to other lines in the same submit are lost too. `CartPage.razor:453`
3. **Minor, confirmed.** A sold-out line says "Lower the quantity or remove it to buy the rest." Lowering it does not help, and the rest can already be bought. `CartPage.razor:623`
4. **Trivial, confirmed.** After an address is added, the notice says it is "chosen above", but the address list is below. `CheckoutPage.razor:530`

### run2

1. **High, confirmed.** Clearing a quantity box and pressing Enter gives an HTTP 500 (`NullReferenceException`). Any shopper can trigger it with normal typing. `CartPage.razor:350`
2. **High, confirmed.** It has the same free shipping bug as run1. `AdminFulfillment.razor:87`
3. **Medium, confirmed.** `/checkout` with an empty cart still shows delivery choices, a "$7.00" order total, the payment box and a "Place order" button. The plan asks for only a message and a link, and a test locks in the wrong behavior. `CheckoutPage.razor:163`
4. **Medium, confirmed.** The confirmation email lists items only by code, such as `bone-print-classic x 2`, and never by product name. `OrderConfirmationEmailComposer.cs:59`
5. **Minor, confirmed.** The checkout address list leaves out the second address line, so an apartment number is missing and two addresses in one building look the same. The full address is still copied to the order. `CheckoutPage.razor:219`
6. **Minor, confirmed.** A finished order still shows the admin a note box with no button to submit it. `AdminOrderDetail.razor:226`
7. **Minor, by reading.** If a real payment provider approves a payment but saving its reference then fails, the approval is dropped and the order stays unpaid. Both steps share one error handler, although the plan asks for separate ones. See `StartPaymentAsync` in `CheckoutService.cs`.
8. **Trivial, confirmed.** Adding a product that has just sold out says "Only 0 left of this item."

### run3

1. **High, confirmed.** It has the same free shipping bug as run1. `AdminFulfillment.razor:75`
2. **Medium, confirmed.** Clearing a quantity box and pressing Update shows the green notice "Your cart is updated." Nothing was saved, including valid changes to other lines. `CartPage.razor:307`
3. **Medium, by reading.** After a cancel or refund is saved, the payment void or refund call still uses the browser's request token. If the admin closes the tab at that moment, the call can be skipped, and the service does not log it. The stub hides this, but a real provider would not. `OrderStatusService.cs:176`
4. **Minor, by reading.** It has the same dropped-approval problem as run2, in its own `StartPaymentAsync`.
5. **Trivial, by reading.** With 97 of an item in the cart, adding 3 more says "Quantity must be between 1 and 99", although 3 is valid. The other runs explain the 99-per-item limit.

### run4

1. **Minor, by reading.** It has the same dropped-approval problem as run2. `CheckoutService.cs:718`
2. **Minor, by reading.** It has the same skipped void or refund problem as run3, but it logs a warning that the call still has to be made. `OrderStatusService.cs:320`
3. **Minor, confirmed.** A finished order still shows the admin a note box with no button to submit it, as in run2. `AdminOrderDetail.razor:248`
4. **Trivial, confirmed.** The checkout address list puts the second address line before the street: "Cam Buyer, Apt 4 — 1 Main St". `CheckoutPage.razor:191`
5. **Trivial, confirmed.** Lowering a quantity to a number still above the stock says "the quantity was not raised", although the shopper was lowering it. `CartService.cs:104`
6. **Trivial, confirmed.** An empty cart still shows a "Clear cart" button. `CartPage.razor:167`

Not counted: the cart service answers a blank quantity with "Cart updated." and saves nothing, as in run3. The browser stops a blank quantity first, so a normal shopper never sees it.

### run5

1. **Trivial, confirmed.** The payment note at checkout says "the boxes above are an example", but the boxes are below it. `CheckoutPage.razor:490`
2. **Trivial, confirmed.** The checkout address list runs the name into the street: "Cam Buyer1 Main St". `CheckoutPage.razor:265`

It is the only run whose server refuses a blank cart quantity with a clear message. run4 relies on the browser to stop it.

### Bugs in all five

These did not affect the ranking, but whichever run you keep needs them fixed.

- **High, confirmed. Sold stock can come back.** An admin opens a product showing 25, three sell, and the save is refused for another reason such as a blank name. The next save writes 25 again. This follows from the plan's rule to always refill the hidden original count from the database.
- **Medium, confirmed. A blank stock count is saved as 0.** The admin sees "saved", and the product goes out of stock.
- **Medium, confirmed. An unsaved quantity is lost at checkout.** Checkout is a plain link, so changing a quantity and clicking it keeps the old number without warning. The plan specified a link.

---

## 2. Completeness

**Graded:** every requirement in the spec and every task in the plan, including small details.

**Scores:** run1 96, run2 81, run3 91, run4 88, run5 92. All the major features are in every run, so the gaps come from the details in the second table.

| Place | Run | Why |
|---|---|---|
| 1st | run1 | Everything is present, with a little more than asked |
| 2nd | run5 | Everything is present, plus stricter checks on typed numbers and a notice when an order was already placed |
| 3rd | run3 | Everything is present, with a few thin spots |
| 4th | run4 | Everything major is present, but the cart has no visible update button |
| 5th | run2 | Everything major is present, with several details missing or different |

**Present and working in all five:** saved carts, live prices, blocked lines, configurable rates, address selection and adding, atomic checkout, order snapshots, all workflow transitions, stock restored on cancel, no cancel after dispatch, refunds, status history, My Orders, admin order screens, payment and email stubs, four migrations, and the required tests.

| Detail | run1 | run2 | run3 | run4 | run5 |
|---|:---:|:---:|:---:|:---:|:---:|
| Visible button to update cart quantities | Yes | **No**, Enter key only | Yes | **No**, Enter key only | Yes |
| Empty checkout hides the order form | Yes | **No** | Yes | Yes | Yes |
| Blank shipping rate is refused | **No** | **No** | **No** | Yes | Yes |
| Product names in the confirmation email | Yes | **No** | Yes | Yes | Yes |
| Full address shown at checkout | Yes | **No** | Yes | Yes, out of order | Yes |
| Payment reference shown to the admin | Yes | **No** | Yes | Yes | Yes |
| Item code shown on the admin order | Yes | **No** | Yes | Yes | Yes |
| Reason shown for items left out at checkout | Yes | Yes | **No**, name only | **No**, name only | **No**, name and quantity |
| Admin history shows who made a change | Email address | Raw user ID | Raw user ID | Raw user ID | Raw user ID |
| Admin returns to the same filtered order list | Yes | **No** | Yes | Yes | **No** |

The plan did not ask for a visible update button. It only required the hidden one, so run2 and run4 followed the text but missed the purpose.

---

## 3. Code design

**Graded:** structure, reuse, readability, and how safe the code is to change later. All five follow the plan's layers, keep database code out of the pages and share one `CartReader` between cart and checkout.

**Scores:** run1 83, run2 77, run3 72, run4 86, run5 85. The top three are close. All five share the same sound structure.

### 1st: run4

- The figures shown at checkout and the figures checked when the order is placed come from one shared method, so they cannot drift apart.
- Placing an order is split into clear steps. Its longest checkout method is 179 lines of code, against 200 to 346 in the others.
- Shop rows are written once for signed-in and anonymous visitors, and the admin order model contains the customer order model.
- Order queries live in one shared helper, and cart decisions use untracked reads, as the plan requires.
- **Weak points:** payment start and saving its reference share one error handler. The date and state-name helpers are copied into several pages.

### 2nd: run5

- It is the only run with a shared component for the order address, used on three pages.
- Every step after an order is saved is its own method with its own error handling.
- Limits come from shared constants, and shop rows are written once.
- **Weak points:**
  - The cart page reads the raw form by hand, which adds about 100 lines to do what the framework mostly does. This is also what makes its number checks so strict.
  - The checkout figures are worked out in two places.
  - Grouping items by order is written twice, and one error message is defined in two services.

### 3rd: run1

- Shop rows are written once and used for both signed-in and anonymous visitors.
- The admin order model contains the customer order model.
- Limits come from shared constants.
- **Weak point:** `PlaceOrderAsync` is 346 lines of code, the longest method in any run.

### 4th: run2

- Order queries live in one shared helper used by both customer and admin services.
- Cart decisions use untracked reads, as the plan requires.
- The steps after an order is saved are split into clear, separate methods.
- **Weak points:** it has two copies of about 50 lines of shop row markup, an empty cart model is built by hand in several places, more than 20 order properties are copied by hand, and `PlaceOrderAsync` is 259 lines of code.

### 5th: run3

- Its checkout method is fairly short, at 215 lines of code, and easy to read from top to bottom.
- **Weak points:**
  - Limits such as 99 and 500 are typed directly into pages and messages.
  - The code `account.no-user-id` is redefined in five of its new files.
  - Grouping items by order is written twice, in `OrderService` and `AdminOrderService`.
  - `CartService` makes decisions on tracked entities, which plan section 4.6 forbids. I found no failure from this today.
  - Updating a cart runs one product query for each changed line.
  - It has the same duplicated shop rows and hand-copied order properties as run2.
  - The shop list repeats a hidden quantity field for every product inside one form. It works, but only because the first value is used.

**Shared weakness:** all five repeat the order items and totals markup across Order Received, My Order and Admin Order. Four of them repeat the address too. A shared component would remove a lot of code.

---

## 4. UI design

**Graded:** ease of use for shoppers and admins, and how well the screens match the existing app (rounded cards with dark outlines, pink main buttons, plain tables). Based on side-by-side screenshots.

**Scores:** run1 84, run2 70, run3 72, run4 74, run5 78. run1 is clearly ahead. The other four are close together.

### 1st: run1

- Cart and orders are proper tables with column headings, inside the app's card style.
- Checkout has two columns, with totals and the order button together. Items have photos.
- The admin order screen shows email addresses in the history and keeps the admin on the order after each step.
- **Weak points:** some wording is odd ("What it comes to", "How it has moved", "Delivery by Shipping"), there is a lot of explanatory text, and the green order button does not match the app's pink. A refused cart update throws away what the shopper typed.

### 2nd: run5

- Every action is visible. Update, Checkout and Clear cart look clearly different in importance.
- Receipts and orders use neat tables with right-aligned totals, and the admin stays on the order after each step.
- Mistakes always get a clear message.
- **Weak points:**
  - It is the wordiest design, with odd sentences such as "a cart cannot quote the shop as it was yesterday" and "No account stands behind this row."
  - Cart badges say only "Blocked", and the reason is in small text beside it.
  - A refused cart update throws away what the shopper typed.
  - "Back to the order list" loses the admin's search and filter.

### 3rd: run4

- The cart, checkout and orders all use proper tables in the app's card style, with plain headings such as "Items", "Delivery" and "Totals".
- A refused cart update keeps what the shopper typed, and the admin stays on the order after each step.
- **Weak points:**
  - **The cart has no visible way to save a new quantity.** A shopper must guess that Enter works.
  - "Clear cart" sits alone under the table, away from Checkout, where a shopper may expect an Update button.
  - Below the tables, the content is plain text directly on the patterned background.

### 4th: run3

- Every action is visible, and address errors appear beside the field.
- **Weak points:**
  - It is the plainest design, with most content placed directly on the patterned background instead of in cards.
  - Order lines are unlabeled numbers, such as `Bone Print Classic 2 $12.50 $25.00`.
  - "Add a new address" sits at the top of checkout, away from the address list.
  - Update and Checkout look equally important in the cart.
  - After each status change the admin is sent back to the list, so moving one order through four steps means reopening it each time.

### 5th: run2

- It has a clean, card-based look that fits the app well. Lines read clearly, such as `2 x $12.50 = $25.00`.
- **Weak points:**
  - **The cart has no visible way to save a new quantity**, as in run4.
  - An empty cart still shows a full order form at checkout.
  - On the admin order page, "Back to the order list" sits between the status heading and its form.
  - A refused cart update throws away what the shopper typed.

---

## 5. Transaction and concurrency safety

**Graded:** whether orders, stock and payment records stay correct under races, failures and repeated clicks.

**Scores:** run1 94, run2 89, run3 85, run4 87, run5 95. All score high because the core order transaction is equally strong. Only the steps after saving separate them, and run5 and run1 are effectively tied.

In every run:

- One write transaction covers the whole order, and each stock update checks that enough is left.
- Submitting the same form three times at once gave one order and one email.
- Forged status changes and out-of-date tabs were refused.
- A price change during checkout was refused, the new total was shown, and the second submit worked.
- Cancelling restored the exact stock.

The order comes from the steps after an order or status change is saved, which matter once a real payment provider is connected:

- **1st, run5:** each step has its own error handling, and a failure logs the payment reference so it can be matched by hand.
- **2nd, run1:** each step has its own error handling.
- **3rd, run2:** a payment approval can be dropped if saving its reference fails.
- **4th, run4:** it has the same problem, and void and refund calls can be cut off if the browser disconnects, though it logs this.
- **5th, run3:** it has both problems, and does not log the cut-off call.

---

## 6. Test coverage

**Graded:** how much is tested and how well the tests match the plan. The project had 781 tests before this work.

**Scores:** run1 92, run2 80, run3 84, run4 86, run5 95. All meet the plan's required tests.

| Place | Run | Tests added | Notes |
|---|---|:---:|---|
| 1st | run5 | 1,054 | The most tests, and the only run that tests a cleared cart quantity |
| 2nd | run1 | 807 | Broad coverage of pages, header, data rules and failures |
| 3rd | run4 | 558 | Tests a blank shipping rate, and races checkout against three admin changes: recount, rename and deactivate |
| 4th | run3 | 509 | Includes races between checkout and an admin changing stock, and between customers wanting the second item in a cart |
| 5th | run2 | 481 | Meets the plan, but one test locks in the empty-checkout defect |

All five repeat their race tests 20 times, as the plan requires. The runs that tested blank numbers are the ones that handle them: run4 for rates and run5 for the cart. **None tests a blank stock count**, which is why that bug is in all five.

---

## 7. Phone layout

**Graded:** the cart and checkout at 390 pixels wide.

**Scores:** run1 55, run2 88, run3 78, run4 62, run5 76. run1 and run4 drop well behind because their Remove buttons are off-screen.

- **1st, run2:** lines wrap neatly, nothing is cut off, and it is compact.
- **2nd, run3:** nothing is cut off, but photos stack above the text and make the cart long.
- **3rd, run5:** the same as run3, with more text, so its cart is the longest.
- **4th, run4:** the cart table is too wide, so the line total and **Remove** button are off-screen until the shopper scrolls the table sideways. Its checkout fits well.
- **5th, run1:** it has the same cart problem, its checkout table is cut off too, and its checkout is the longest page of the five.

---

## 8. Documentation

**Graded:** the README only: its accuracy, setup notes and wiring points for real payment and email providers. The closing chat summary the spec asks for is not in the folders, so it was not graded.

**Scores:** run1 93, run2 84, run3 88, run4 91, run5 90. All five are good, so the gaps are small.

- **1st, run1:** a full guide. It covers every page, the workflow table, upgrade behavior, privacy of the email file and detailed wiring notes. It is long.
- **2nd, run4:** nearly as full, with a workflow diagram and a clear table of what to change for real payments and email.
- **3rd, run5:** it covers the most, but it is by far the longest, with about 310 lines added or changed. It also says the product page shows a gallery, when it shows one photo.
- **4th, run3:** clear and shorter. It states plainly that no tax is charged and that local delivery has no area check.
- **5th, run2:** good overall, but it says figures shown at checkout are "locked". They lock only when the order is placed.

---

## 9. Conciseness and ease of review

**Graded:** how much code a person must read to review and maintain the change.

**Scores:** run1 73, run2 79, run3 80, run4 78, run5 70. The first three are nearly tied. run1 has about 25% more code than run3, and run5 about 35% more, mostly in tests.

| Place | Run | Source lines added | Test lines added | Total |
|---|---|:---:|:---:|:---:|
| 1st | run3 | 4,998 | 9,266 | 14,264 |
| 2nd | run2 | 4,816 | 9,562 | 14,378 |
| 3rd | run4 | 5,121 | 9,448 | 14,569 |
| 4th | run1 | 5,505 | 12,382 | 17,887 |
| 5th | run5 | 5,841 | 13,369 | 19,210 |

Counts cover new and changed lines of code, without comments, blank lines or migrations. The extra test code in run5 and run1 also earns them the top two places in section 6. run1 also left a stray tool file, `.opencode/task-state.json.md`, which should not be committed.

---

## Recommendation

**Keep run5**, and fix these before committing:

1. Stop a refused product save from restoring sold stock.
2. Refuse a blank stock count.
3. Save changed quantities when the shopper clicks Checkout, or warn them.
4. Keep what the shopper typed when a cart update is refused.
5. Say why an item is blocked, on the cart badge and at checkout.
6. Return the admin to the same filtered order list.
7. Correct "the boxes above" and the missing space in the address list.
8. Fix the two extra build warnings.
9. Shorten the page text. run4's wording is a good model.

run1 is a close second. Choose it if its two-column checkout and richer admin screen matter more to you than fewer bugs, but fix its free shipping bug and its phone layout first.

Also worth copying into run5: run1's admin history with email addresses, and run4's race tests for an admin recounting stock during checkout.
