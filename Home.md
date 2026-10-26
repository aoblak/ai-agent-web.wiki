AI Agent Web
AI Agent Web packages reusable, platform-neutral operating rules and workspace bootstrap material for assistants across runtimes. Its purpose is to help an assistant inspect its workspace, separate evidence from assumptions, verify available tools, and report whether actions succeeded. The repository prompt does not grant capabilities that a runtime does not actually have.
Start here
Read [README.md](https://github.com/aoblak/ai-agent-web/blob/main/README.md). 
Use [MASTER_PROMPT.md](https://github.com/aoblak/ai-agent-web/blob/main/MASTER_PROMPT.md) explicitly in the assistant environment. 
For a file workspace, follow [AI_START_HERE.md](https://github.com/aoblak/ai-agent-web/blob/main/AI_START_HERE.md) and adapt the storage manifest to the existing structure. 
Inspect scripts/install_storage_bootstrap.py before using it with a storage root. 
The repository includes a contract test suite. The README describes deterministic synthetic evaluations and clarifies that they are not live provider calls. Provider-specific instruction files point to the shared prompt rather than defining separate protocols.