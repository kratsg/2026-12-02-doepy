Using the uchicago-af MCP tools, run these calls and summarize the results
in one compact table (one row per step: step, tool(s), key result). No platform
explanation, no extra commentary.

Start the slow steps first so they run in the background:

1. condor_submit_job — submit this 10-second test job verbatim:

     universe             = vanilla
     executable           = /bin/sleep
     transfer_executable  = False
     arguments            = 10
     output               = demo-$(Cluster).out
     error                = demo-$(Cluster).err
     log                  = demo-$(Cluster).log
     request_cpus         = 1
     request_memory       = 1GB
     queue

2. jhub_create_jupyter_server — image
   hub.opensciencegrid.org/usatlas/ml-platform-cpu:latest, cpu_cores=2,
   memory_gb=4, name="mcp-demo".

Then the read-only tour:

3. af_whoami — my username, how many groups I'm in, and which services my
   permissions open (don't list every group)
4. af_list_mcp_servers — the backend service catalog and live availability
5. condor_query_pool — a summary of the batch pool: slots by state, total
   CPUs and how many are claimed
6. af_rate_limits — the call limits that apply to me and how much I've used

Close the loop:

7. condor_watch_jobs on the job's ClusterId with event="done" (it fires
   immediately if the job already finished). Then condor_query_jobs on that
   ClusterId with projection [LastRemoteHost, ExitCode, QDate, JobStartDate,
   CompletionDate, RemoteWallClockTime] — report the slot it ran on, the
   queue wait, the runtime, and the exit code.
8. jhub_get_jupyter_server for "mcp-demo" — report its status and node (the
   notebook URL is shown only in the portal).
9. af_usage with days=1 — how many tool calls I made today, by service.
