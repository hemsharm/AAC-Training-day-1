# Lab 5 - Terraform for NDO

## Step 1 - Install & Setup NDO

As you are sharing a pod, and there is only a single NDO per pod, work with your fellow student. Only one of you will be able to perform this step.

### 1.1

In your browser, connect to the Nexus Dashboard at `https://<NEXUS_DASHBOARD_IP>` and log in using the credentials provided in the training guide.

Navigate to the Admin Console, `Services`, `Service Catalog`, `Installed Services`. If NDO is not installed yet, go to `App Store`, select `Nexus Dashboard Orchestrator`, and click on `Install`. You can monitor of the progress of the installation in the `Installed Services` tab.

If NDO is already installed, you can skip this step.

### 1.2

NDO installation may take some time. While you are waiting for the installation to complete, add the ACI sites in Nexus Dashboard. Navigate to the Admin Console, `Sites`, click on `Add Site`. Enter the required site information:

* Site Type: ACI
* Name: APIC1
* IP Address: <ACI_SIMULATOR_IP>
* Username: <ACI_Username>
* Password: <ACI_Password>

Click on `Save`.

Add the 2nd site too.

### 1.3

When the NDO installation has been completed, enable the service by clicking on `Enable`. Once is has been enabled, you can connect to the NDO using the `Open` button.

### 1.4

In the NDO GUI, navigate to `Operate`, `Sites`, Verify NDO has connectivity to both APICs. Note, both are in unmanaged state.

## Step 2 - Update NDO Configuration Data

### 2.1

Open the `data/ndo/ndo.nac.yaml` file in your preferred editor. Ensure the NDO version number matches the version of the NDO in your lab pod. Update the APIC URL to match the IP address of your ACI simulator.

## Step 3 - Terraform Initialization

### 3.1

Notice that there are different working directories for Terraform for APIC and for NDO. These will create separate instances of Terraform. On your automation host, move to the NDO working directory:

````
cd workspaces/ndo
````

### 3.2

Inspect the `main.tf` file in this directory. It calls the NaC NDO module.

As you are sharing a pod, you will split up the areas to configure. 

If you are "student 1", set the `manage_tenants`, and `manage_schemas` options to false:

````
  manage_system            = true
  manage_sites             = true
  manage_site_connectivity = true
  manage_tenants           = false
  managed_tenants          = []
  manage_schemas           = false
  managed_schemas          = []
  deploy_templates         = false
````

If you are "student 2", set the `manage_system`, `manage_sites`, and `manage_site_connectivity` options to false:

````
  manage_system            = false
  manage_sites             = true
  manage_site_connectivity = false
  manage_tenants           = true
  managed_tenants          = []
  manage_schemas           = true
  managed_schemas          = []
  deploy_templates         = true
````

### 3.3

Initialize the Terraform working directory to download the required Terraform modules and providers:

````
terraform init
````

You should see all required modules and providers being downloaded. Finally you should see a message saying:

````
Terraform has been successfully initialized!
````

All modules and providers are stored by Terraform in a folder named `.terraform`. Inspect the content of this folder. Note this folder is managed by Terraform. Do not modify its content.

## Step 4 - Terraform Plan

### 4.1

Set the environment variables that define the IP address of the Nexus Dashboard and its credentials:

````
export MSO_URL=https://<NEXUS_DASHBOARD_IP>
export MSO_USERNAME=<ND_Username>
export MSO_PASSWORD=<ND_Password>
````

### 4.2

Create a Terraform plan, and save the plan in a file named `plan.tfplan`:

````
terraform plan -out=plan.tfplan
````

### 4.3

Convert the Terraform plan into a readable format:

````
terraform show -no-color plan.tfplan > plan.txt
````

Have a look into the Terraform plan using your preferred editor.

## Step 5 - Terraform Apply

### 5.1

Apply the configuration to the NDO. As we have saved the Terraform plan created in the previous step, we can directly apply this plan without re-creating it:

````
terraform apply plan.tfplan
````

If all resources have been created successfully, you will see a message like:

````
Apply complete! Resources: 33 added, 0 changed, 0 destroyed.
````

### 5.2

In this lab we use the local working directory to store the Terraform state file. Verify the state file has been created. Note that this state file for NDO is separate from the state file for APIC located in a separate working directory.

````
ls -la terraform.tfstate
````

### 5.3

In the NDO GUI, navigate to `Operate`, `Sites` again. Verify APIC1 is now in managed state.

Navigate to `Operate`, `Tenants`, or to `Configure `, `Tenant Templates`to verify the configurations applied via Terraform.
