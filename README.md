# AWS Cloud Foundations

These coursework notes follow a simple design question. If a reporting application runs on a virtual server, where should it save its reports and who should be able to read them?

| Service | Role in the example |
| --- | --- |
| EC2 | Run the reporting job. |
| S3 | Store report files separately from the instance. |
| IAM | Give the job permission to write reports and the intended readers permission to retrieve them. |
| VPC | Define the network boundary and restrict inbound connections to the instance. |

The [architecture notes](docs/architecture-notes.md) explain the service roles. The [coursework summary](docs/docs/hands-on-summary.md) covers the design decisions and their limits.

This is a conceptual example from my cloud studies. For a live cloud inventory check, see my [Azure Resource Graph dashboard](https://github.com/Ramez-Khalil/azure-resource-governance).
