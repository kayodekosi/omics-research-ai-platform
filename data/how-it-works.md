# How it works

Step 1: User logs in and creates project. The researcher authenticates and opens a new workspace.
Step 2: Upload omics files. Files such as CSV, FASTQ, or mzML are sent to the platform.
Step 3: Data validation and storage. The system checks format, encrypts the data, and stores it in secure storage.
Step 4: Select analysis and run LLM. The user chooses hypothesis generation; the LLM processes the data.
Step 5: View and export results. Generated hypotheses appear in a dashboard and can be downloaded.
Step 6: Logging and safety checks. All actions are logged and any unsafe output is flagged.

Tools: Python, Docker, vLLM, Elasticsearch, PostgreSQL, Prometheus, LangGraph.
