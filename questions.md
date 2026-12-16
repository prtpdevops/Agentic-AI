Interview questions – 16 December 2026
1. Introduction and current responsibilities
1. Can you give a brief introduction about yourself?
2. What are you currently working on?
3. What are your roles and responsibilities?
4. Is your application deployed on Kubernetes?
5. Do you know about GitHub Actions CI/CD pipelines?
2. Kubernetes fundamentals and architecture
6. Why do we use Kubernetes instead of Docker containers?
7. How do ReplicaSets make an application highly available?
8. What are the core components of a Kubernetes cluster?
9. Who decides where a pod should be allocated?
10. Who maintains the pod inside a worker node?
11. What is a pod?
12. Should we deploy multiple containers inside a single pod, or is it better to have one container per pod?
13. What is a ReplicaSet?
14. What is the difference between a Deployment and a ReplicaSet?
3. ConfigMaps, Secrets and security
15. What is the difference between a ConfigMap and a Secret?
16. How are ConfigMaps and Secrets associated with pods?
17. What are the different ways to inject ConfigMaps and Secrets into pods?
18. Which method is safer from a security perspective: mounting them as volumes or passing them as environment variables?
19. Which approach would you prefer in a production environment?
4. Kubernetes probes and application health checks
20. What are the different types of probes available in Kubernetes?
21. What is the difference between a liveness probe and a readiness probe?
22. How would you define all three probes for a Spring Boot Java application?
23. How would you configure a startup probe, liveness probe and readiness probe?
24. Where would you define these probes in a Kubernetes Deployment YAML?
25. Have you seen how these probes are configured in an actual application deployment?
5. Kubernetes storage
26. What is a StorageClass in Kubernetes?
27. What is the difference between a StorageClass and a PersistentVolume?
28. How does Kubernetes provision persistent storage for pods?
29. If two different pods need to access the same file, where one pod writes the file and another pod reads it, how would you implement this?
30. How would you configure shared storage between two different applications running in separate pods?
31. What is the role of PersistentVolume (PV) and PersistentVolumeClaim (PVC)?
6. Kubernetes networking and service communication
32. If two services need to communicate with each other inside Kubernetes, how would you enable that communication?
33. How do you maintain secure communication between Kubernetes services?
34. How does Ingress work in Kubernetes?
35. What does an Ingress controller do?
36. Does Ingress work as a reverse proxy?
37. What are Network Policies in Kubernetes?
38. How do Network Policies control communication between different Kubernetes resources?
7. Kubernetes troubleshooting
39. What happens if the Docker/container image you are trying to download is unavailable?
40. What is ImagePullBackOff?
41. How would you troubleshoot a pod that is down?
42. What Kubernetes commands would you use to identify why a pod is failing?
8. TLS and certificates
43. Do you know about TLS?
44. What is TLS, and how does it work?
45. What information does a TLS certificate contain?
46. How does TLS help secure communication between applications?
Note: Questions 43–46 are reconstructed from a discussion in which the interviewer explored your TLS knowledge. The transcript does not capture all these as separate, clearly worded questions.
9. Helm
47. Have you worked with Helm charts?
