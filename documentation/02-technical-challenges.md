
# Technical Challenges and Solutions

During the deployment of this Home SOC lab, several technical challenges were encountered and investigated.

## 1. Limited System Resources

**Challenge:**

The computer had limited available memory for running multiple Docker containers, especially the Wazuh Indexer.

**Solution:**

The OpenSearch Java heap allocation was reduced from 1 GB to 512 MB:

```yaml
OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m
```

The Docker Compose configuration was validated before restarting the services.

**Result:**

The three Wazuh services successfully started in the local environment.

## 2. SSL Certificate Generation and Permissions

**Challenge:**

Certificate generation produced a `find: command not found` message, and generated certificate files had restrictive permissions.

**Solution:**

The certificate directory permissions were reviewed and corrected where necessary.

**Result:**

The required certificates were generated and the Wazuh services were able to initialize.

## 3. Dashboard Connectivity

**Challenge:**

During the initial startup, the Dashboard experienced connection errors while the Indexer and Manager were still initializing.

**Solution:**

Docker logs and service status were checked. The services were allowed to initialize before testing Dashboard connectivity again.

**Result:**

The Dashboard became accessible through HTTPS at `https://localhost`.

## 4. Windows Agent Enrollment

**Challenge:**

The Windows endpoint needed to communicate with the Wazuh Manager running inside Docker.

**Solution:**

The Wazuh Agent was configured with the local manager address. The Windows service was started and connectivity was verified.

**Result:**

The `Windows-HomeSOC` endpoint appeared as active in the Wazuh Dashboard.

## 5. Security Configuration Assessment

**Challenge:**

Wazuh reported a failed CIS check related to PowerShell Transcription.

**Solution:**

The corresponding Windows policy settings were configured through the registry and the SCA check was reviewed again.

**Result:**

Wazuh subsequently reported this specific check as Passed.

**Limitation:**

The agent displayed the CIS Microsoft Windows 11 Enterprise Benchmark. The compatibility of this benchmark with the endpoint configuration requires further investigation. The reported score should not be interpreted as proof of full CIS compliance.

## Lessons Learned

This project provided practical experience with:

- Docker resource management.
- Linux permissions and certificate handling.
- SIEM deployment and troubleshooting.
- Windows endpoint monitoring.
- Security Configuration Assessment.
- Log analysis and security event investigation.
