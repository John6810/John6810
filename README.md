<p align="center">
  <img src="./hero.svg" width="100%" alt="Jonathan Aerts — Senior Cloud Platform Architect at POST Luxembourg. Azure infrastructure and automation.">
</p>

I started with Windows Server and Cisco networks. Today I build and run **Azure infrastructure at POST Luxembourg**. My favourite part of the job is tracking down a failure and making it easier for the next person to spot.

I also write Terraform modules for **Microsoft Foundry**. One lets us [choose which REST operations to expose as MCP tools](https://jonathan-aerts.dev/blog/foundry-api-management-mcp-tools) through Azure API Management.

### [My articles on Azure and Terraform](https://jonathan-aerts.dev/blog)

**[Why did Terraform show no changes during a DNS failure?](https://jonathan-aerts.dev/blog/terraform-plan-no-changes)**

A user opened Windows App and found no desktops. I traced the missing DNS record to a gap between Azure Policy and the Terraform module for private endpoints.

**[What changed in our second Azure landing zone?](https://jonathan-aerts.dev/blog/second-landing-zone-real-test)**

My notes list six inputs we changed. We still had to choose IP ranges, grant the pipeline access and decide what to deploy first.

**[How we test a shared Terraform module library](https://jonathan-aerts.dev/blog/terraform-module-library-as-a-product)**

We test changed modules on pull requests and run the full suite weekly. I explain how I check which version a landing zone actually uses.

For context on the banking project, [Microsoft describes POST Luxembourg’s move to Azure](https://www.microsoft.com/en/customers/story/24351-post-luxembourg-azure).

### Personal project

[**myaudi-api**](https://github.com/John6810/myaudi-api) is an independent Python client and FastAPI service for Audi Connect, based on [audi_connect_ha](https://github.com/audiconnect/audi_connect_ha/).

### Compare notes

I live in Belgium and work in Luxembourg. If you’ve solved one of these problems differently, I’d like to hear how you did it. [Send me a note](mailto:hi@jonathan-aerts.dev).

[CV in English](https://jonathan-aerts.dev/en) · [Français](https://jonathan-aerts.dev/) · [日本語](https://jonathan-aerts.dev/ja) · [LinkedIn](https://www.linkedin.com/in/jaerts085/)
