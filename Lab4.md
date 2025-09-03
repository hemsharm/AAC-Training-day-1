# Lab 4 - Terraform for APIC

In this lab you will use Terraform to configure the APIC.

## Step 1 - Start NaC Terraform Container (optional)

If you are running AAC on your local laptop, and you have Terraform installed, or if you have started a NaC Terraform container on the Control VM in Lab 3 already, you can skip this step.

### 1.1

If you are using the Control VM, start a NaC Terraform container with your name using the following `kubectl` command:

````
kubectl run nac-aci-<YOUR_NAME> --image=danischm/nac:0.1.3 sleep infinity
````

Connect to the container:

````
kubectl exec -it nac-aci-<YOUR_NAME> -- bash
````

### 1.2

Verify Terraform is installed in the container:

````
terraform --version
````

## Step 2 - Terraform Initialization

### 2.1

Move to the sample AAC inventory you have downloaded in Lab 3:

````
cd cms-aac-inventory-day-1
````

Notice that there are different working directories for Terraform for APIC and for NDO. These will create separate instances of Terraform. Move to the working directory for APIC:

````
cd cms-aac-inventory-day-1/workspaces/apic/
````

### 2.2

Inspect the `main.tf` file in this directory. It calls the NaC ACI module.

As you are sharing a pod, you will split up the policies and tenants you configure. 

If you are "student 1", set the `manage_tenants` option to false:

````
  manage_access_policies    = true
  manage_fabric_policies    = true
  manage_pod_policies       = true
  manage_node_policies      = true
  manage_interface_policies = true
  manage_tenants            = false
````

If you are "student 2", set all options except of `manage_tenants` to false:

````
  manage_access_policies    = false
  manage_fabric_policies    = false
  manage_pod_policies       = false
  manage_node_policies      = false
  manage_interface_policies = false
  manage_tenants            = true
````

### 2.3

Initialize the Terraform working directory to download the required Terraform modules and providers. This is done using the `terraform init` command:

````
terraform init
````

You should see all required modules and providers being downloaded. Finally you should see a message saying:

````
Terraform has been successfully initialized!
````

All modules and providers are stored by Terraform in a folder named `.terraform`. Inspect the content of this folder. Note this folder is managed by Terraform. Do not modify its content.

## Step 3 - Terraform Plan

Once Terraform has been successfully initialized, you are ready to execute a Terraform plan, which indicates the objects that will be added to/removed from the ACI fabric in order to create the desired configuration.

### 3.1

Set the environment variables that define the IP address of the APIC and its credentials:

````
export ACI_URL=https://<IP of ACI Simulator>
export ACI_USERNAME=<Username on ACI Simulator>
export ACI_PASSWORD=<Password on ACI Simulator>
````

### 3.2

Create a Terraform plan, and save the plan in a file named `plan.tfplan`. At this stage no configuration changes will be made to the APIC yet, but the APIC will be queried to refresh the state entries in the Terraform statefile (if any).

````
terraform plan -out=plan.tfplan
````

### 3.3

Convert the Terraform plan into a readable format:

````
terraform show -no-color plan.tfplan > plan.txt
````

Have a look into the Terraform plan using your preferred editor.

## Step 4 - Terraform Apply

### 4.1

At this stage, you will finally apply the configuration to the APIC. As we have saved the Terraform plan created in the previous step, we can directly apply this plan without re-creating it:

````
terraform apply plan.tfplan
````

If all resources have been created successfully, you will see a message like:

````
Apply complete! Resources: 356 added, 0 changed, 0 destroyed.
````

### 4.2

In your browser, go to `https://<SIMULATOR_IP>`, log into the APIC, and verify some configurations applied via Terraform.

### 4.3

In this lab we use the local working directory to store the Terraform state file. The state file is named `terraform.tfstate`. Verify the state file has just been created:

````
ls -la terraform.tfstate
````

## Step 5 - Modify Configuration

In the previous step, you did the initial configuration. Terraform therefore applied the entire configuration. In this step, you will modify the existing configuration. Terraform will apply the changes only.

### 5.1

Add one resource to any of the APIC configuration files. If you are "student 1", for example add a VLAN pool in `access_policies.nac.yaml`:

````
---
apic:
  access_policies:

    vlan_pools:
      - name: STATIC2
        ranges:
          - from: 201
            to: 299
````


If you are "student 2", for example add a bridge domain to tenant PROD in `tenant_PROD.nac.yaml`:

````
---
apic:
  tenants:
    - name: PROD

      bridge_domains:
        - name: BD_VLAN103
          vrf: PROD
````

Feel free to try any other valid configuration change.

### 5.2

Run `terraform plan`. Notice that Terraform reads the latest configuration from the APIC, and updates the state file if applicable. The plan includes your changes only.

### 5.3

Run `terraform apply`. Notice that Terraform applies your changes only. For example, it adds the new bridge domain only.

### 5.4

Revert your change, and run `terraform plan` and `terraform apply` again. Notice that Terraform again applies your changes only. With AAC, you delete configuration by removing them from the configuration data.
