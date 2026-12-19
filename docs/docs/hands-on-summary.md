# Cloud architecture coursework

I used the reporting example to separate three questions that are easy to conflate.

1. **Where does the work run?** EC2 supplies compute. Keeping the output in S3 separates a report’s storage from the instance that produced it.
2. **Who can use the output?** The reporting job and readers perform different tasks. Their permissions can reflect the specific files and actions each needs.
3. **Who can reach the server?** A network connection to an instance and permission to read an object are separate checks.

These notes describe the design studied in AWS Academy Cloud Foundations. The repository contains no deployment records or runtime tests.

[Return to the architecture notes](../architecture-notes.md)
