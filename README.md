# Hotel Reservation Invoices

**Automation & Agentic AI · Sprint 3 · Team 6**

This project automates hotel reservation requests for the Delta Trading Travel Desk. Three UiPath robots use one shared Orchestrator queue to validate requests, recommend hotels, create invoices, and report the day’s results.

## How it works

| Robot | What it does |
|---|---|
| **Dispatcher** | Reads `TravellersRequests.xlsx`, checks each request, and adds valid requests to the queue using the Request ID as the unique reference. It emails travellers when they need to fix their requests and logs duplicate references. |
| **Performer** | Takes one request at a time, searches Booking.com, and recommends three hotels based on the requested criteria. It creates a Wise invoice for the first recommended hotel and emails the traveller with `RecommendedHotels.xlsx` and `Invoice.pdf`. |
| **Reporter** | Reads today’s finished queue items, writes `DailyReport.xlsx` with each request’s status and failure reason, and sends one summary email to `ReporterMail`. It excludes `New`, `In Progress`, and `Retried` items. |

All three robots use UiPath REFramework. The Performer emails travellers about business-rule failures, such as an unknown destination or more rooms than travellers. Orchestrator automatically retries a system failure once.

## Repository contents

| Path | Contents |
|---|---|
| [`dispatacher/`](dispatacher/) | Dispatcher UiPath project |
| [`performer/`](performer/) | Performer UiPath project |
| [`reporter/`](reporter/) | Reporter UiPath project |
| [`Output/`](Output/) | Request folders 1–10 with email evidence and generated files. The daily report and summary email are in `Output/Report`. |
| [`Dispatcher.txt`](Dispatcher.txt), [`Performer.txt`](Performer.txt), [`Reporter.txt`](Reporter.txt) | Execution logs |
| [`Queue's_Transactions_Page.png`](Queue%27s_Transactions_Page.png) | Screenshot of the Orchestrator queue transactions |

## Setup and run

1. Open the projects in **UiPath Studio** and sign in to **UiPath Orchestrator**.
2. Create a queue in the **Shared** folder with **unique references** and **one automatic retry**. Set the same queue name and folder path in each project’s `Config.json`.
3. Set up the Gmail SMTP credential in Orchestrator and configure the robots to use that credential asset. Set `ReporterMail` in the Reporter’s config to a team member’s email address.
4. For testing, put your own email address in every row of `TravellersRequests.xlsx`.
5. Run `Main.xaml` in this order: **Dispatcher → Performer → Reporter**. Run the Reporter on the same day as the other two robots so its daily filter includes the test items.

## Expected results with the starter file

| Requests | Expected result |
|---|---|
| 1–3 | The Dispatcher sends correction emails. These requests never enter the queue. |
| 4–6 | The Performer records business failures and sends an email explaining each reason. |
| 7–10 | The Performer saves three hotel recommendations and one invoice per request, then emails both files to the traveller. |

On a fresh queue, the Reporter should produce **7 report rows** and email a summary of **4 Successful and 3 Failed**. Running the Dispatcher a second time should add **zero duplicate queue items**.
