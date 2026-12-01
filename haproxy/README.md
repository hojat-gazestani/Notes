# HAProxy — Practical Learning Notes and Lab Reference

This directory is a practical reference for learning, configuring, and experimenting with **HAProxy**. It brings together conceptual notes, installation and lab preparation steps, configuration examples, diagrams, and operational procedures collected while building and testing HAProxy environments.

The material is intended to be explored alongside the companion lab repository and video walkthroughs.

## Related projects and learning resources

- **[HAProxy lab repository](https://github.com/hojat-gazestani/HAProxy)** — the companion repository for the hands-on HAProxy project and lab work.
- **[HAProxy LAB on VirtualBox — YouTube playlist](https://www.youtube.com/playlist?list=PLiOKisJtnuNuTXKZwh7S9wZ51feHiCEYu)** — video walkthroughs that accompany the lab.
- **[HAProxy official website](https://www.haproxy.org/)** — project information, downloads, and documentation.

## Learning path and notes

The notes are grouped by topic. Follow the sections in order for a progressive introduction, or jump directly to a subject when using this directory as a reference.

### 1. Core concepts

Start with the networking and proxy concepts that help explain how HAProxy handles client connections and distributes traffic.

- [Network protocols](<01-Conepts/01-Protocols.md>)
- [Tune timeouts](<01-Conepts/02-Tune Timeouts.md>)
- [Proxy concepts](<01-Conepts/03-Proxy.md>)
- [Load balancers](<01-Conepts/04-Load balancer.md>)

### 2. Lab preparation

Prepare a server environment and install HAProxy before moving on to configuration examples.

- [HAProxy lab preparation](<02-lab preparation/ha_proxy.md>)
- [HAProxy installation](<02-lab preparation/01-HAProxy installation.md>)

### 3. HAProxy configuration

Work through the main configuration topics, from frontend/backend structure to traffic distribution and availability.

- [Frontend and backend](<03-HAProxy/01-Backend-Frondend.md>)
- [Timeout configuration](<03-HAProxy/02-timeout.md>)
- [Listen sections](<03-HAProxy/03-listen.md>)
- [Load-balancing algorithms and configuration](<03-HAProxy/04-loadbalance.md>)
- [Layer 4 load balancing](<03-HAProxy/05-Layer 4 load balancer.md>)
- [Layer 7 load balancing](<03-HAProxy/06-Layer 7 load balancer.md>)
- [Health checks](<03-HAProxy/07-health check.md>)
- [Slow start](<03-HAProxy/08-Slowstart.md>)
- [Access control lists (ACLs)](<03-HAProxy/09-ACL.md>)
- [Active/active and cluster notes](<03-HAProxy/20-ActiveActive cluster.md>)

### 4. TLS and certificates

Explore common ways to handle encrypted traffic at the proxy layer.

- [TLS termination](<04-Certificate/01-sslTermination.md>)
- [TLS passthrough](<04-Certificate/02-sshPashthrough.md>)
- [TLS re-encryption](<04-Certificate/03-rencrypt.md>)
- [Redirect HTTP to HTTPS](<04-Certificate/04-redirect-HTTP-HTTPS.md>)

### 5. Logging

- [HAProxy logging](<05-Logging/01-logging.md>)

### 6. High availability with Keepalived

- [HAProxy active/passive configuration with Keepalived](<07-keepalive/01-Keepalive.md>)
- [HAProxy Runtime API and command-line administration](<07-keepalive/03-command-line.md>)

## How to use these notes

1. **Start with the concepts** to understand proxies, load balancing, protocols, and timeout behavior.
2. **Prepare the lab** using the installation and environment notes.
3. **Apply one configuration topic at a time** and test the behavior in an isolated environment.
4. **Use the companion repository and video playlist** to follow the practical lab work.
5. **Validate configuration changes** before reloading or restarting HAProxy. For example:

   ```bash
   sudo haproxy -c -f /etc/haproxy/haproxy.cfg
   ```

6. **Check version-specific behavior** against the official HAProxy documentation before reusing older examples.

## Diagrams and screenshots

The individual Markdown notes include diagrams, screenshots, and configuration examples where they are relevant. Those references are kept with the corresponding topic so that each explanation can be read in context.

## Notes and cautions

This directory is a learning and lab reference, not a production-ready deployment guide. Some examples may reflect an earlier HAProxy release or a specific lab environment. Before adapting them for production:

- Check compatibility with your HAProxy version and operating system.
- Review bind addresses, ports, ACLs, certificates, and backend targets.
- Replace example IP addresses, hostnames, and domain names with values for your environment.
- Protect private keys, credentials, and other sensitive configuration.
- Test health checks, failover, and reload behavior before relying on them.

---

*Part of the [Infrastructure Engineering Notes](../README.md) collection.*
