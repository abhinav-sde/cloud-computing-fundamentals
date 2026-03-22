# On-Prem vs Cloud Computing

Moving from a server room to the cloud is not just about changing the location of the server; it's a fundamental change in how resources are consumed.

## 1. The Traditional Model (On-Prem)
- **High CapEx**: You buy servers upfront even if they are idle.
- **Scaling is Hard**: Takes days/weeks to buy, rack, and install hardware.
- **Maintenance**: Your team handles power, cooling, and hardware failures.
- **Risk**: If the server crashes and you don't have a backup, the app is down.

## 2. The Cloud Model
Cloud is about **renting infrastructure** instead of owning it.

### Core Pillars
- **On-Demand Self Service**: Create a VM or DB in 2 minutes with a button click.
- **Elasticity**: Automatically add servers when traffic spikes (e.g., during a sale) and remove them at night.
- **Pay-as-You-Go**: Only pay for the minutes your servers are running.
- **Global Reach**: Deploy your app to data centers worldwide in seconds.

---

## 3. Comparison at a Glance
| Feature | On-Prem | Cloud |
| :--- | :--- | :--- |
| **Scaling** | Buy & Install | Auto-scale via API |
| **Downtime** | Risk of HW failure | Multi-zone failover |
| **Upfront Cost** | Huge (CapEx) | Zero (OpEx) |
| **Maintenance** | Your Team | Cloud Provider |
| **Deployment** | Manual | Infrastructure as Code |

## 4. Why Cloud Wins
AWS and Azure operate at such a massive scale that their cost-per-server is much lower than any individual company. They automate everything—from patching to swapping disks—which provides reliability that traditional server rooms cannot match.
