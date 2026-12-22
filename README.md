<p align="center">
  <img src="./hero.svg" width="100%" alt="Jonathan Aerts — Senior Cloud Platform Architect at POST Luxembourg. Azure infrastructure and automation.">
</p>

I’m an infrastructure engineer at heart. I started with Windows Server and Cisco networks. Today I design and run **Azure platforms at POST Luxembourg** and automate deployments with **Terraform, Terragrunt and Azure DevOps**.

My favourite part of the job is figuring out why something broke, then building a way for the next person to catch it sooner.

### [Azure platform reference](https://github.com/John6810/azure-platform-reference)

Who creates a private endpoint’s DNS record? This independent lab models a hub, two spokes and private Blob storage. The plan stops if the caller declares that Azure Policy already owns the DNS zone group.

[Terraform implementation](https://github.com/John6810/azure-platform-reference/blob/main/modules/fabric/blob.tf) · [Ten tests with a mock provider](https://github.com/John6810/azure-platform-reference/tree/main/tests) · [Design decisions](https://github.com/John6810/azure-platform-reference/blob/main/docs/decisions.md) · [CI results](https://github.com/John6810/azure-platform-reference/actions/workflows/verify.yml)

### Azure infrastructure in practice

- **[A private endpoint had no DNS record. Terraform reported no changes.](https://jonathan-aerts.dev/blog/terraform-plan-no-changes)** How a missing Azure Policy assignment and `ignore_changes` combined to hide the failure.
- **[What changed in the second landing zone?](https://jonathan-aerts.dev/blog/second-landing-zone-real-test)** We reused the deployment pipeline and conventions. Only six values differed between the two repositories.
- **[Testing a shared Terraform library](https://jonathan-aerts.dev/blog/terraform-module-library-as-a-product)** Four landing zones use the same modules. We test changed modules on each pull request and run the full suite every week.

For context on the banking project, [Microsoft describes POST Luxembourg’s move to Azure](https://www.microsoft.com/en/customers/story/24351-post-luxembourg-azure).

### Side projects

[**myaudi-api**](https://github.com/John6810/myaudi-api) is an independent Python client and FastAPI service for Audi Connect, based on [audi_connect_ha](https://github.com/audiconnect/audi_connect_ha/). [**Ratatoskr**](https://github.com/John6810/Ratatoskr) is where I work on deployment, backup and recovery for UNIT3D.

### Get in touch

I live in Belgium and work in Luxembourg. I’m planning a move to Japan and remain open to senior individual contributor roles across EMEA.

[CV in English](https://jonathan-aerts.dev/en) · [Français](https://jonathan-aerts.dev/) · [日本語](https://jonathan-aerts.dev/ja) · [LinkedIn](https://www.linkedin.com/in/jaerts085/)
