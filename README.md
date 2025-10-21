# Summit25 — AAP Configuration-as-Code (CaC) and Execution Environment (EE)

This project contains CaC exports and playbooks to create the default infrastructure in Ansible Automation Platform (AAP / controller) for the "Summit25" organization and to build and register an Execution Environment (EE).

Quick overview
- export/CaC/ — exported CaC artifacts that will be applied to the controller (organizations, inventories, projects, job templates, notification templates, credentials, teams, etc.).
- export/controller_execution_environments.yaml — EE definitions that can be imported into the controller (references the EE image).
- deploy-init-config.yml — main playbook that pushes the CaC exports to the controller using infra.aap_configuration collection.
- execution-environment.yml — ansible-builder definition used to build the EE image.
- init-gpg.yml — helper to create GPG key used for signing content (if required).
- vars/*.yml — variables used by the deploy playbook (controller, eda, gateway, hub).

Prerequisites
- Ansible (2.14+ recommended)
- ansible-builder (for building EE)
- podman or docker (to build/push images)
- ansible-galaxy collections installed:
  ansible-galaxy collection install -r requirements.yml
- Python requirements for collections / ansible-builder:
  pip install -r .ansible/collections/requirements.txt   # if present
- Access to container image registry (and login if private)
- AAP controller API token or username/password with sufficient permissions
- (Optional) Vault for secrets (recommended)

What you must configure (vars)
Edit the var files in vars/ or create a vault file with secrets. Key files:
- vars/controller.yml
  - controller.host: controller FQDN (e.g. aap.example.com)
  - controller.token OR controller.username & controller.password
  - controller.validate_certs: true/false
  - any other collection-specific connection vars
- vars/eda.yml
  - EDA/Rulebook related names and paths (receiver, activation, rulebook_name)
- vars/gateway.yml
  - gateway image/host/route values if you deploy a gateway
- vars/hub.yml
  - if CaC references content in a Git repo / registry; credentials for pulling/pushing

Also check and adjust the export files in export/CaC if you need different object names, or update these via the vars used by deploy-init-config.yml.

Build and publish the Execution Environment (EE)
1. Edit execution-environment.yml (if you need additional python/collections/roles).
2. Build the EE image locally:
```bash
# tag with your registry / repo
ansible-builder build --tag myregistry.example.com/summit25-ee:latest -f execution-environment.yml
```
3. Push the image to your registry:
```bash
# use podman or docker depending on your environment
podman login myregistry.example.com
podman push myregistry.example.com/summit25-ee:latest
```
4. Update the CaC export that defines the controller execution environment to reference the published image (export/controller_execution_environments.yaml). If you prefer not to edit the file, set a variable or patch the file before import so the `image` field points to `myregistry.example.com/summit25-ee:latest`.

Register the EE in AAP
There are two options:
- Let the deploy playbook import export/controller_execution_environments.yaml (recommended): ensure the file references the final image and run the deploy playbook (below).
- Or use infra.aap_configuration modules (aap_execution_environment) directly in your own playbook to create/update the execution environment object with the image name.

Apply CaC and create default infrastructure in AAP
1. Prepare vars files and secrets. Recommended: keep secrets in an Ansible Vault file (vault.yml).
2. Example run (imports everything under export/CaC and creates the EE object if present):
```bash
ansible-playbook deploy-init-config.yml \
  -e @vars/controller.yml \
  -e @vars/eda.yml \
  -e @vars/gateway.yml \
  -e @vars/hub.yml \
  -e @vault.yml
```
- `deploy-init-config.yml` uses the infra.aap_configuration collection to create organizations, inventories, credentials, projects, job templates, notifications, teams, and execution environment objects from the export files.

Useful helper tasks
- init-gpg.yml: create a GPG key for signing content if your workflow requires signed artifacts (used by sign content job templates).
- If you only want to import a subset, edit the deploy playbook or the `export/CaC` directory to include/exclude specific resources.

Notes & tips
- Edit export/CaC artifacts to reflect real names and registry/image references before importing.
- Use token-based authentication for controller when possible (controller.token).
- If TLS certificate validation fails during testing, set `controller.validate_certs: false` (not recommended for production).
- For private registries, ensure the controller can pull the EE image (provide credentials or use a registry pull secret).
- To verify what will be created, run ansible-playbook with `--check` and increase verbosity with `-v` or `-vvv`.

Example minimal vault.yml (do not commit)
```yaml
controller:
  token: "CONTROLLER_API_TOKEN"
  validate_certs: false

registry:
  username: "registry_user"
  password: "registry_pass"

gpg_passphrase: "change-me"
```

If you want, I can:
- Generate a sample `vars/controller.yml` and `vars/hub.yml` with placeholders.
- Patch `export/controller_execution_environments.yaml` to use a provided image name.
