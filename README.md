**CRM to Marketing Platform Sync (Kommo <-> Simvoly)**

**Description: Keeps the marketing platform (Simvoly) in sync with the sales pipeline (Kommo). When a lead moves to a new stage (e.g., "Registered"), this workflow tags them accordingly in the marketing database.**
Key Features:

Granular Routing: Uses a Switch node to handle multiple event dates (Friday 12th, Saturday 9th, etc.) and assign the precise tag.

API Interaction: Performs search-by-email and PUT requests to the Simvoly API to update contact properties without duplicating records.
