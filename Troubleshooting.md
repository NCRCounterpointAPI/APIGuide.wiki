# Troubleshooting the NCR Counterpoint API

## Installation
**Symptoms:**
After installing the API server, the server is not accessible via SSL (`https://<server>:<port>/app/index.htm#/login`).

**Problem:**
A valid SSL certificate is not properly installed and bound to the port being used.

**Solution:**
There may be a problem with the SSL certificates. SSL certificates work the same with the API server as they do for other web servers. This MSDN page has information on how to check the binding of the SSL certificate: https://msdn.microsoft.com/en-us/library/ms733791(v=vs.110).aspx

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