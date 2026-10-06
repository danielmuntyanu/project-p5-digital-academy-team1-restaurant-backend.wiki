
This project was managed using the **Agile methodology** following the **Scrum framework**. We utilized **Jira** as our central project management tool to plan, track, and organize our development tasks across 2 distinct sprints.

---

## 👥 Scrum Team Roles & Structure
We operated as a fully cross-functional Scrum team, ensuring clear ownership and smooth collaboration between design, management, and technical execution:

* **Development Team (7 Developers total):** 
  * **Front-End Team:** 3 Developers (including our Scrum Master and Product Owner roles)
  * **Back-End Team:** 4 Developers

---

## ⚙️ Our Scrum Process
We broke our development down into **2 Sprints**. To keep the Front-End and Back-End teams aligned and handle dependencies smoothly, we practiced the standard Scrum workflow:

* **Sprint Planning:** Led by the Product Owner to define the goal of the sprint and select the highest priority User Stories.
* **Daily Stand-ups:** Facilitated by the Scrum Master to sync on daily progress and immediately flag blockers between the front-end and back-end codebases.
* **Sprint Review & Retrospective:** Evaluated the working software at the end of the sprint and adjusted our processes to work faster and cleaner in the next cycle.

---
* **Jira Board
*Note: Because our official Jira project is private, the screenshots below serve as visual documentation of our project tracking, active sprints, and task breakdown.*

<img width="1503" height="742" alt="image" src="https://github.com/user-attachments/assets/d02aea02-cb66-400a-bad3-cc4b852bbcf5" />

<img width="1490" height="703" alt="image" src="https://github.com/user-attachments/assets/dc0f809a-277a-4b8e-8561-470db6bfc457" />


### 1. Jira Timeline

<img width="1388" height="747" alt="image" src="https://github.com/user-attachments/assets/bd730056-0d8a-482f-88e4-bfa17a89f9fb" />



---

# User Stories

To demonstrate how our Scrum process translated into practice, this section provides a concrete example of an User Story managed within Jira from a **backend perspective**. It showcases how real user requirements were broken down into technical tasks and provides a summary of how our team implemented the solution.

### Example 1: Backend - On-site Order Payment

* **The User Story:**  
  *"**As a** customer ordering from an on-site dining tablet,  
  **I want to** pay by cash or by card,  
  **So that** I can complete my order without needing to register an account."*

* ** Acceptance Criteria:**
  * **Given** that the selected channel is "On-site", **when** I reach the payment step, **then** only the options "Pay by cash" and "Pay by card" are displayed.
  * **Given** that I choose "Pay by cash", **when** I confirm the order, **then** the order is sent to the kitchen marked as "pending payment by cash".
  * **Given** that I choose "Pay by card", **when** I confirm the order, **then** the order is sent to the kitchen marked as "pending payment by card".
  * **Given** that I am in "On-site" mode, **when** I review the payment options, **then** "online card" or "cash on delivery" must not be displayed, as they do not apply to this channel.

* **Jira Backend Sub-Tasks:**
  * **GS-651:** Implement validation on the order creation endpoint to reject invalid channel/payment method combinations.
  * **GS-652:** Dynamically mark the order status as "pending payment by cash" or "pending payment by card" based on the chosen method.
  * **GS-653:** Write validation tests covering all valid and invalid channel-payment combinations.
  * **GS-654:** Expand test coverage with edge cases and error handling (invalid data, resources not found).

* **How We Solved It:**  
We used OrderChannel and PaymentMethod enums to define the allowed payment options for each channel. An endpoint returns these options, and OrderService rejects invalid combinations with 400 Bad Request before saving an order.
We introduced a PaymentStatus enum with PENDING_CASH and PENDING_CARD_TERMINAL. The service assigns the appropriate value based on the selected on-site payment method, stores it in OrderEntity, and includes it in both order and kitchen response DTOs. The order remains PLACED so preparation can begin. In the current implementation, confirming payment changes OrderStatus to PAID and clears the pending payment status.
Service and controller tests cover invalid combinations, missing required fields, unknown devices, payment status assignment, its inclusion in kitchen responses, and its removal after payment.