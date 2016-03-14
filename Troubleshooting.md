# Troubleshooting the NCR Counterpoint API

## Installation
**Symptoms:**
After installing the API server, the server is not accessible via SSL (`https://<server>:<port>/app/index.htm#/login`), but it is accessible via non-SSL (`http://<server>:<port>/app/index.htm#/login`).

**Problem:**
Either the server is not configured to use SSL, or a valid SSL certificate is not properly installed and bound to the port being used.

**Solution:**
To ensure the API server is configured to use SSL, make sure the line with key="SSL" below is not present in the CPAPI.Console.exe.config file. If it is, delete the line frome the CPAPI.Console.exe.config file, then restart the server
```
    <appSettings>
      <add key="Port" value="81" />
      <add key="SSL" value="false"/>
      <add key="webPages:Enabled" value="false" />
      <add key="CORSHeaders" value="Content-Type, Authorization, Company, APIKey, Workgroup" />
      <add key="ClientSettingsProvider.ServiceUri" value="" />
    </appSettings>
```

If that doesn't fix the issue, there may be a problem with the SSL certificates. SSL certificates work the same with the API server as they do for other web servers. This MSDN page has information on how to check the binding of the SSL certificate: https://msdn.microsoft.com/en-us/library/ms733791(v=vs.110).aspx

## Configuration
**Symptoms:**

**Problem:**

**Solution:**

## Usage
**Symptoms:**

**Problem:**

**Solution:**

## Other
**Symptoms:**

**Problem:**

**Solution:**