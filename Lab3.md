# Lab 3 - Data Validation

In this lab you will validate the configuration data using the iac-validate command line tool. For more information about the iac-validate tool, please refer to: https://github.com/netascode/iac-validate

## Step 1 - Start NaC Terraform Container (optional)

If you are running AAC on your local laptop, and you have the `iac-validate` tool installed, you can skip this step. 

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

Verify the `iac-validate` tool is installed in the container:

````
iac-validate --version
````

## Step 2 - Download Lab Inventory

For labs 3, 4, and 5 you will use a sample AAC inventory that includes APIC and NDO configuration data.

### 2.1

In your browser, open the "CMS AAC Inventory Day 1" repository on Cisco GitHub: https://wwwin-github.cisco.com/marehler/cms-aac-inventory-day-1

Click on `Code`, and copy the HTTP URL.

### 2.2

On your automation host, or if applicable in the NaC Terraform container, clone the repository:

````
git clone https://wwwin-github.cisco.com/marehler/cms-aac-inventory-day-1.git
````

## Step 3 - Validate Data

### 3.1 

Move to the inventory:

````
cd cms-aac-inventory-day-1
````

### 3.2

Notice the content of the two schema files, and the location of the configuration data:

````
less .schema-apic.yaml
less .schema-ndo.yaml
ls -l data/apic
ls -l data/ndo
````

### 3.3

Validate the APIC configuration data:

````
iac-validate -s .schema-apic.yaml ./data/apic
````

### 3.4

Validate the NDO configuration data:

````
iac-validate -s .schema-ndo.yaml ./data/ndo
````

### 3.5

You will need an editor to change the configuration data. If an editor like vim or nano is missing in the NaC container, you can install it yourself:

````
apt update
apt install vim
apt install nano
````

### 3.6

In any of the APIC data files, using an editor installed in the previous step, change the value of any attribute to an invalid type. For example in `data/apic/tenant_PROD.nac.yaml`, replace the BD VRF name by a boolean:

````
---
apic:
  tenants:
    - name: PROD

      vrfs:
        - name: PROD

      bridge_domains:
        - name: BD_VLAN100
          vrf: true
````

Feel free to try any other data error.

### 3.7

Validate the APIC configuration data again:

````
iac-validate -s .schema-apic.yaml ./data/apic
````

You will see a syntax error message.

### 3.8

Revert your change, and verify that no validation error occurs anymore. 

## Step 4 - Fix Syntax Errors

In this step, you will try to fix some syntax errors.

### 4.1

Change to branch `lab3`:

````
git checkout lab3
````

### 4.2

Validate the NDO data:

````
iac-validate -s .schema-ndo.yaml ./data/ndo
````

You will get two syntax errors.

### 4.3

Try to fix the errors. Inspect the NDO schema to understand the correct syntax.

Do NOT push your fixes to GitLab!

### 4.4

When you are done, return to the `master` branch:

````
git checkout master
````
