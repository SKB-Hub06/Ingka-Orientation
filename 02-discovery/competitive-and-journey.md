# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A frontline fleet dispatcher responsible for assigning and reassigning delivery routes, monitoring driver progress, coordinating daily operations and managing delivery exceptions.
- **Goal, what is this user ultimately trying to achieve?:** Coordinate delivery operations quickly and accurately through a single, reliable platform without spending unnecessary time on manual communication, follow-ups and administrative work.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Route reassignments take 8–15 minutes to reach drivers, and delivery status updates lag by 20–60 minutes on the dispatcher dashboard. This makes operational information unreliable, forcing dispatchers to depend on WhatsApp and manual coordination instead of RouteLogic. (UXR-02, UXR-09, BUG-2044, BUG-2072)
- **External tools, the outside platforms or tools the user is forced to use:** WhatsApp groups and direct text messages are used as alternative communication channels to coordinate route changes and delivery updates when RouteLogic fails to provide timely operational information.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1. Reassign a delivery route within RouteLogic.
2. Identify or anticipate a delay in communicating the change to the driver.
3. Communicate the updated route through WhatsApp.
4. Manually follow up with the driver to confirm receipt and execution.
5. Cross-check delivery progress against the delayed RouteLogic dashboard.
- **Core frustration, the exact moment the process feels most “broken”:** The dispatcher has already reassigned a route in RouteLogic, but the driver continues travelling in the wrong direction because the update has not reached their device. The dispatcher must intervene manually through WhatsApp to complete an action that should have been handled by the logistics platform itself.
- **The evidence, a specific quote or behavior from the research that proves this:** UXR-02: “I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system.”

UXR-09: “A stop shows 'in progress' when it was delivered an hour ago. I can't trust the board.”

BUG-2044 (Critical): Route reassignments take 8–15 minutes to propagate.

BUG-2072 (Medium): Driver status updates lag by 20–60 minutes on the dispatcher dashboard.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/SKB-Hub06/Ingka-Orientation/blob/main/02-discovery/journey-map.html
