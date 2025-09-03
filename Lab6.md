# Lab 6 - Challenge (Optional): Configure & Add the 2nd Site

So far you have configured APIC 1 and NDO. In this optional lab, you will configure APIC 2, and add it to the NDO configuration. This lab is more advanced, and does not provide detailed steps. It assumes you are familiar with ACI Multi-Site concepts and configurations.

## Step 1 - Add APIC 2 Configuration Data

### 1.1

In the sample AAC inventory, move to the `data` folder, add a new folder named `apic2`.

### 1.2

Add some configuration data files to this folder. You may copy and reuse the configuration files for APIC 1, however you need to adjust parameters like site ID or TEPs which differ for a second site in an ACI Multi-Site scenario.

## Step 2 - Configure APIC 2

### 2.1

In the `workspaces` folder, add a new folder named `apic2`.

### 2.2

In `workspaces/apic2`, create the `main.tf` file. You can copy and reuse the content from the `main.tf` file in `workspaces/apic`, however you need to adjust the path to the configuration files.

### 2.3

Initialize Terraform.

### 2.4

Adjust the `ACI_URL` environment variable for APIC2.

### 2.5

Run `terraform plan`.

### 2.6

Run `terraform apply`.

## Step 3 - Add APIC 2 to NDO Configuration Data

### 3.1

In the `data/ndo/ndo.nac.yaml` configuration file, add APIC 2 to the sites, and to tenant NDO1.

### 3.2

Optionally, in `data/ndo/schema_S1.nac.yaml`, apply schema S1 to APIC 2 too.

## Step 4 - Configure NDO

### 4.1

Move to the `workspaces/ndo` Terraform workspace.

### 4.2

Run `terraform plan`.

### 4.3

Run `terraform apply`.

### 4.4

Verify your ACI Multi-Site configuration in the NDO GUI.
