# ALGO.md
The Algorand README Content
## 🔹 Algorand Participation Node
Managed via Docker for high-availability consensus participation.

- **Role:** Participation Node (Non-Relay)
- **Infrastructure:** Containerized environment with persistent volume mapping to the NVMe Warehouse.
- **Key Feature:** Fast Catchup enabled for rapid synchronization (under 30 minutes).
- **Consensus:** Logic implemented for offline/online status monitoring to ensure participation in Algorand's PPoS.
