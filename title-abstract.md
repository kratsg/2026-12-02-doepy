# The Facility Is the Context: Agentic Computing Infrastructure for Analysis at Scale

*Python Exchange for Department of Energy staff (DOEPy) · 2026-12-02 · about 30 min incl. live
demo, then questions · Giordon Stark (University of Chicago)*

Python Exchange: <https://meetup.doepy.org>

Large language model agents are becoming useful for software development and scientific
analysis, but making them useful on shared computing infrastructure requires more than the
model itself. Agents need reliable access to the software, data, workflows, and identities
that researchers already use.

This talk introduces the Model Context Protocol (MCP) as a practical interface between AI
agents and scientific software. I will briefly discuss how MCP can expose existing Python
libraries, databases, experiment services, Jupyter environments, and batch systems, and then
show how these pieces come together in an MCP platform developed for the UChicago Analysis
Facility.

The platform provides a common gateway for MCP services while handling authentication,
authorization, and credential brokering separately from the individual services. This allows
agents to work with resources such as Rucio, Jupyter, filesystems, and HTCondor without
directly handling users' long-lived credentials.

Using examples from the ATLAS Analysis Facility and work extending this approach across
experiments, I will discuss what works today, the infrastructure challenges that remain, and
what an MCP-based approach could mean for making agentic computing portable across scientific
facilities.

Drawn from: the Knowledge Bases and Agents for CERN talk (2026-10-19, the starting point), the
Nikhef colloquium (2026-07-01, which sets the layout), "Model Context Protocol for Scientific
Software" (PyHEP.dev 2026, 2026-09-07), the UH AI rap session (2026-09-24), and the HTCondor
Workshop Autumn 2026 (2026-10-01).
