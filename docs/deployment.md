# Deployment & Operations

* **Environment:** Linux hosting running PHP and MySQL (PDO) with `Africa/Kampala` timezone enforcement.
* **Resilience:** Local JSON snapshot fallback so studio screens keep rendering even during upstream network drops.
* **Data Safety:** Strict `.env` separation and role-based access controls for data-entry vs. verification editors.
