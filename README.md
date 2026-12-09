# Agentic-Chatbot-using-LangGraph

## TLS certificate verification

The backend initializes `truststore` before importing HTTP clients so Tavily and
other HTTPS requests use the operating system's trusted certificate authorities.
Certificate and hostname verification remain enabled. On corporate networks,
this allows Python to trust an organization's TLS inspection CA when it is
already installed in the Windows certificate store.

After updating the backend, stop the running Streamlit process and restart it
from the project root:

```powershell
.\agentic_chatbot\Scripts\python.exe -m streamlit run app.py
```

If `CERTIFICATE_VERIFY_FAILED` persists, ask your network administrator to install
the approved root/intermediate CA certificates in the operating system trust
store. For Requests-based tools such as synchronous Tavily search, an
administrator-provided PEM CA bundle can also be configured with
`REQUESTS_CA_BUNDLE` before starting the application. This variable is not used
by every HTTP client. Do not disable TLS verification or use `verify=False`.