
![](RackMultipart20220414-4-f7t83e_html_32c3716e6009072f.jpg)

The original question from RIPE was: _How can we provide Anchor hosts with more value?_ A team from the Hogeschool Utrecht was tasked with finding an answer. After a research phase that consisted of surveys with Anchor Hosts, and conversations with Emile Aben (RIPE Stakeholder), the scope for the project was determined. The project goal is to build an open-source monitoring framework that utilizes RIPE Atlas data, with a focus on finding errors in neighboring networks.

The project vision is:

_Help the people who make the internet run smoothly, by finding problems that require their attention._

## Project Scope

RIPE alerts makes it possible to monitor neighboring networks from Anchor hosts. Currently there are plenty of monitoring tools available to gain insight into your own network, but &quot;seeing&quot; beyond the boundaries of your network is difficult. Large networks often have contracts with neighboring networks about up-time, so it is important to have ways of monitoring performance of those networks. The RIPE alerts framework will be open source and can be run in the data centers on hardware from Anchor hosts. The aim is to use existing measurement data (anchoring measurements) for monitoring, if this is successful we can introduce custom measurements (created by users), but this is beyond the current scope of the project.

# Overall Description

RIPE Atlas is a global network of sensors that allow continues measurement of the internet. There are two types of sensors, Probes and Anchors. The last type is more stable and is sponsored by owners of vast network hubs and data centers. RIPE NCC wants to offer more value to RIPE Atlas Anchor hosts, to make sponsorship more attractive.

The target group for this project is RIPE Atlas Anchor hosts, according to our survey the two most common job descriptions from Anchor hosts are CTO&#39;s and Network Engineers [1].

One of the use cases for RIPE Atlas is to discover network problems, detection can be automated, and alerts can be sent when a problem is detected. There currently is a system to setup monitoring called status-check, but it is complicated to setup, it is sensitive to noise in the data, and it is not very flexible in the type of anomaly detection it does. When alerts are not important to the user, it is complicated to tweak the system to user&#39;s needs. RIPE Alerts aims to solve these problems.

The system architecture consists of two parts, there is the Anomaly Detection system and the Alert Feedback system. The Anomaly Detection system is responsible for sieving through the Ripe Atlas data and finding anomalies. It is important that this system follows a plugin structure, to make it possible for users to build their own detectors.

The Alert Feedback system functions as a filter on the Anomaly Detection system, this makes it possible to further tune the alerts that users receive, dependent on the feedback that users give on alerts (and anomalies).

## Assumptions and dependencies

There are several assumptions for developing the system:

- Users will always host an Anchor; this means that we can depend on Anchoring Mesh measurements for anomaly detection.
- The focus of the detection method will be on neighboring networks because we assume that it is &quot;easy&quot; to monitor your own network.
- The users are experts in the field of networking, and terminology like AS number and IP address are part of the everyday vocabulary.
- For the source data, the system is dependent on the RIPE Atlas API. If there are problems with the RIPE Atlas platform, RIPE Alerts will not be able to deliver results.
- RIPE NCC uses Django as the back end for their systems, they requested that RIPE Alerts be built with Django too.
- The system will be open-source software that can be hosted by the user. The software will be distributed as a container that can be run either on users&#39; own hardware or on virtual machines controlled by the user. This means that there is no centralized data storage or access to user data.
- In the future there is the option that anomaly detection might happen on cloud-based infrastructure hosted by RIPE NCC, but the Alert Feedback will always be locally hosted on user&#39;s systems.