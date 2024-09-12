# Apache Superset - Data Visualization and Embedding Guide

This document serves as a comprehensive guide on using Apache Superset for data visualization and embedding its dashboards into React applications. <br> Apache Superset is an open-source analytics platform designed to facilitate data visualization and exploration.

## 1. Data Visualization with Apache Superset

### 1.1 Visualisation Engine Overview

Apache Superset has been selected as the primary visualization dashboard and reporting tool. The following sections provide an overview of the Visualisation Engine (VE) functionalities, capabilities, integration with datasets, and deployment details.

#### Connection with External Databases

Superset supports a wide range of databases, including MySQL, PostgreSQL, Oracle, and modern tools like Presto, Trino, and Apache Druid. To connect to an external database:

1. Navigate to the "Data" menu.
2. Select "Database Connections".
3. Click on the "+DATABASE" button.
4. Enter the connection details such as database type, hostname, username, and password.

![image](https://github.com/user-attachments/assets/ad20624f-54db-4213-a340-8b3256821d7e)

#### File Uploading

Files can be uploaded into VE via the web interface or REST API:

1. Navigate to the “Upload CSV to database” page under the “Data” menu.
2. Choose the target database and table.

For API-based uploads:
- Use the REST API endpoint developed with FAST API.
- Specify the file and target table name. If the table does not exist, it will be created; otherwise, data will be stored in the existing table.

![image](https://github.com/user-attachments/assets/f07ea325-936a-422d-a630-737d54bc9e6c)

#### Dashboard Creation

To create a new dashboard in Apache Superset:

1. Navigate to the “Dashboards” page.
2. Click on the “+ DASHBOARD” button.
3. Edit the dashboard name and add or create charts.

![image](https://github.com/user-attachments/assets/aaed6a3f-1da2-4db3-b33d-a11c5a9e4f73)

#### User and Role Management

VE includes a robust user and role management system:

- Supports authentication methods like LDAP, OAuth, and SSO.
- Role-Based Access Control (RBAC) system with predefined and custom roles.

#### Deployment Configuration

Apache Superset has been deployed using Docker containers with Docker Compose for orchestration. This setup ensures a consistent, scalable, and reliable environment.

#### Connection with Data Spaces

For ENERSHARE pilots and stakeholders, a Data Space connection implementation is required to use the NTUA Visualisation Engine. This connection translates datasets into one of the storage options supported by NTUA VE, enabling visualization and data analysis as a service.

---

## 2. Deploying & Embedding Apache Superset Dashboards in React Apps

This section provides a guide for embedding Apache Superset dashboards into React applications.

### 2.1 Apache Superset Configuration

#### Step 1: Clone Superset's GitHub Repository

Clone Superset's repo in your terminal with the following command:

```bash
git clone https://github.com/apache/superset.git
```

#### Step 2: Update Superset Configuration
In `superset\docker\pythonpath_dev\superset_config.py`, add the following configurations:

```python
ENABLE_CORS = True
CORS_OPTIONS = {
    'supports_credentials': True,
    'allow_headers': ['*'],
    'resources': ['*'],
    'origins': ['*']
}

TALISMAN_ENABLED = False
HTTP_HEADERS={"X-Frame-Options":"ALLOWALL"}
WTF_CSRF_ENABLED = False
```

Also, update the **FEATURE_FLAGS** variable, update as follows:
```python
FEATURE_FLAGS = {"ALERT_REPORTS": True, "EMBEDDED_SUPERSET": True}
```

In `docker-compose-non-dev.yml` change the version as follows (3.1.0 is stable in regard to embedding dashboards):
```bash
x-superset-image: &superset-image apachesuperset.docker.scarf.sh/apache/superset:3.1.0
```

#### Step 3: Run Apache Superset
In order to run your **Apache Superset** instance, do the following:
```bash
cd \superset
```
```bash
docker compose -f docker-compose-non-dev.yml up
```
Wait for all the containers to run and the Apache Superset to be properly initialized. \
This can take some minutes.

#### Step 4: Make your dashboard embeddable
1. In order to make your dashboard embeddable, navigate to the dashboard's page. \
2. Press the "Options" button on the top right (next to "EDIT DASHBOARD") and choose "Embed dashboard". \
3. In the "Allowed Domains" text field, add your dashboard's root link.
4. Press the "ENABLE EMBEDDING" button.
5. An SDK will appear. Copy it, or store it somewhere.

#### Step 5: Create a guest user
Apply the "Public" role to that user.

#### Step 6: Update "Public" role permissions
Add the following:
- [x] can read on SavedQuery
- [x] can read on CssTemplate
- [x] can read on ReportSchedule
- [x] can read on Chart
- [x] can read on Annotation
- [x] can read on Dataset
- [x] can write on Dataset
- [x] can read on Log
- [x] can read on Dashboard
- [x] can read on Database
- [x] can read on Query
- [x] can read on Advanced DataType
- [x] can read on Embedded Dashboard
- [x] can read on Row Level Security
- [x] can explore json on Superset
- [x] can dashboard on Superset
- [x] can grant guest token on SecurityRestApi
- [x] can read on SecurityRestApi
- [x] can read on RowLevelSecurity

### 2.2. React application configuration

#### Step 1: Install the needed libraries
To achieve embedding Apache Superset dashboards in your React application, you will need to install the Embedded SDK.
```bash
npm install @superset-ui/embedded-sdk
```

#### Step 2: Import in your component
To import the library in your component, add this:
```bash
import {embedDashboard} from "@superset-ui/embedded-sdk";
```

#### Step 3: Acquire the access token to embed a dashboard
To do so, execute the following JavaScript code:
```javascript
const getGuestToken = () => {
        return axios.post( // Added 'return' here
            'http://{ApacheSupersetDomain}/api/v1/security/login',
            {
                username: {administrator username},
                password: {administrator password},
                provider: "db",
                refresh: true,
            },
            {
                headers: {
                    'Content-Type': 'application/json',
                }
            }
        )
            .then(response => {
                let data = JSON.stringify({
                    "resources": [
                        {
                            "type": "dashboard",
                            "id": {SDK acquired from Apache Superset UI}
                        }
                    ],
                    "rls": [],
                    "user": {
                        "username": {guest user username}
                    }
                });

                let config = {
                    method: 'post',
                    maxBodyLength: Infinity,
                    url: 'http://{{ApacheSupersetDomain}}/api/v1/security/guest_token/',
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${response.data.access_token}`,
                    },
                    data: data
                };

                return axios.request(config)
                    .then((response) => {
                        return response.data.token;
                    })
                    .catch((error) => {
                        console.log('Error acquiring guest token.');
                    });
            })
            .catch((error) => {
                console.log('Error acquiring admin token.');
            });
    }
```

#### Step 4: Create the embedded dashboard
To do so, execute the following JavaScript code in your component:

```javascript
useEffect(() => {
        const embed = async () => {
            await embedDashboard({
                id: {SDK acquired from Apache Superset UI}, // given by the Superset embedding UI
                supersetDomain: "{ApacheSupersetDomain}",
                mountPoint: document.getElementById("dashboard"), // html element in which iframe render
                fetchGuestToken: () => getGuestToken(),
                dashboardUiConfig: {
                    hideTitle: true,
                    hideChartControls: true,
                    hideTab: true,
                },
            })
        }
        if (document.getElementById("dashboard")) {
            embed()
        }
    }, [])
```

#### Step 5: Render the dashboard in the component's JSX
```jsx
return (
    <div>
        <h1>How to Embed Superset Dashboard into React</h1>
        <div id="dashboard"/>
    </div>
);
```

## 3. Deploying Apache Superset over HTTPS using NGINX Proxy Manager
#### **Prerequisites**:   
**Apache Superset** must be already deployed on a Virtual Machine (Section 2).  
Following, a sub-domain (e.g., visualizations.your-domain.com) must be created in the Virtual Machine. 

### Step 1: Deploy NGINX Proxy Manager on your Virtual Machine
To do so, the docker-compose.yml file is the following: 
```yaml
version: '3.8'
services:
  app:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      - '80:80'   # Public HTTP Port
      - '443:443' # Public HTTPS Port
      - '81:81'   # Admin Web Port

    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
```

### Step 2
Open the NGINX Proxy Manager on http://your-domain:81.  
Follow the instructions [here](https://nginxproxymanager.com/guide/#quick-setup) (step 4 and below) to initialize your account.

### Step 3

Navigate to **_SSL Certificates_** >> **_Let's Encrypt_** and create a certificate a new certificate for your subdomain, like in the following image:  
![1](https://github.com/user-attachments/assets/d019c520-ac68-4af3-b550-15df6f8e5b28)

#### Step 4
Navigate to **_Hosts_** >> **_Proxy Hosts_** and add a new one.
- **Domain names**: Your subdomain for Apache Superset.
- **Forward Hostname / IP**: The name of the Keycloak container
- **Forward Port**: 8088 (default exported port by Apache Superset)

The image below, show the other options that should be entered.  
![2](https://github.com/user-attachments/assets/ff1e9857-e47b-4616-86a7-04c2c92842ed)

In the SSL Certificate field, choose the certificate you created above (**below an example, existing certificate is selected**).
![3](https://github.com/user-attachments/assets/501ac71f-a085-4dbe-8d3a-a821163bbd29)

### The end
🎉 Apache Superset runs in https://your-subdomain!

## 4. Configuring Main Logo, Favicon & Platform name 
In `superset\docker\pythonpath_dev\superset_config.py`, add the following configurations:

```python
APP_NAME = '<Your Platform Name>'
APP_ICON = '/static/assets/images/<Your Logo Filename>'
LOGO_TOOLTIP = "<Your Platform Name Tooltip>"
LOGO_RIGHT_TEXT = "<Your Logo Right Text>"
FAVICONS = [{"href": "/static/assets/images/<Your Favicon Filename>"}]
```

The files for the platform logo and favicon must be placed in `/static/assets/images/`.
In order for the changes to take place, after running the containers, the following commands must be executed.

```bash
sudo docker cp superset-frontend/src/assets/images/<Your Logo Filename> superset_app_new:/app/superset/static/assets/images/
```

&

```bash
sudo docker cp superset-frontend/src/assets/images/<Your Favicon Filename> superset_app_new:/app/superset/static/assets/images/
```

Finally, restart the containers.