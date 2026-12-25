---
layout: post
title: "Building a Power-Efficient Homelab, Part 7: Observability"
date: 2026-12-24 12:00:00 -0600
categories: homelab
tags: [homelab, observability, grafana, loki, victoriametrics, beszel, opnsense]
excerpt: >-
  Where the logs and metrics go: VictoriaMetrics, Loki and Grafana on the
  Evo-X2, Beszel on the Raspberry Pi, router logs over syslog, and the alerts
  that went silent twice.
---

In [Part 6]({% post_url 2026-10-28-building-a-power-efficient-homelab-part-6 %}) I said the router sees everything: every DNS query, every firewall decision and every Suricata alert. This post covers where all of that goes. Router logs, container logs, Kubernetes metrics and disk temperatures all end up in one small LXC on the Evo-X2, and Grafana sits on top of it.

It is also the post where I admit that my Grafana alerts went silent twice while everything looked healthy.

**Note:** *At the end of Part 5, I promised a post on backups, and then wrote about networking instead. Backups are next, in Part 8.*

### The layout

```text
 OPNsense ── syslog (TCP 1514, 1515) ─────► Alloy ──► Loki ─────────────┐
 Docker LXCs ── Alloy ────────────────────────────► Loki                │
 Talos cluster ── alloy-logs (pod logs, events) ──► Loki                ├─► Grafana ─► Gotify
                                                                        │              (phone)
 Talos cluster ── vmagent ── remote_write ────────► VictoriaMetrics     │
 Proxmox hosts ── built-in metric server ─────────► VictoriaMetrics ────┘
 node-exporter, Telegraf, OPNsense exporter ◄── scraped by VictoriaMetrics

 Beszel agents (Proxmox hosts, Talos nodes) ──────► Beszel hub on the Raspberry Pi
```

| Piece | Job | Keeps data for |
|---|---|---|
| **VictoriaMetrics** | Stores the metrics (numbers over time) | 90 days |
| **Loki** | Stores the logs | 30 days by default |
| **Grafana Alloy** | Collects logs, parses them, sends them to Loki | nothing |
| **Grafana** | Dashboards and alert rules | config lives in Git |
| **Beszel** | Quick health view of every machine | its own small database |

Everything except Beszel runs with Docker Compose in CT 405 `hl-observability-lxc`, an unprivileged Debian 13 LXC with 4 cores, 4 GB of RAM and a 40 GB disk. The whole setup is in [infrastructure/observability-lxc](https://github.com/deepchhaiya/Homelab-ops/tree/main/infrastructure/observability-lxc).

I picked VictoriaMetrics over Prometheus because it is light on resources and still speaks PromQL, so existing Grafana dashboards and exporters work with it. When I checked on December 22, 2026, 90 days of metrics took about 3.5 GB on disk, and the process used about 360 MB of RAM.

![CrowdSec tab of the NPM Access Log Stats dashboard in Grafana, showing 20 alerts from 6 attacker IPs over the last 2 days](/assets/images/grafana-crowdsec-dashboard.png)
*The CrowdSec tab of my NPM Access Log Stats dashboard in Grafana, over the last 2 days.*

---

#### Decision - 1: Keep Beszel, and add to it

[Beszel](https://github.com/henrygd/beszel) was here first. I ran it back in the CasaOS days, and in [Part 5]({% post_url 2026-10-14-building-a-power-efficient-homelab-part-5 %}) it was one of the first apps I moved to the Raspberry Pi. For a while I thought it was all the monitoring I needed.

It is still what I would tell anyone to install first. The hub is one small pod with a 128 MB memory limit, and each machine runs a light agent. On the Talos nodes that agent is a [DaemonSet](https://github.com/deepchhaiya/Homelab-ops/blob/main/kubernetes/apps/beszel/agent-daemonset.yaml), so a new worker gets one automatically. One page then shows CPU, memory, disk and network for every machine, with no queries to write.

What it missed was logs, and the system stats from OPNsense. Now OPNsense sends its logs by remote syslog, and Telegraf covers only the metrics. Beszel could show me that a machine was busy, but not the log line from that minute, what the router was blocking, or why a pod had restarted. That is the gap Loki and VictoriaMetrics fill.

So I kept both, and each has its own job:

| Tool | What I use it for |
|---|---|
| **Beszel** | Quick metrics, and the shutoff automation for my Dell laptop |
| **Grafana** | Detailed metrics and deeper logs, CrowdSec, network and infrastructure alerts, and investigating problems |

An additional advantage of running Beszel on the Pi is that I have a separate monitoring tool for a quick check if the main stack, which runs on the Peladn and the Evo-X2, is down. There is some overlap, but I am fine with that because Beszel can send me email alerts when the Evo-X2 or the Peladn restarts or goes down.

Its alerts have worked as expected the whole time, including the times Grafana went silent (more on that below). I also use them for automation. My Dell laptop is bulky, so since I got a Mac it stays in the server room as a remote Windows machine, with its AC cord always connected through a Wi-Fi smart plug. When Beszel sees that the laptop has gone offline, an n8n workflow has Home Assistant turn off the plug to spare the battery, and sends me a confirmation in Gotify.

#### Decision - 2: Keep the monitoring off the machine it watches

My first plan put the VictoriaMetrics and Loki stack in an LXC on the Peladn, next to everything else. It would have worked well until the day I needed it. The Peladn runs the Talos control plane, Home Assistant, NPM and Vaultwarden. If it dies, "what happened in the last ten minutes?" is the first question, and the answer would have died with it.

So the stack went on the Evo-X2, which is also on 24x7. If the Peladn goes down, the metrics and logs leading up to it are still there.

It is the same rule I used for backups in [Part 4]({% post_url 2026-09-26-building-a-power-efficient-homelab-part-4 %}): the thing that helps you recover should not live on the thing that breaks. I got this half right. More on that below.

#### Decision - 3: Collect without touching the nodes

The usual way to collect Kubernetes logs is an agent on every node that mounts the host's log folder. Talos is locked down by design, and its default pod security rules block that kind of host mount.

Instead, a single Alloy pod on the Raspberry Pi reads pod logs **through the Kubernetes API**. It needs no host mounts and no extra privileges:

```text
discovery.kubernetes "pods" {
  role = "pod"
}

loki.source.kubernetes "pods" {
  targets    = discovery.relabel.pod_logs.output
  forward_to = [loki.write.default.receiver]
}
```

The same pod also ships Kubernetes events. Those only live for about an hour in the API, so without this, the reason a pod got evicted overnight is gone by the time I would look at it. The full config is [alloy-logs/configmap.yaml](https://github.com/deepchhaiya/Homelab-ops/blob/main/kubernetes/apps/monitoring/alloy-logs/configmap.yaml).

Metrics work in a similar way. A `vmagent` pod on the Pi scrapes the cluster and pushes to VictoriaMetrics. The one exception is node-exporter, which does need host access, so it runs in its own privileged namespace.

Proxmox turned out to be the easiest. Every host has a metric server built in, under **Datacenter → Metric Server**. It speaks the InfluxDB protocol, and VictoriaMetrics accepts that directly on port 8428. That gave me per-VM and per-LXC usage from five hosts with no new container, exporter or API token.

![Proxmox Datacenter Metric Server page with one enabled InfluxDB entry named VictoriaInflux](/assets/images/proxmox-metric-server.png)
*The metric server entry in Proxmox, pointing at VictoriaMetrics.*

#### Decision - 4: Send the router logs, but not all of them equally

OPNsense sends its logs to Alloy on two syslog ports, using three rules. Below is the setup.

Optional: install the Telegraf plugin from **System → Firmware → Plugins** in OPNsense.

![OPNsense Firmware Plugins tab showing os-telegraf installed, with the other plugins hidden](/assets/images/opnsense-plugins-telegraf.png)
*The Telegraf plugin in OPNsense. The other plugins are hidden.*

Plugins were my first attempt at watching the router. I started with **os-node_exporter**, which gave me CPU, memory, disk and interface traffic. Then I replaced it with **os-telegraf**, because it covers the same ground and adds statistics from Unbound, my DNS resolver. Telegraf is still installed, and VictoriaMetrics scrapes it on port 9273.

They did their job for metrics, but I realized later that I also needed logs, and they didn't help with those. Telegraf can tell me how many DNS queries Unbound answered, but not which device asked for which domain. It also doesn't send me the firewall log, so Grafana couldn't show me what was being blocked. OPNsense's own Unbound report does list individual queries, but it only keeps them for 7 days. Telegraf was the only plugin that came close, so I googled a bit and asked AI for another way.

In the end, the logs needed no plugin at all. OPNsense can send its syslog to another machine from **System → Settings → Logging → Remote**. Alloy was already listening on port 1514, but I had never told OPNsense to send anything there. In September I finally added the first two targets, and the third one in December. For DNS, I also had to turn on **Log Replies** and **Tag Queries and Replies** in Unbound's advanced settings.

That makes three rules for shipping the logs. Two of them share port 1514, and Unbound has port 1515 to itself.

| Port | What it carries | Kept for | Description |
| ---- | --------------- | -------- | ----------- |
| 1514 | Firewall, Suricata, DHCP server, gateway and system logs | 30 days (firewall log: 14) | "Logs to alloy": the main rule, with the applications listed below |
| 1514 | WAN DHCP client (`dhclient`) and other user-level messages | 30 days | "dhclient (user facility) → Loki": selects a facility, because `dhclient` is not in the Applications list |
| 1515 | Every DNS reply from Unbound | 90 days | "unbound resolver logs to alloy": has its own port because Alloy drops everything on it that is not a DNS reply |

All three use TCP with RFC5424 turned on.

![OPNsense remote logging page with three enabled TCP rules: dhclient, main logs to Alloy, and Unbound resolver logs](/assets/images/opnsense-remote-logging.png)
*The three remote logging rules in OPNsense.*

![Main OPNsense logging rule on port 1514 with a list of applications selected and RFC5424 turned on](/assets/images/opnsense-logging-main-rule.png)
*The main rule, on port 1514.*

Selected Applications: audit, configd, dhcpd, dnsmasq, filter, gateways, hostwatch, kernel, lighttpd, monit, suricata and wireguard.

![dhclient logging rule on port 1514 with no applications selected and the facility set to user-level messages](/assets/images/opnsense-logging-dhclient-rule.png)
*The dhclient rule, also on port 1514.*

![Unbound logging rule on port 1515 with the resolver application and the info level selected](/assets/images/opnsense-logging-unbound-rule.png)
*The Unbound rule, on port 1515.*

I wanted DNS history because I lost it when I retired AdGuard Home in August. The firewall log is much noisier and I rarely look back more than a few days, so it gets the shortest retention. Loki can do this per stream:

```yaml
limits_config:
  retention_period: 720h        # 30 days
  retention_stream:
    - selector: '{job="opnsense_dns"}'
      priority: 10
      period: 2160h             # 90 days
    - selector: '{job="opnsense", program="filterlog"}'
      priority: 20
      period: 336h              # 14 days
  max_query_length: 2400h       # the default of 721h rejects a 90-day query
```

That last line is easy to miss. Without it, Loki keeps 90 days of DNS logs and then refuses to search them.

When I first measured the firewall log, it was running at about a million lines a day, and **97.9% of them were "pass out"**: the router noting that normal outbound traffic was allowed. Today only blocks and NAT entries are logged. In the 24 hours before I checked on December 22, that was about 168,000 lines, next to about 134,000 DNS replies.

**One thing to get right with Loki: keep IP addresses and domain names out of the labels.** Loki creates a separate stream for every combination of labels, so a label for each client and domain would create thousands of tiny streams and slow everything down. I store those fields as *structured metadata* instead. I can still filter on them, and on December 22 Loki held only 58 active streams.

#### Decision - 5: Dashboards and alerts live in Git

I don't build anything important by clicking in Grafana. Dashboards are JSON files, and datasources and alert rules are YAML files. They are all in the [provisioning folder](https://github.com/deepchhaiya/Homelab-ops/tree/main/infrastructure/observability-lxc/grafana/provisioning), and Grafana loads them from there. The exceptions are two community dashboards, which [one script](https://github.com/deepchhaiya/Homelab-ops/blob/main/infrastructure/observability-lxc/grafana/provisioning/dashboards/fetch-dashboards.sh) downloads into the same folder. If I lose the LXC, I clone the repo, restore one `.env` file, run that script and start the stack. I would lose the history, but not the setup.

One gotcha cost me some time. After a `git pull`, my config changes were ignored. Compose was mounting single files like `loki.yaml` into the containers. Git doesn't edit a file in place, it replaces it, so the container keeps holding the old one. The file on disk is new and the container still reads the previous version. The fix is to restart whatever changed:

```bash
git pull
docker compose restart victoriametrics loki alloy grafana
```

---

### What didn't work: silent alerts, twice

In May I added the first two alert rules, wired Grafana to Gotify with a webhook, and moved on. My test message arrived in Gotify, and at first real alerts arrived too. Then they went quiet. Grafana still showed the rules as healthy, so I put the silence down to my alert logic, not the delivery.

In November I was cleaning up Gotify, because it had collected more than 20,000 messages and the app had become slow. While going through it, I noticed the app I had created for Grafana alerts had **zero messages**.

The token Grafana was using did not match any app in Gotify. The path had worked at first, and I don't know when it broke, or why. In Part 6 I wrote that Suricata alerts reach Grafana "so I get alerted". The first half was true. I can't say the same for the second half, because I don't know if the path to my phone still worked by then.

Nothing was broken in a way I could see. **Silence looks exactly the same whether everything is fine or the alerting is dead.** Beszel's own alerts kept arriving during all of this, so only the Grafana side was quiet.

#### What I changed

**1. One Gotify app per type of alert.** Before, all Grafana alerts went to a single app. I split them up, and now each type has its own app and its own token. Grafana routes them by severity and category:

| Alert type | Gotify priority | Muted 23:00 to 07:00 |
|---|---|---|
| Critical (anything) | 8 | No |
| Security | 7 | No |
| Kubernetes | 5 | Yes |
| Network | 5 | Yes |
| Infrastructure | 4 | Yes |

Muted alerts are not lost. If a warning is still firing at 07:00, it is sent then. A disk at 86% can wait until morning, but a missing disk cannot.

**2. More rules, for things that have actually gone wrong here.** There are now 37 in [rules.yaml](https://github.com/deepchhaiya/Homelab-ops/blob/main/infrastructure/observability-lxc/grafana/provisioning/alerting/rules.yaml). "External disk mount missing" exists because of the DAS story in Part 4. "Backup overdue" and "OPNsense logs stopped arriving" exist because of this one: they fire when something goes *quiet*, which a normal error alert never catches.

**3. Something that watches Grafana.** Grafana cannot tell me that Grafana is down. So an n8n workflow on the Raspberry Pi checks Grafana, VictoriaMetrics, Loki and Gotify every 5 minutes. It also reads how many alert rules are active in Grafana, and treats fewer than 30 of the 37 as a failure. A failed check is repeated after 3 minutes, and if it fails again, the workflow messages me through Gotify. If Gotify is the one that is down, it sends an email instead. In return, Grafana has a rule that fires if n8n disappears, so each one watches the other. The workflow is in the repo as [monitoring-watchdog.json](https://github.com/deepchhaiya/Homelab-ops/blob/main/kubernetes/apps/n8n/workflows/monitoring-watchdog.json).

That third one also covers the half of Decision 2 I got wrong. I moved the monitoring off the Peladn, but **Gotify and NPM still run on it**. If the Peladn dies, Grafana will notice and have no way to tell me. The watchdog's email from the Pi is what closes that gap.

#### Then it went quiet again

On November 29, a week after the fix, the alert folder in Grafana was deleted, and all 37 rules went with it. Grafana only reads the alert rule files when it starts, so having them in Git did not bring them back. They stayed gone until I restarted Grafana on December 23.

The watchdog reported everything as healthy. At that time it only checked that Grafana was up, and Grafana was up. It just had no rules left to run. That is why the watchdog now counts them.

Is it fixed now? It is too early to say. Test alerts reach my phone on all the channels I tested, but no real Grafana alert has reached me since I split them up in November.

![Gotify showing a Grafana test alert in the Grafana Critical app](/assets/images/gotify-grafana-test-alert.png)
*A Grafana test alert in Gotify.*

As of December 24, all 37 rules are loaded and none of them has fired since the restart. The nearest is "Host running hot" for the Evo-X2. That machine keeps crossing 95°C, but the rule waits for a full hour above it on purpose, because short bursts of AI work are normal there. So the silence so far matches the rules, but it isn't proof.

### Was it worth it?

The setup helped me find external VPS IPs scanning files on my public Nextcloud endpoint. I later installed the CrowdSec plugin and created an additional dashboard. The CrowdSec plugin in OPNsense blocks public IPs using CrowdSec's threat database and protects my networks.

I was also able to trace an internet problem to some issue outside my network. Between late November and mid December my connection dropped three times, for between 3 and 11 minutes each. Before this setup, I would have rebooted the router and blamed it.

This time I could look back. During each drop, the gateway monitor showed 100% packet loss and incoming traffic on the WAN port fell to almost zero, but the port itself never went down and OPNsense never restarted anything. That pointed upstream of my router, and I had timestamps to give the ISP.

It also showed me a hole. I wanted to rule out a DHCP renewal on the WAN side, and could not, because I was not shipping those logs. I am now.

### What I would do differently

- **Test the alert path more than once.** My test message arrived, and so did the first real alerts, and the path still broke later. One successful test only proves that it worked that day. Test again after changing anything, and every now and then even if nothing changed. That is the cheapest lesson in this post.
- **Alert on silence early.** "Logs stopped arriving" and "backup overdue" should have been my first rules, not my thirtieth.
- **Start with Beszel and fewer dashboards.** I mostly rely on alerts, and open a dashboard only when I need to look into something. Between the two tools, only Beszel has sent me real alerts since I split up the Grafana ones in November.

### What's next
Part 8 is about backups: Proxmox Backup Server on the Evo-X2, the 26 TB drive, n8n running the jobs, and whether I can actually restore from those backups.
