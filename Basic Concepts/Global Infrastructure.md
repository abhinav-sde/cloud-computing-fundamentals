# Global Infrastructure

"The Cloud" is not a single location. It is an interconnected web of data centers worldwide.

## 1. Regions
A Region is a geographic area (like `us-east-1` or `Central India`) that contains multiple, physically isolated data centers.
- **Sovereignty**: Data stored in the India region stays in India (important for legal compliance).
- **Latency**: You choose the region closest to your users for the fastest response.

## 2. Availability Zones (AZs)
Inside every Region, there are multiple Availability Zones.
- **What it is**: One or more discrete data centers with redundant power, networking, and cooling.
- **Isolation**: Each AZ is separated by several miles to protect against local disasters (fires, floods).
- **Redundancy**: A true "High Availability" app is deployed across **multiple AZs**. If one AZ fails, the app continues running in another.
- **Connectivity**: AZs within a region are connected by high-speed, private fiber-optic networking with extremely low latency.

## 3. Edge Locations (CDN)
Edge locations are smaller data centers located in major cities worldwide, used specifically for **Content Delivery Networks (CDN)**.
- **AWS**: Amazon CloudFront.
- **Azure**: Azure CDN.
- **Role**: They "cache" static content (images, JS, CSS) close to the user. If your user is in Mumbai and the server is in US, the image is served from a Mumbai Edge Location.

---

## 4. Summary of the Hierarchy
1.  **Region**: The broad geographic area (e.g., India).
2.  **Availability Zone**: Individual data center clusters within that area.
3.  **Data Center**: The actual building housing the physical racks.
4.  **Edge Location**: Local caching points for global performance.
