Welcome to the Documentation-Reviews wiki!


<!---
REMOVE THIS HEADER FOR TOOL DOCUMENTATION
******** START HEADER **********
--->

# Template Overview 

This template is meant to describe the tool's monitoring adoption readiness for 
BNSF.  It covers identified actors, questions regarding integration support, 
user management, and other aspects of evaluating enterprise ready toolkits.  

 _This template serves as an objective means to analyze monitoring tool kits_

<!--- ******** END HEADER *********** --->

- [Overview](#overview)
    - [Consumers Covered](#actors)
    - [General Architecture](#genarch)
- [Evaluation Questions](#questions)
    - [Metrics Integration APIs](#qdataintmet)
    - [Alert Integration APIs](#qdataintalert)
    - [Enterprise Support](#qesupport)
    - [Custom Dashboards](#qdash)
    - [Customer Centric Dashboards](#qcustdash)
    - [Dashboard Template](#qdashtemp)
    - [Team Dashboards](#qcustomdashqcustomdash)
    - [License Model (cost)](#qlicense)
    - [Remote SaaS or On-Site](#qstorage)
    - [Alert Support](#qalerts)
    - [Target Team Alert Support](#qteamspecific)
    - [Monitor Performance Impact](#qperfcost)
    - [Historical Data Maintenance](#qdatahist)
    - [Service Graph](#qintgraph)
    - [Time-Series Data](#qtrending)
    - [High Availability and DR](#qha)
    - [Scaling](#qscale)
    - [Configuration Management](#qconfig)
    - [Data Extraction and Reporting](#qreport)
    - [Integration Hooks](#qinthook)
    - [Geo-Locating Instances](#qgeoloc)
    - [Upgrade Costs](#qupgrade)
    - [Network Topology](#qnettop)
    - [Development Licensing](#qdevsupport)
    - [Outage Cost Tracking](#qoutagecost)
- [Graded Capabilities](#grade)
- [Metrics Monitored](#metrics)
- [Ready Integrations](#oobint)
- [Additional Considerations](#additional)

# <a name="overview">Overview</a>

<!--- Brief explanation of the product and its offering --->

## <a name="actors">Consumers Covered</a>

<!--- Mark each covered actor with an X marker in the table --->

| Actor | Covered | Notes |
| ---: | :--- | :--- |
| Scrum Team Members | | |
| Security/Penetration Engineers | | |
| Network Admins | | |
| IT Admins | | |
| TSOC | | |
| Reporters/Management | | |

## <a name="genarch">General Architecture</a>

<!--- Fill each question with a brief answer --->

| Aspect | Tool Results |
| ---: | :--- |
| On site or SaaS? | |
| Poll monitoring supported | |
| Push APIs supported | |
| Customized dashboards | |
| Custom metrics supported | |
| Agent installation required | | 

# <a name="questions">Evaluation Questions</a>

## <a name="qdataintmet">Are integration APIs available for exporting/publishing metrics?</a>

## <a name="qdataintalert">Are integration APIs available for exporting/publishing alerts?</a>

## <a name="qesupport">Is enterprise support offered?</a>

## <a name="qdash">Are custom dashboards/presentations offered?</a>

## <a name="qcustdash">Can customer focused dashboards be offered (such as for processing state/count)?</a>

## <a name="qdashtemp">Is there way to define a dashboard template as a starting point?</a>

## <a name="qcustomdash">Can each team customize and maintain their own dashboard?</a>

## <a name="qlicense">What is the pricing/licensing structure?</a>

<!--- Cover: 
- PaaS scaling supported?
- Per CPU, host, or site?  
--->

## <a name="qstorage">Is data stored on site or pushed to an off-site dashboard?</a>

## <a name="qalerts">Can alerts be triggered based on the data?</a>

## <a name="qteamspecific">Can specific teams/individuals be paged based on outage triggers?</a>

## <a name="qperfcost">Is there performance impact for the monitoring (agent cost)?</a>

## <a name="qdatahist">How long is time-series data maintained?</a>

## <a name="qintgraph">Are interconnected dependencies/services graphed?</a>

## <a name="qtrending">Is trending data (time-series) supported?</a>

## <a name="qha">Does the service offer HA deployments (disaster recovery, failover)?</a>

## <a name="qscale">Does the service scale?</a>

## <a name="qconfig">Can configuration be versioned and maintained (export/import) in a repository (git)?</a>

## <a name="qreport">Can data be exported for analysis/reporting?</a>

## <a name="qinthook">Can integration hooks be added for existing infrastructure?</a>

## <a name="qgeoloc">Can services be geo-located (Fort Worth and Kansas)?</a>

## <a name="qupgrade">What will be involved in an upgrade?</a>

<!---
Will each agent/host require upgrading?  What pain is felt by an upgrade?

Agent?  Server?  
--->

## <a name="qnettop">Can network topology be presented?</a>

## <a name="qdevsupport">Are non-production licenses free?</a>

## <a name="qoutagecost">Can cost of outage be tracked (business impact)?</a>

# <a name="grade">Graded Capabilities</a>

 _These are opinionated perspectives meant to feed into discussion regarding 
 adoptability and enterprise state._

| Aspect | Grade (A-F) | Notes | 
| ---: | :---: | :--- |
| Metrics Integration APIs | | |
| Alert Integration APIs | | |
| Metrics Data Exposure (publish/export) | | |
| Alert Alert Exposure (publish/export) | | |
| Upgrade Effort (complexity/time) | | |
| Dashbaord | | |
| UI/UX Usability | | |
| Training Required | | |
| Host Metrics Covered | | |
| JVM Metrics Covered | | |
| JMX Metrics Covered | | |
| Network Metrics Covered | | |
| Response Latency | | |
| Custom Metrics Covered | | |
| Polling Support | | |
| Push APIs (feature service to monitor API) | | |
| Cost | | |
| Request Correlation (Open Trace or Correlation Headers) | | |
| PaaS Integration Quality | | |
| Documentation | | |
| User Segregation / Access Control | | |
| Data Security | | |
| Enterprise Support | | |
| Time-Series Graphing | | |
| Alert Management | | |
| Log Correlation | | |
| Attack/Security Monitoring | | |
| Setup Complexity | | |
| Return on Investment (ROI) | | |
| Integration APIs | | |
| Scaling | | |
| Manageability (Supporting Change) | | |
| Data Extraction (For Reporting) | | |
| Authentication and Authorization Controls | | |
| Drill Down (Service Investigation) | | |
| Outage/Issue Detection | | |
| Report Generation | | |
| Synthetic Use Case Execution | | |

| Grade | Definition | 
| :---: | :--- |
| A | Just about perfect.  No arguable faults found. | 
| B | Minor issues | 
| C | Potential contention, point of problem | 
| D | Major issues, fault within the offering | 
| F | Not offered or complete failure |

# <a name="metrics">Metrics Monitored</a>

| Metric | Offered (Y/N) | Notes | 
| :--- | :--- | :--- |
| Java Management Extensions (JMX) | | |
| Network Latency (response times) | | |
| Host State (disk space, I/O, RAM, CPU) | | |
| Port Monitoring | | |
| Port Traffic | | |
| Database Pool Health | | |
| Custom Health Endpoint Monitoring | | |
| Custom Metrics Endpoint Monitoring | | |
| Active Instance Count | | |
| Transactions (DB Locking) | | |
| [Open Tracing](http://opentracing.io/) | | |
| Logs | | |

# <a name="oobint">Out-of-Box Integrations</a>

| Service | Offered (Y/N) | Notes | 
| :--- | :--- | :--- |
| JMS | | |
| DB2 | | |
| Kafka | | |
| Cassandra | | |
| F5 | | |
| Redis | | |
| ELK | | |
| Splunk | | |
| Openshift | | |

# <a name="additional">Additional Considerations</a>

<!---
Any additional items identified as part of research effort and spike.  
--->
