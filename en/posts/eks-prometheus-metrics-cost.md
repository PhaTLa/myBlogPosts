+++
date = '2026-12-08T00:00:00+07:00'
draft = false
title = 'I Cut My EKS Metrics Bill, Then Needed the Data'
description = "How I reduced the cost of Prometheus on EKS, lost the history I later needed, and the calculation I would do first next time."
author = 'Phạm Tùng Lâm'
authorLink = 'https://www.linkedin.com/in/alexpham15010305'
tags = ['AWS', 'EKS', 'Kubernetes', 'Prometheus', 'Observability', 'Cost Optimization']
categories = ['DevOps', 'AWS', 'Kubernetes']
+++

Some cost optimizations make you feel clever on the day and send you the real invoice much later. Mine was Prometheus on EKS. I reviewed what we spent on monitoring, found that metrics were the biggest part, collected fewer of them and shortened how long we kept them.

Costs went down. If the story ended there, this would be a victory post. Later, though, I needed to look back at old data, and the old data had been part of the savings.

Here is what I got wrong in the reasoning, and what I would do instead. If you are about to open `values.yaml` for "a quick optimization", it may be worth ten minutes first.

<!--more-->

## Where the money goes

Nobody bills you per metric when you host Prometheus yourself. The cost is spread across memory, the larger node you need to fit that memory, and the EBS volume behind it. Cost Explorer has no line that says "this is your monitoring", so you only find it by looking for it.

The usual culprit is the number of time series. Add `pod`, `path` and `status` labels to a metric and every combination of values becomes a series of its own. Kubernetes makes this worse because pods come and go all day, and each new pod brings a fresh set of series with it. A modest cluster can produce a surprising number.

Histograms multiply it again: each bucket is a series. Take twenty buckets, multiply by your pods, then by your endpoints, and you can see where this goes.

## What I cut

I turned two dials: **collect less** and **keep it for less time**.

Both sounded reasonable. Don't gather what you don't need, don't store what's old. The dashboards still worked and the cost fell, so I had no reason to doubt myself.

What I missed is that these two changes look alike and do quite different things:

| | Fewer series | Shorter retention |
|---|---|---|
| Mainly saves | Memory, then CPU and disk | Disk |
| What you lose | The dropped metrics, from now on | The history of **every** metric |
| If you change your mind | Turn it back on, new data arrives | Whatever was deleted is gone |

The first row matters most. Prometheus keeps active series in memory, while older data already sits on disk, so shortening retention does very little for memory use. If your problem is memory and node size, retention is the wrong dial.

## Then I needed the history

Most of the time, the question you ask of monitoring is "are we okay right now?" A few days of data answers that comfortably, which is why nothing felt missing after the cut.

The other question comes up less often and is harder: "was it always like this?" You need something to compare against, and I had let mine expire. Config can be rolled back; deleted samples can't. Raising retention again only starts the clock from today.

The annoying part is that there was nobody to blame. Prometheus did exactly what I told it to.

## What was that history actually costing?

This is the calculation I should have done *before* the cut. The formula is in the [Prometheus documentation](https://prometheus.io/docs/prometheus/latest/storage/), which also says a sample takes only 1-2 bytes on average:

```text
disk = retention in seconds × samples per second × bytes per sample
```

As an example (illustrative numbers, not the system I worked on), take 100,000 series scraped every 30 seconds at 1.5 bytes per sample:

| Retention | Estimated disk |
|---|---|
| 10 days | about 4.3 GB |
| 30 days | about 13 GB |
| 90 days | about 39 GB |

Going from 10 days to 90 costs roughly 35 GB. Multiply that by the gp3 price in your region, compare it with the price of a node, and it becomes clear which one to go after. With several million series the answer may change, but you still have to do the sum to find out.

## What I would do now

### 1. Measure before cutting

Prometheus can tell you which metrics hold the most series. The service name below depends on your Helm release name:

```bash
kubectl -n monitoring port-forward svc/kube-prometheus-stack-prometheus 9090:9090

# In another terminal
curl -s 'http://localhost:9090/api/v1/status/tsdb?limit=20' \
  | jq '.data.seriesCountByMetricName'
```

Check that list against your dashboards, alerts and recording rules. Anything near the top that nobody uses is your first candidate.

### 2. Check what the chart already drops

Many older guides hand you a long list of metrics to drop. The current kube-prometheus-stack (I checked 94.5.0) already drops many API server buckets and cAdvisor metrics, so pasting in one of those lists may achieve little.

It can even backfire. `metricRelabelings` is a list, and **Helm replaces lists instead of merging them**. Add a single rule of your own to `kubeApiServer.serviceMonitor.metricRelabelings` and all the default rules there disappear, so your series count can go *up* after you "optimize" it. If you add a rule, copy the defaults across too.

### 3. Cut series first, then think about retention

For kube-state-metrics, the cleanest place to cut is at the source:

```yaml
# values.yaml for kube-prometheus-stack
kube-state-metrics:
  metricDenylist:
    - ^kube_pod_tolerations$   # example: only block what you know is unused

prometheus:
  prometheusSpec:
    retention: 90d
    retentionSize: 80GB        # leaves headroom on the 100Gi volume below
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: gp3
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 100Gi
```

Two details are worth knowing. The chart keeps only 10 days by default, so if you have never touched `retention`, you are already cutting history. And when you set both `retention` and `retentionSize`, whichever limit is hit first wins: ask for 90 days on a disk that fits 40, and you get 40. On a running cluster, also note that changing the size here won't necessarily grow the existing volume.

### 4. Keep only a few things for a long time

Retention in Prometheus is global; you can't set it per metric. If I needed a full year, I would choose a few signals that matter (traffic, error rate, latency, CPU and memory per service), aggregate them with recording rules, and `remote_write` only those to long-term storage.

Thanos and Mimir both do this, but each is another system to look after, so on a small cluster I would buy more disk first. Don't expect downsampling to save space either: [the Thanos docs](https://thanos.io/tip/components/compact.md/) say it doesn't. It exists to make long-range queries fast.

## Before you cut

These are the questions I would now ask before reducing anything in monitoring:

- Is the cost in memory, disk or nodes, and does this dial affect that one?
- How much will it save? Have I worked out the number?
- Does any dashboard, alert or rule use this metric?
- What is the furthest back I might need to compare: a week, a quarter, the same time last year?
- If I'm wrong, can I get it back?

The last one is the question I didn't ask. I would cut the series again. Before shortening retention, I would do the sum first, because nobody notices old data until the day they need it.

---

*Ever cut the wrong thing in your monitoring? Tell me on [LinkedIn](https://www.linkedin.com/in/alexpham15010305) or by [email](mailto:phamtunglam.workmail.public@gmail.com). I'd like to know I'm not the only one.*
