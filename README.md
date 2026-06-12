# Description

This repository manages the provisioning of AWS resources using Terragrunt and Terraform.


# Manual stuff

> We will use `namecheap` for DNS propagation, do the stuff manually after creating the default `hosted_zone`.

In the AWS console, go to Route 53 → Hosted zones → click your hosted zone. You'll see a record of type NS (nameserver) with four values.

### Update nameservers in Namecheap.

* Log in to Namecheap → Domain List → click Manage next to your domain.
* Under the `Nameservers` section, change from "Namecheap BasicDNS" (or whatever it's currently set to) to Custom DNS.
* Enter the four AWS nameservers, one per field (add extra fields if needed).
* Save changes (click the checkmark).

### Wait for propagation

DNS changes typically take anywhere from 30 minutes to 48 hours to fully propagate, though it's often faster. You can check status with:

```bash
dig NS yourdomain.com
```