# Cloud Technologies and the Use of Microsoft Azure in Application Development

> IT Step notes

## 12/12/2026

### Definitions

- **Cloud** is a set of remote servers, networks, and services, that are accessible using the internet.
- **Cloud computing** is getting resources on demand.
- **Cloud solution** is an architecture or a service that moves the computing to a cloud platform.

### CapEx and OpEx

| CapEx | OpEx |
| :--- | :--- |
| Capital expenditure | Operational expenditure |
| Expensive one-time investment, manual configuration, all tech set up by hand | Smaller regular payments, automatic scaling, cloud server rental |

### Cloud types

| Public | Private | Hybrid | Multicloud |
| :--- | :--- | :--- | :--- |
| Azure, AWS, GCP | Azure Stack | Public + Private | Combination (e.g. Azure + Google) |
| Infrastructure shared with provider, easy scalability | Owned local infrastructure, more control and reqs | Combination of both, versatile load distribution | A combination of cloud solutions based on different providers |

### Cloud service models

1. **SaaS** - *software as a service* - complete app
2. **PaaS** - *platform as a service* - env for dev
3. **IaaS** - *infrastructure as a service* - servers, network, storage

### Scalability

| Vertical | Horizontal |
| :--- | :--- |
| Increasing capacity of the existing services (+RAM, CPUs, etc) | Adding more resources like VMs to spread out the workload |

## 17/12/2026

### Definitions

- **Subscription** is a tariff plan which returns access to resource for regular payments.
- **Resource group** is a group of resources that can work together to provide computing power and storage.
- **Resources** are DBs, docker containers, functions, networks, etc.
- **Region** is a geographical zone with a datacenter in it (eg Europe, datacenter in Frankfurt, Germany).
- **Region pair** is a pair of geographically distant resources (datacenters) which Azure connects to each other for better reliability.
- **Azure Sovereign Region** is a private, restricted region that is made for private organizations and governments. For example: China, US gov.
- **Virtual machine** is an emulation of a computer system inside your OS that uses physical hardware power and has a separate OS.
