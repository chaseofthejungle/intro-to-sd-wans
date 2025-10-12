# Intro to SD-WANs Overview Guide

**Description/Overview:** Classic Wide Area Networks (WANs) connect users at distinct locations/campuses to server-hosted data center apps. Traditionally, dedicated Multiprotocol Label Switching (MPLS) circuits have been employed to provide consistent connectivity and security, but today's cloud-based networks and apps introduce new demands that classic WANs and MPLS are not prepared to handle. SD-WANs optimize resource utilization (e.g., bandwidth) for concurrent, multi-cloud deployments/configurations, provide a mechanism for centralized and simplified management, maintain confidentiality and compliance of critical data, and keep user app performance strong while reducing operational expenses and handling the intense traffic of today's remotely-driven networks.

#### Table of Contents

1. [SD-WAN Advantages](#sdwan)
2. [Cisco SD-WAN](#cisco)
3. [MPLS and SDNs](#mpls)
4. [Supplemental Resources](#supplemental)

<hr />

## 1. <a name="sdwan">SD-WAN Advantages</a>

*SD-WANs* provide advantages over traditional Wide Area Networks (WANs), particularly because older WAN technology is not natively equipped to handle remote/cloud-based environments (especially when multiple cloud environments need to be handled concurrently) and the scalability needs resulting from their traffic (especially internationally). While a classic WAN architecture can handle traditional data centers, campuses, and enterprises, the inability of traditional WANs to meet contemporary cloud support demands hinders budgets (with the inability to optimize both dedicated and backup circuits) and organizational productivity (due to bottlenecks and downtimes).

SD-WANs offload budget-draining circuits, provide advanced threat protection, and allow for optimal routing solutions. Furthermore, they do this while simplifying and centralizing WAN management.

**In short, SD-WANs provide:**

* Centralized and Simplified Network Management.
  + A unified, cloud-based management dashboard is provided for WAN configuration, management, and continuous security. 
    - Zero-touch provisions are provided in a template-format, regardless of if devices are on-premises or remote.
    - Detailed analytics (including bandwidth projections) are provided for both WAN and app performance.
* Efficient Cloud Connectivity.
  + WANs can be real-time extended to more-than-one public cloud without drops in performance.
    - Various Software-as-a-Service (SaaS) apps are supported (such as M365, AWS, Dropbox, and Salesforce), with optimized workflows.
* Increased Network Security.
  + Network traffic is secure on both internal and cloud-based networks, with threat protection continuously integrated.
    - Domain Name System (DNS), Next-Generation Firewalls (NGFWs), and Next-Generation Anti-Virus (NGAV) support extends to remote device endpoints.
    - App-aware policies support both seamless access control and endpoint-to-endpoint segmentation. 
* Improved App, Network, and User Performance.
  + Enterprise apps benefit from consistently high availability.
    - Multiple devices and links can be active and handle traffic concurrently (instead of one being on standby)
  + App-aware routing supports efficient, dynamically-routed traffic.
  + Operating expensives are optimized (e.g., MPLS is swapped out for broadband VPN services).

<hr />

## 2. <a name="cisco">Cisco SD-WAN</a>

(TODO)

<hr />

## 3. <a name="mpls">MPLS and SDNs</a>

*Multiprotocol Label Switching (MPLS)* is the precursor to SD-WANs, with the contemporary SD-WAN concept existing as an abstraction and extension of sorts of MPLS.

* SD-WANs bring entire WAN backbone areas together, which allows for extensive, network-wide analytics to be available instantaneously. The previous technology did not enable this, because of policies and infrastructure being non-centralized.
* SD-WANs provide cloud-aware, private connectivity that is vendor-neutral for providers and links. Furthermore, SD-WANs resolve failures by consulting centrally managed policies that direct real-time traffic handling, while MPLS was dependent upon backup links as resolution mechanisms.

Ultimately, dedicated MPLS circuits are not enough for contemporary cloud-driven connectivity and security needs.

*Software-Defined Networks (SDNs)* are not entirely separate from SD-WANs conceptually: in fact, SD-WANs are very much like SDNs for WANs. While SDNs abstract enterprise perimeter technology and data center network infrastructure, SD-WANs provide additional abstraction of geographical areas, providers, and link types, going beyond enterprise perimeters while featuring strong security.

<hr />

## 4. <a name="supplemental">Supplemental Resources</a>

* *[Cisco SD-WAN Official Webpage](https://www.cisco.com/site/us/en/solutions/networking/sdwan/index.html)*
* *[Lightyear SD-WAN Solutions Official Webpage](https://lightyear.ai/solutions/wide-area-networking-wan/software-defined-wan-sdwan)*
* *[Palo Alto Prisma SD-WAN Official Webpage](https://www.paloaltonetworks.com/sase/sd-wan)*
