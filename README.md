Project Guardian 2.0 Deployment Plan
Where It Will Work

It will work at the API Gateway layer using a plugin like Kong, NGINX, or Envoy.


This layer controls all data coming in and going out, so we can stop personal information from leaking without changing the apps themselves.

The plugin can check requests and responses, clean them, and make sure nothing unsafe is logged or shown.


Benefits

One plugin can protect many services, and it is easy to use in large systems.

It works fast because it checks data quickly with simple methods.

It is cheaper because we don’t need to change existing apps.

It works for normal APIs and also for systems using event streams like SSE or websockets.


Add the PII cleaner as a plugin in the API Gateway (like a script in Kong or a filter in Envoy).

In Kubernetes, use a DaemonSet so every node checks and cleans data.

Make sure all service logs go through this Gateway or a proxy that runs the cleaner.

For old web apps, use a security check that looks for personal data shown on pages.

Put it at the API proxy or network entry point, before backend services and before sending data outside.


Future Plans

Use machine learning to clean unstructured data.

Add alerts and reports when personal data is found.
